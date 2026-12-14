# Vòng đời lab 2 giờ

Sơ đồ tuần tự từ lúc user đăng nhập SSO tới khi lab tự huỷ. Điều kiện: user đã chạy `kubectl port-forward svc/gateway 8080:80`, nên mọi request cùng origin `http://localhost:8080` (xem [Chế độ truy cập](../architecture/access-mode.md)).

```mermaid
sequenceDiagram
    actor U as User (Browser, localhost:8080)
    participant GW as Gateway (Nginx/BFF, ClusterIP)
    participant API as API & Auth (OIDC + Quota)
    participant OP as Lab Operator (K8s Controller)
    participant SB as Lab Sandbox (NS + vCluster + Bastion)
    participant TG as Terminal GW (PTY Proxy, ClusterIP)

    Note over U,TG: Điều kiện: kubectl port-forward svc/gateway 8080:80, mọi request cùng origin http://localhost:8080

    U->>GW: 1. Đăng nhập SSO: /api/auth/... (callback localhost:8080)
    GW->>API: Proxy /api (ClusterIP)
    API-->>U: Session cookie HttpOnly, SameSite=Lax, không Secure

    U->>GW: 2. Bấm Start Lab (POST /api/labs)
    GW->>API: Proxy /api
    API->>API: Kiểm tra quota (tối đa 1 lab active mỗi user)
    API->>OP: 3. Tạo CRD LabSession (TTL = 2h, idle = 30p, labId)
    OP->>SB: 4. Tạo NS + CiliumNetworkPolicy + ResourceQuota + vCluster (emptyDir), hoặc nhận từ Warm Pool
    OP->>SB: 5. Inject manifest lỗi + tạo Bastion Pod
    SB-->>OP: vCluster API và Pod lỗi đã sẵn sàng (~10-15s, dưới 3s nếu Warm Pool)
    OP-->>API: Cập nhật status = Ready

    U->>GW: 6. Mở ws://localhost:8080/ws kèm JWT ngắn hạn
    GW->>TG: Proxy /ws (Upgrade)
    TG->>SB: Kiểm tra JWT + ownership, mở PTY vào Bastion (chỉ thấy vCluster)
    Note over TG: Heartbeat ping/pong mỗi 20-30s giữ WebSocket sống qua port-forward và gateway. User dùng kubectl sửa lỗi trong tối đa 2 giờ.

    U->>GW: 7. Bấm Verify Lab (/api)
    GW->>API: Proxy /api
    API->>OP: Trigger Grader Job trong sandbox
    OP->>SB: Kiểm tra Pod Running/Ready và HTTP 200
    SB-->>API: Pass: lưu kết quả và điểm vào PostgreSQL

    Note over U,TG: Hết TTL 2h (hoặc user bấm Stop, hoặc idle 30p): Operator tự động xoá Namespace và thu hồi toàn bộ tài nguyên
    OP->>SB: 8. Delete Namespace + vCluster (emptyDir mất theo Pod, không có PVC để dọn)
```

## Các bước chính

1. **Đăng nhập SSO.** OAuth callback về `localhost:8080` (Phase 1). API cấp session cookie `HttpOnly`, `SameSite=Lax`, không Secure.
2. **Bấm Start Lab.** API kiểm tra quota: tối đa 1 lab active mỗi user, có rate-limit; Redis giữ khoá phân tán chống bấm Start hai lần.
3. **Tạo LabSession.** API chỉ tạo CRD với TTL 2 giờ, idle 30 phút và `labId`. Sau đó mọi việc nằm ở Operator.
4. **Dựng sandbox.** Operator tạo Namespace, CiliumNetworkPolicy, ResourceQuota, vCluster (emptyDir), hoặc nhận một vCluster có sẵn từ Warm Pool.
5. **Inject lỗi và Bastion.** Nạp manifest lỗi của bài lab, tạo Bastion Pod với kubeconfig của vCluster. Thời gian khoảng 10 đến 15 giây, dưới 3 giây nếu dùng Warm Pool. Operator cập nhật `status.phase` thành `Ready`.
6. **Mở terminal.** Trình duyệt mở `ws://localhost:8080/ws` kèm JWT ngắn hạn. Terminal Gateway kiểm tra JWT và ownership của `labSessionId` rồi mở PTY vào Bastion (chỉ thấy vCluster). Heartbeat ping/pong mỗi 20 đến 30 giây.
7. **Verify.** User bấm Verify, Operator chạy Grader Job trong sandbox kiểm tra Pod Running/Ready và HTTP 200; kết quả và điểm lưu vào PostgreSQL.
8. **Thu hồi.** Hết TTL 2 giờ, hoặc user bấm Stop, hoặc idle 30 phút thì Operator xoá Namespace và vCluster. Nhờ emptyDir không có PVC để dọn.

## Vì sao điều phối bằng Operator

Thu hồi do controller thực hiện thay vì `setTimeout` trong Backend, nên lab vẫn được dọn sạch kể cả khi API server bị restart. Nếu Pod control plane của vCluster bị reschedule thì state lab mất và user phải tạo lại (xem [Lưu trữ](../architecture/storage.md)).
