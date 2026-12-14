# ADR 0003: Chỉ expose một gateway, một origin cho /, /api, /ws

- **Trạng thái:** Accepted
- **Ngày:** 2026-12-14
- **Người quyết định:** Hưng Trần

## Bối cảnh

Cần giảm mặt tấn công và đơn giản hoá cookie, CORS, WebSocket khi FE, BE và Terminal Gateway cùng chạy trên cụm.

## Các yếu tố quyết định

- Chỉ một điểm vào để bảo vệ và nâng cấp (Tailscale, Ingress) sau này
- Cookie SameSite=Lax và không cần CORS
- BE và Terminal Gateway không được lộ trực tiếp

## Các phương án đã xét

- Expose riêng FE, BE, Terminal Gateway (nhiều origin, cần CORS, nhiều điểm lộ)
- Một gateway (Nginx hoặc BFF) làm điểm vào duy nhất

## Quyết định

Chỉ **`svc/gateway` (ClusterIP, :80)** là điểm vào. Gateway định tuyến `/` sang FE, `/api` sang BE, `/ws` sang Terminal Gateway trên **cùng một origin**. BE, Terminal Gateway, PostgreSQL và Redis đều là ClusterIP. Không dùng NodePort/LoadBalancer cho BE hay Terminal Gateway. Hubble UI chỉ truy cập bằng port-forward riêng.

## Hệ quả

**Tích cực**

- Không cần CORS, FE gọi đường dẫn tương đối
- Nâng lên Tailscale hoặc Ingress chỉ cần trỏ vào gateway, kiến trúc bên trong không đổi

**Tiêu cực và đánh đổi**

- Gateway là điểm lỗi tập trung; cần HA khi public
- Gateway phải cấu hình đúng Upgrade/Connection và timeout cho WebSocket

## Liên quan

- [Chế độ truy cập](../architecture/access-mode.md)
- [ADR 0004](0004-port-forward-phase1.md)
