# Tổng quan kiến trúc

Toàn bộ Platform (FE, BE, DB) và Lab Sandbox chạy chung trên một cụm K3s 3 node, dùng Cilium làm CNI và Ceph làm storage. Bài toán khó nhất của kbox không phải CRUD mà là **tốc độ khởi tạo, tự động thu hồi và cô lập bảo mật**.

## 1. Yêu cầu và ràng buộc cốt lõi

| Chủ đề | Yêu cầu | Ghi chú |
| --- | --- | --- |
| Auth | Đăng nhập SSO Google và GitHub (OAuth2/OIDC), vào học ngay không cần mật khẩu | Phase 1 callback trỏ về localhost qua port-forward. Mỗi user có quota đồng thời (mặc định 1 lab đang chạy) và rate-limit để tránh spam tạo cluster |
| Access | Chỉ expose một cổng vào duy nhất | Chỉ FE hoặc một Gateway (Nginx/BFF) là điểm vào. BE và Terminal Gateway là ClusterIP phía sau, định tuyến `/`, `/api`, `/ws` trên cùng một origin. Giai đoạn đầu không public, truy cập bằng `kubectl port-forward` |
| Provision | Khởi tạo K8s cluster riêng trong vài giây, TTL 2 giờ | Khi user bấm Start Lab, hệ thống tạo một vCluster cô lập, nạp sẵn bài toán lỗi (Pod CrashLoopBackOff, sai Service selector, lỗi RBAC...) và mở Web Terminal. Mục tiêu dưới 15 giây |
| Grading | Chấm bài tự động theo trạng thái thực tế | User sửa lỗi bằng kubectl rồi bấm Verify. Hệ thống kiểm tra trạng thái thật trong cluster (Pod Ready, Service trả 200, giữ nguyên constraint) thay vì chỉ kiểm tra lệnh đã gõ |
| Isolation | Cô lập tuyệt đối với DB và Backend trên cùng cụm K3s | User có quyền cluster-admin trong lab nhưng không được nhìn thấy hay kết nối tới PostgreSQL, Redis, K3s host API, metadata IP hay lab của người khác. Đây là rủi ro cao nhất |
| Cleanup | Thu hồi tài nguyên chắc chắn sau 2 giờ (hoặc khi idle 30 phút) | Dùng Kubernetes Operator (CRD LabSession) thay vì `setTimeout` trong Backend, để lab vẫn được dọn sạch kể cả khi API server restart |

## 2. Chọn công nghệ tạo K8s cluster cho mỗi lab

Đây là quyết định kiến trúc quan trọng nhất, quyết định trực tiếp tốc độ khởi tạo, số user đồng thời trên 3 node và mức độ an toàn. Chi tiết xem [ADR 0001](../adr/0001-vcluster-runtime.md).

| Phương án | Thời gian tạo | RAM overhead mỗi lab | Mức cô lập | Phạm vi bài lab | Đánh giá |
| --- | --- | --- | --- | --- | --- |
| **vCluster** (virtual K8s trên K3s) | 5 đến 15 giây (dưới 3 giây nếu có Warm Pool) | ~200 đến 350 MB | Namespace + CiliumNetworkPolicy + PSS restricted + Kyverno | ~90% lab K8s: Pod, Deployment, Service, Ingress, RBAC, Helm, ArgoCD, CRD | **Mặc định (Phase 1)** |
| **KubeVirt** (VM KVM trên K3s) + K3s trong VM | 30 đến 90 giây | 2 đến 4 GB | Cô lập mức kernel/VM (mạnh nhất) | 100% lab, kể cả cấp Node: kubelet, systemd, nâng cấp etcd, CNI, Linux OS | **Phase 3** (disk VM trên Ceph RBD) |
| KinD / K3d (Docker-in-Docker) | 20 đến 40 giây | 500 MB đến 1 GB | Cần privileged container (dễ thoát ra host) | Hầu hết lab K8s nhưng rất nguy hiểm trên cụm dùng chung DB | **Không dùng** |

