# kbox

**kbox** (k8s base sandbox) là nền tảng lab thực hành kiểu LabEx. Người dùng đăng nhập bằng SSO (Google hoặc GitHub), bấm tạo lab, và hệ thống cấp một cluster Kubernetes riêng trong khoảng 2 giờ để làm bài, ví dụ tìm và sửa một Pod bị lỗi. Sau đó lab tự huỷ.

!!! info "Thông tin chung"
    - Tên sản phẩm và CRD: **kbox** (API group `kbox.trykbox.com/v1alpha1`, kind `LabSession`)
    - Domain công khai về sau: **trykbox.com** (Phase 1 chưa public)
    - Tên cũ trong tài liệu nội bộ: IT Lab, eLab

## Hạ tầng và quyết định đã chốt

Toàn bộ FE, BE, DB và các thành phần phụ thuộc chạy trên **một cụm K3s 3 node lớn (~192GB RAM tổng)**, CNI là **Cilium** (không dùng Flannel), storage là **Ceph**.

| Chủ đề | Quyết định | ADR |
| --- | --- | --- |
| Runtime cho lab | vCluster mặc định, KubeVirt ở Phase 3, không dùng KinD/K3d (Docker-in-Docker) vì cần privileged container | [0001](adr/0001-vcluster-runtime.md) |
| CNI và network policy | Cilium, CiliumNetworkPolicy default-deny egress + FQDN allowlist, Hubble | [0002](adr/0002-cilium-cni-and-network-policy.md) |
| Điểm vào | Chỉ một gateway, một origin cho `/`, `/api`, `/ws`; BE và Terminal Gateway là ClusterIP | [0003](adr/0003-single-gateway-single-origin.md) |
| Truy cập Phase 1 | `kubectl port-forward svc/gateway 8080:80`, OAuth callback localhost, cookie không Secure, `ws://` | [0004](adr/0004-port-forward-phase1.md) |
| Lưu trữ | Lab dùng emptyDir; Ceph cho CNPG PostgreSQL, registry, KubeVirt | [0005](adr/0005-emptydir-vs-ceph.md) |
| Điều phối | Go Operator (controller-runtime), CRD LabSession, TTL 2 giờ, idle 30 phút, warm pool | [0006](adr/0006-go-operator-labsession.md) |
| Quota | PriorityClass + ResourceQuota mỗi lab (2 CPU / 3Gi / 4Gi / 20 pods) | [0007](adr/0007-resourcequota-priorityclass.md) |
| Pod security | PSS restricted + Kyverno | [0008](adr/0008-pss-restricted-kyverno.md) |
| Terminal | Bastion pod, xác thực JWT | [0009](adr/0009-terminal-bastion-jwt.md) |
| Tech stack | Next.js + xterm.js, OIDC bằng Go hoặc Auth.js, CNPG PostgreSQL + Redis, nội dung lab bằng YAML trong Git | [0010](adr/0010-tech-stack.md) |
| Tên và domain | kbox, trykbox.com | [0011](adr/0011-product-name-and-domain.md) |

Ước lượng tải: khoảng **80 đến 120 lab chạy đồng thời**. Lộ trình gồm **3 phase**, xem [Lộ trình](roadmap.md).

## Đọc theo thứ tự nào

1. [Tổng quan kiến trúc](architecture/overview.md): yêu cầu, ràng buộc, chọn runtime, sơ đồ thành phần.
2. [Thành phần và tech stack](architecture/components.md).
3. [Chế độ truy cập](architecture/access-mode.md): port-forward, một origin, OAuth localhost.
4. [Mạng và bảo mật](architecture/networking-security.md): Cilium, quota, hardening.
5. [Lưu trữ](architecture/storage.md) và [Sức chứa](architecture/capacity.md).
6. [CRD LabSession](operator/labsession-crd.md) và [vòng đời lab](operator/lifecycle.md).
7. [Lộ trình](roadmap.md), [ADR](adr/index.md) và [câu hỏi mở](open-questions.md).

## Vì sao không public ngay

Giai đoạn đầu kbox không có Ingress, LoadBalancer hay domain. Người dùng (chủ dự án và vài tester) mở đường vào bằng `kubectl port-forward`. Cách này giảm mặt tấn công khi DB và lab dùng chung cụm, và vì gateway đã là điểm vào duy nhất nên việc nâng lên Tailscale Operator hay Ingress + TLS về sau không làm đổi kiến trúc bên trong.
