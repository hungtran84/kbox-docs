# Câu hỏi mở

Các điểm chưa chốt hoặc cần xác minh trước khi scale. Cập nhật khi có kết luận và ghi lại bằng ADR nếu đổi quyết định.

| # | Câu hỏi | Trạng thái | Tác động |
| --- | --- | --- | --- |
| 1 | Quota "2 CPU / 3Gi" là limits hay requests? | Đang hiểu là **limits** | Quyết định cách đặt ResourceQuota, LimitRange và mức overcommit |
| 2 | Mỗi node có bao nhiêu core CPU? | Chưa biết | Không kết luận được CPU cho 120 lab |
| 3 | Mỗi node có bao nhiêu disk? | Chưa biết | 480Gi emptyDir ở 120 lab, chưa tính image |
| 4 | `max-pods` 110 mỗi node so với ~960 Pod ở 120 lab | Cần xử lý trước khi scale | Phải nâng `max-pods`, kiểm tra Pod CIDR của Cilium |
| 5 | FQDN allowlist có chạy qua CoreDNS của vCluster không? | Cần PoC | Quyết định độ tin cậy của egress policy |
| 6 | Tailscale Operator đưa vào lúc nào? | Đề xuất Phase 2, chưa chốt | Ảnh hưởng cách tester truy cập |
| 7 | Redis có bật persistence không? | Chưa chốt | emptyDir hay PVC nhỏ trên Ceph |
| 8 | OIDC bằng Go hay Auth.js? | Chưa chốt (cả hai đều trong quyết định) | Nơi giữ phiên đăng nhập |
| 9 | Danh sách FQDN allowlist cụ thể | Chốt theo từng bài lab | Nội dung policy `toFQDNs` |
| 10 | Giá trị PriorityClass `platform-critical` | Thiết kế gốc chưa có | Thứ tự evict giữa Platform và lab |

## 1. Quota: limits hay requests

Thiết kế hiểu **2 CPU / 3Gi là limits** (`limits.cpu`, `limits.memory`), 4Gi là `limits.ephemeral-storage`, 20 Pod. Cần anh Hưng xác nhận. Nếu thực ra là requests thì phải thêm `requests.*` vào ResourceQuota và tính lại phần overcommit ở [Sức chứa](architecture/capacity.md). Lưu ý quota chỉ đặt limits thì mọi Pod trong lab phải khai báo limits (hoặc có LimitRange mặc định).

## 2 và 3. CPU và disk mỗi node

- **CPU:** giả định mỗi lab dùng ~0,5 đến 1 vCPU (60 đến 120 vCPU ở 120 lab), trong khi tổng limit là 240 vCPU nên dựa vào overcommit. Cần số core thực của 3 node.
- **Disk:** `ephemeral-storage` 4Gi x 120 lab là 480Gi trên disk cục bộ, chưa tính layer image. Cần dung lượng disk mỗi node, và cấu hình imageGC.

## 4. max-pods

Mặc định 110 mỗi node, tức 330 trên cả cụm. Giả định ~8 Pod host mỗi lab thì 120 lab cần ~960 Pod. Việc cần làm: nâng `max-pods` của kubelet (trên K3s qua `kubelet-arg`), kiểm tra dải Pod CIDR mỗi node của Cilium (mặc định /24 chỉ có 254 IP), và theo dõi bằng Prometheus ở Phase 2.

## 5. PoC FQDN allowlist qua vCluster CoreDNS

Egress theo FQDN (`toFQDNs`) chỉ hoạt động khi DNS đi qua DNS proxy của Cilium. vCluster có thể chạy CoreDNS riêng, nên Pod trong lab có thể không đi qua đường DNS mà policy mong đợi. PoC cần kiểm tra:

- Pod được vCluster đồng bộ xuống host có resolve qua kube-dns của host hay CoreDNS của vCluster?
- Rule `dns` trong CiliumNetworkPolicy có bắt được truy vấn từ CoreDNS của vCluster không?
- Nếu không, có cần cấu hình vCluster dùng DNS của host hoặc đặt policy cho Pod CoreDNS của vCluster không?

## 6. Thời điểm Tailscale

Đề xuất đưa Tailscale Operator vào ở Phase 2 nếu cần mở cho tester ngoài máy dev. Chưa chốt. Khi bật HTTPS trên tailnet thì đổi callback OAuth, bật cookie Secure và dùng `wss://`.

## Rủi ro khác đã ghi nhận

- vCluster dùng shared kernel, không chống được 100% lỗi kernel zero-day nếu cho phép image tuỳ ý; cân nhắc gVisor hoặc Kata cho lab nhạy cảm.
- Ceph và lab dùng chung RAM/disk của 3 node nên phần dự phòng cho Ceph nằm trong mức 25% giữ lại.
- Pod control plane của vCluster bị reschedule thì mất state lab (hệ quả của emptyDir), cần hiển thị rõ trên UI.
- `kubectl port-forward` gắn vào một Pod gateway; Pod restart thì phiên đứt.