!!! tip "Chiến lược Hybrid"
    vCluster là runtime mặc định cho mọi bài lab thao tác đối tượng Kubernetes (như tìm và sửa Pod lỗi). KubeVirt để Phase 3 cho bài lab sửa kubelet, nâng cấp cluster hoặc debug Linux kernel; chỉ cần thêm runtime thứ hai vào cùng CRD LabSession mà không phải đổi kiến trúc Frontend hay Backend. KinD/K3d bị loại hẳn vì cần privileged container.

## 3. Sơ đồ kiến trúc tổng thể

Gateway là điểm vào duy nhất, mọi dịch vụ khác là ClusterIP. Đường nét đứt là luồng phụ hoặc luồng kiểm tra.

```mermaid
flowchart TB
    user["User Browser<br/>http://localhost:8080 + xterm.js<br/>(Phase 1, qua port-forward)"]

    subgraph platform["Namespace platform (ClusterIP, PriorityClass cao)"]
        gw["Gateway (Nginx / BFF)<br/>svc/gateway :80<br/>một origin: /, /api, /ws"]
        fe["Web Frontend<br/>Next.js, route /"]
        be["API & Auth Service<br/>Go + OIDC (Google/GitHub)<br/>route /api"]
        tgw["Terminal Gateway<br/>JWT check + WebSocket PTY proxy<br/>route /ws"]
        op["Lab Operator (Go)<br/>controller-runtime<br/>CRD LabSession, TTL 2h, idle 30m, Warm Pool"]
    end

    subgraph data["Dữ liệu bền (Ceph RBD)"]
        db[("CNPG PostgreSQL + Redis<br/>Users / Sessions / TTL / Queue")]
        reg["Local Registry Cache<br/>Harbor / Pull-Through"]
        ceph[("Ceph RBD StorageClass<br/>CNPG, Registry, KubeVirt Phase 3")]
    end

    subgraph lab["Namespace lab-xxxx (mỗi lab một namespace, PriorityClass thấp)"]
        bastion["Lab Bastion Pod<br/>kubectl + k9s + vCluster kubeconfig"]
        vc["vCluster Sandbox<br/>K3s API + Broken Pods<br/>emptyDir, không PVC"]
        grader["Grader Job<br/>verify Pod/Service state, Pass/Fail"]
    end

    cilium["Cilium + Hubble<br/>CNI, CiliumNetworkPolicy,<br/>DNS proxy cho FQDN, quan sát flow"]

    user -->|"kubectl port-forward 8080:80<br/>HTTP + ws://"| gw
    gw -->|"/"| fe
    gw -->|"/api (REST + OAuth callback)"| be
    gw -->|"/ws (Upgrade, heartbeat 20-30s)"| tgw
    fe -.->|"Start / Verify Lab (qua gateway)"| be
    be -->|"Users & Sessions"| db
    db -->|"PVC (RBD)"| ceph
    reg -.->|"PVC (RBD)"| ceph
    be -->|"Create LabSession CRD"| op
    op -->|"Provision + Inject Bug"| vc
    op -->|"Mount vCluster kubeconfig"| bastion
    op -.->|"Run Verify Job"| grader
    tgw -->|"PTY Exec"| bastion
    bastion -->|"kubectl / debug"| vc
    vc -.->|"Fast Image Pull"| reg
    grader -.->|"Assert Fix"| vc
    cilium -.->|"Default-deny egress + FQDN allowlist"| vc
```

!!! note "Về nhóm hiển thị"
    Các khung `subgraph` (platform, data, lab) là cách gom nhóm trực quan khi chuyển sang Mermaid. Thiết kế gốc chỉ có danh sách thành phần và cạnh, không có khái niệm nhóm; ranh giới namespace thật được mô tả ở [Mạng và bảo mật](networking-security.md).

Vòng đời một lab (từ đăng nhập SSO tới khi tự huỷ) có sơ đồ tuần tự riêng ở [Vòng đời lab](../operator/lifecycle.md).
