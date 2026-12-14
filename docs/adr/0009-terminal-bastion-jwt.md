# ADR 0009: Web Terminal đi qua Bastion Pod, xác thực bằng JWT

- **Trạng thái:** Accepted
- **Ngày:** 2026-12-14
- **Người quyết định:** Hưng Trần

## Bối cảnh

User cần terminal để dùng kubectl trong lab nhưng không được có quyền exec vào node K3s hay thấy Pod/Secret của user khác trên cụm host.

## Các yếu tố quyết định

- Không cấp quyền exec vào host
- Xác thực quyền sở hữu lab
- Chạy được qua port-forward và một origin

## Các phương án đã xét

- Exec trực tiếp vào Pod bằng API server của host
- Bastion Pod mỗi lab + Terminal Gateway kiểm tra JWT

## Quyết định

Mỗi lab có một **Bastion Pod** siêu nhẹ (kubectl, k9s) chứa đúng kubeconfig trỏ vào vCluster. **Terminal Gateway** (ClusterIP, sau gateway tại `/ws`) xác thực **JWT ngắn hạn** và ownership của `labSessionId` rồi mới mở PTY vào Bastion đó. CiliumNetworkPolicy chỉ cho Terminal Gateway vào Bastion (cổng agent PTY giả định 8022). WebSocket `ws://` ở Phase 1 với heartbeat 20 đến 30 giây.

## Hệ quả

**Tích cực**

- User chỉ thấy vCluster của chính mình
- Terminal Gateway không phải expose ra ngoài

**Tiêu cực và đánh đổi**

- Thêm một thành phần (Terminal Gateway) cần vận hành và bảo mật
- Cần heartbeat để WebSocket sống qua port-forward và gateway

## Liên quan

- [Vòng đời lab](../operator/lifecycle.md)
- [Mạng và bảo mật](../architecture/networking-security.md)
