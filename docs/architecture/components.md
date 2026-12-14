# Thành phần và tech stack

## Danh sách thành phần

| Thành phần | Vai trò | Kiểu Service | Route |
| --- | --- | --- | --- |
| Gateway (Nginx hoặc BFF) | Điểm vào duy nhất, proxy sang FE, BE, Terminal Gateway | ClusterIP (`svc/gateway` :80) | `/`, `/api`, `/ws` |
| Web Frontend | Next.js, giao diện 2 cột (đề bài + terminal) | ClusterIP | `/` |
| API & Auth Service | Go + OIDC (Google/GitHub), REST, kiểm tra quota, tạo LabSession | ClusterIP | `/api` |
| Terminal Gateway | Kiểm tra JWT + ownership, WebSocket PTY proxy vào Bastion | ClusterIP | `/ws` |
| Lab Operator (Go) | controller-runtime, reconcile CRD LabSession, TTL, idle, Warm Pool | không expose | không có |
| CNPG PostgreSQL + Redis | Users, sessions, kết quả lab, TTL, queue, rate-limit, khoá phân tán | ClusterIP | không có |
| Local Registry Cache | Harbor hoặc Pull-Through Cache, lưu trên Ceph | ClusterIP | không có |
| Cilium + Hubble | CNI, CiliumNetworkPolicy, DNS proxy cho FQDN, quan sát flow | Hubble relay/UI chỉ ClusterIP | không có |
| Lab Bastion Pod | Pod nhẹ chứa kubectl, k9s và kubeconfig trỏ vào vCluster | không expose | không có |
| vCluster Sandbox | Cluster ảo cô lập, K3s API + Pod lỗi, dùng emptyDir | không expose | không có |
| Grader Job | Kiểm tra trạng thái Pod/Service, trả Pass/Fail | Job | không có |

Hubble UI chỉ truy cập bằng port-forward riêng, không đi qua gateway.

## Tech stack

| Thành phần | Công nghệ đề xuất | Lý do chọn |
| --- | --- | --- |
| Frontend & Terminal UI | Next.js + xterm.js + Tailwind | Giao diện chia 2 cột (đề bài + terminal), kết nối WebSocket mượt qua `/ws` cùng origin |
| Gateway / BFF | Nginx hoặc BFF Go/Next.js, Service `gateway` ClusterIP | Một điểm vào duy nhất, định tuyến `/`, `/api`, `/ws` trên một origin; sau này gắn Tailscale hoặc Ingress vào đây |
| Auth / SSO | Auth.js hoặc OIDC trực tiếp trong Go (hoặc Keycloak sau này) | MVP chỉ cần Google + GitHub nên xử lý OIDC thẳng trong Backend cho nhẹ RAM; chuyển sang Keycloak khi cần SAML/RBAC phức tạp |
| Backend & Lab Operator | Go (REST/WS API + controller-runtime) | Cùng hệ sinh thái client-go, Operator quản lý CRD LabSession gọn nhẹ, bền khi reconcile TTL 2 giờ và idle 30 phút |
| Database & State | PostgreSQL (CloudNativePG) trên Ceph RBD + Redis | CNPG tự quản HA/backup; Redis lo rate-limit, trạng thái realtime và khoá phân tán chống user bấm Start 2 lần |
| Mạng & quan sát | Cilium + Hubble | CiliumNetworkPolicy, DNS proxy cho FQDN allowlist, quan sát flow giữa các namespace |
| Lab Definition (nội dung) | Git repo dạng YAML (`setup.yaml` + `instructions.md` + `verify.sh`) | Thêm bài lab mới chỉ cần push thư mục YAML, không cần build lại Backend |
| Tối ưu tốc độ (dưới 3 giây) | Warm Pool Controller | Duy trì sẵn 3 đến 5 vCluster trống ở trạng thái standby; khi user bấm Start chỉ cần gán userId và inject manifest lỗi |

!!! note "OIDC: Go hay Auth.js"
    Hai lựa chọn đều nằm trong quyết định đã chốt (xem [ADR 0010](../adr/0010-tech-stack.md)). Mặc định nghiêng về OIDC trực tiếp trong Go để nhẹ RAM; Auth.js phù hợp nếu muốn để Next.js lo phiên đăng nhập. Cả hai dùng chung callback `/api/auth/callback/{github,google}` trên cùng origin.

## Nội dung bài lab

Mỗi bài lab là một thư mục trong Git:

```text
labs/
  k8s-debug-crashloop-01/
    setup.yaml        # manifest lỗi được inject vào vCluster
    instructions.md   # đề bài hiển thị ở cột trái
    verify.sh         # script chấm bài theo trạng thái thật
```

`labId` trong [LabSession](../operator/labsession-crd.md) trỏ tới tên thư mục này. Các bài lab đầu tiên (Phase 1): CrashLoopBackOff, ImagePullBackOff, OOMKilled, sai Service selector.

## Warm Pool

Warm Pool Controller giữ sẵn 3 đến 5 vCluster trống. Khi user bấm Start, Operator gán userId, inject manifest lỗi và tạo Bastion, nên thời gian khởi tạo giảm từ 10 đến 15 giây xuống dưới 3 giây. Chi phí chỉ khoảng 1 đến 1,75GB RAM cho 5 vCluster standby (xem [Sức chứa](capacity.md)).
