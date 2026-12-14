# ADR 0008: Pod Security Standards restricted kết hợp Kyverno

- **Trạng thái:** Accepted
- **Ngày:** 2026-12-14
- **Người quyết định:** Hưng Trần

## Bối cảnh

Container escape từ Pod lab có thể chiếm quyền root trên node K3s dùng chung với DB.

## Các yếu tố quyết định

- Chặn các cấu hình nguy hiểm ngay từ admission
- Phòng thủ nhiều lớp cùng CiliumNetworkPolicy

## Các phương án đã xét

- Chỉ PSS restricted
- PSS restricted + Kyverno policy

## Quyết định

Ép **Pod Security Standards mức restricted** trên các namespace `lab-*` và dùng **Kyverno** chặn privileged, hostPath, hostNetwork, hostPID, allowPrivilegeEscalation và mount Docker/containerd socket. Bật ở Phase 2.

## Hệ quả

**Tích cực**

- Giảm mạnh nguy cơ container escape

**Tiêu cực và đánh đổi**

- Một số bài lab cần quyền cao hơn sẽ phải thiết kế lại hoặc chuyển sang runtime KubeVirt (Phase 3)
- Shared kernel vẫn còn rủi ro zero-day; cân nhắc gVisor/Kata cho lab nhạy cảm

## Liên quan

- [Mạng và bảo mật](../architecture/networking-security.md)
- [Lộ trình](../roadmap.md)
