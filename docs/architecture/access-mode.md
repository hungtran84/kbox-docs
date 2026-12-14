# Chế độ truy cập

Giai đoạn đầu kbox **không public**. Không có Ingress, LoadBalancer hay domain; chỉ có một Service `gateway` kiểu ClusterIP, và người dùng (chủ dự án cùng vài tester) mở đường vào bằng `kubectl port-forward`. Quyết định này nằm ở [ADR 0003](../adr/0003-single-gateway-single-origin.md) và [ADR 0004](../adr/0004-port-forward-phase1.md).

## Lệnh truy cập

```bash
# Phase 1: truy cập qua port-forward, không có Ingress/LoadBalancer public
kubectl -n platform port-forward svc/gateway 8080:80

# Mở trình duyệt: http://localhost:8080
#   /      -> Next.js (FE)
#   /api   -> API & Auth (OIDC, REST)
#   /ws    -> Terminal Gateway (WebSocket, ws://localhost:8080/ws)

# Callback OAuth dev (GitHub OAuth App riêng cho dev):
#   http://localhost:8080/api/auth/callback/github
#   http://localhost:8080/api/auth/callback/google
```

## Chi tiết từng chủ đề

| Chủ đề | Phase 1 (port-forward, không public) | Lưu ý khi triển khai |
| --- | --- | --- |
| Điểm vào | Chỉ `svc/gateway` (Nginx hoặc BFF). FE, BE, Terminal Gateway, PostgreSQL, Redis đều là ClusterIP | Không dùng NodePort/LoadBalancer cho BE hay Terminal Gateway. Hubble UI cũng chỉ truy cập bằng port-forward riêng |
| Một origin | `http://localhost:8080` phục vụ `/`, `/api` và `/ws`. Gateway proxy `/` sang FE, `/api` sang BE, `/ws` sang Terminal Gateway | Cùng origin nên không cần CORS, cookie `SameSite=Lax` hoạt động bình thường, FE gọi đường dẫn tương đối |
| OAuth Google / GitHub | Callback localhost. Tạo **GitHub OAuth App riêng cho dev** với callback `http://localhost:8080/api/auth/callback/github`. Google OAuth client thêm redirect `http://localhost:8080/api/auth/callback/google` | Cổng local phải luôn là 8080 để khớp callback. Không dùng chung OAuth App với môi trường public sau này |
| Cookie | `HttpOnly`, `SameSite=Lax`, **không** đặt `Secure` (vì chạy http://localhost) | Không dùng tiền tố `__Host-` hoặc `__Secure-` vì bắt buộc Secure. Khi lên TLS thì bật Secure bằng cấu hình, không sửa code |
| WebSocket | `ws://localhost:8080/ws` kèm JWT ngắn hạn. Heartbeat ping/pong mỗi 20 đến 30 giây | Heartbeat tránh bị ngắt do idle ở gateway (`proxy_read_timeout`) hoặc kết nối port-forward. Gateway cần bật header `Upgrade`/`Connection` cho `/ws` |
| Giới hạn của port-forward | Phù hợp dev và vài tester, mỗi người tự chạy port-forward | `kubectl port-forward` gắn vào một Pod của gateway lúc khởi động; Pod restart thì phiên bị đứt và phải chạy lại. Không phục vụ được người dùng ngoài cụm |

!!! warning "Cookie không Secure chỉ dành cho Phase 1"
    Cookie không Secure và `ws://` chỉ chấp nhận được vì traffic đi qua tunnel port-forward tới `localhost`. Khi mở ra ngoài (Tailscale HTTPS hoặc Ingress) phải bật Secure, dùng `wss://` và đăng ký OAuth App riêng với redirect URI mới.

## Ba bước nâng cấp truy cập

```mermaid
flowchart LR
    a["Hiện tại<br/>kubectl port-forward"] --> b["Tiếp theo<br/>Tailscale Operator"] --> c["Sau cùng<br/>Ingress + TLS public"]
```

1. **Hiện tại, kubectl port-forward.** Truy cập `http://localhost:8080`, cookie không Secure, `ws://`. Phù hợp Phase 1 và nội bộ.
2. **Tiếp theo, Tailscale Operator.** Expose `svc/gateway` lên tailnet để tester truy cập bằng tên MagicDNS, vẫn không public. Tailscale có thể cấp HTTPS cho tailnet; khi đó đổi callback OAuth sang domain tailnet, bật cookie Secure và dùng `wss://`.
3. **Sau cùng, public Ingress với TLS.** Thêm domain (dự kiến **trykbox.com**), cert-manager, Ingress hoặc Gateway API trỏ vào đúng `svc/gateway`. Bật Secure cookie, HSTS, `wss://`, rate-limit ở biên, đăng ký OAuth App và redirect URI production. Kiến trúc bên trong không đổi vì gateway đã là điểm vào duy nhất.

Thời điểm đưa Tailscale vào chưa chốt, xem [Câu hỏi mở](../open-questions.md).
