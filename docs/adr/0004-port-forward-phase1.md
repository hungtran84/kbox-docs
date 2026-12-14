# ADR 0004: Phase 1 truy cập bằng kubectl port-forward, OAuth callback localhost, cookie không Secure, ws://

- **Trạng thái:** Accepted
- **Ngày:** 2026-12-14
- **Người quyết định:** Hưng Trần

## Bối cảnh

Giai đoạn đầu platform không public, người dùng là chủ dự án và vài tester. Chưa cần domain, TLS hay Ingress.

## Các yếu tố quyết định

- Không public giảm rủi ro khi DB cùng cụm
- Chạy sớm, không phụ thuộc domain hay cert
- Có đường nâng cấp rõ ràng

## Các phương án đã xét

- Ingress/LoadBalancer public với TLS ngay từ đầu
- Tailscale Operator ngay Phase 1
- `kubectl port-forward svc/gateway 8080:80`

## Quyết định

Phase 1 dùng **`kubectl -n platform port-forward svc/gateway 8080:80`**. OAuth Google/GitHub dùng callback localhost (`http://localhost:8080/api/auth/callback/{github,google}`); tạo **GitHub OAuth App riêng cho dev**. Cookie `HttpOnly`, `SameSite=Lax`, **không Secure**; WebSocket `ws://` với heartbeat ping/pong 20 đến 30 giây. Nâng cấp dần: **Tailscale Operator** (thời điểm chưa chốt, đề xuất Phase 2) rồi Ingress + TLS (domain trykbox.com) ở Phase 3, lúc đó bật Secure cookie, `wss://` và OAuth App production.

## Hệ quả

**Tích cực**

- Chạy được ngay, không lộ ra ngoài
- Không phải sửa code khi lên TLS (bật Secure bằng cấu hình)

**Tiêu cực và đánh đổi**

- Cổng local phải luôn là 8080 để khớp callback
- Port-forward gắn với một Pod gateway, Pod restart thì phiên đứt
- Không phục vụ được người dùng ngoài cụm

## Liên quan

- [Chế độ truy cập](../architecture/access-mode.md)
- [Câu hỏi mở](../open-questions.md)
