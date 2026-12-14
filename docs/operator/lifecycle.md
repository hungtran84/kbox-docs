# 2-hour lab lifecycle

Sequence diagram from SSO sign-in until the lab is destroyed automatically. Precondition: the user has run `kubectl port-forward svc/gateway 8080:80`, so every request shares the origin `http://localhost:8080` (see [Access mode](../architecture/access-mode.md)).

```mermaid
sequenceDiagram
    actor U as User (Browser, localhost:8080)
    participant GW as Gateway (Nginx/BFF, ClusterIP)
    participant API as API & Auth (OIDC + Quota)
    participant OP as Lab Operator (K8s Controller)
    participant SB as Lab Sandbox (NS + vCluster + Bastion)
    participant TG as Terminal GW (PTY Proxy, ClusterIP)

    Note over U,TG: Precondition: kubectl port-forward svc/gateway 8080:80, all requests share the origin http://localhost:8080

    U->>GW: 1. SSO sign-in: /api/auth/... (callback localhost:8080)
    GW->>API: Proxy /api (ClusterIP)
    API-->>U: Session cookie HttpOnly, SameSite=Lax, not Secure

    U->>GW: 2. Click Start Lab (POST /api/labs)
    GW->>API: Proxy /api
    API->>API: Check quota (at most 1 active lab per user)
    API->>OP: 3. Create LabSession CRD (TTL = 2h, idle = 30m, labId)
    OP->>SB: 4. Create NS + CiliumNetworkPolicy + ResourceQuota + vCluster (emptyDir), or claim from the Warm Pool
    OP->>SB: 5. Inject broken manifest + create Bastion Pod
    SB-->>OP: vCluster API and broken Pods ready (~10-15s, under 3s with Warm Pool)
    OP-->>API: Update status = Ready

    U->>GW: 6. Open ws://localhost:8080/ws with a short-lived JWT
    GW->>TG: Proxy /ws (Upgrade)
    TG->>SB: Validate JWT + ownership, open PTY into the Bastion (only sees the vCluster)
    Note over TG: Ping/pong heartbeat every 20-30s keeps the WebSocket alive through port-forward and the gateway. The user fixes the issue with kubectl within at most 2 hours.

    U->>GW: 7. Click Verify Lab (/api)
    GW->>API: Proxy /api
    API->>OP: Trigger Grader Job in the sandbox
    OP->>SB: Check Pod Running/Ready and HTTP 200
    SB-->>API: Pass: store result and score in PostgreSQL

    Note over U,TG: TTL 2h expires (or user clicks Stop, or idle 30m): the Operator automatically deletes the Namespace and reclaims all resources
    OP->>SB: 8. Delete Namespace + vCluster (emptyDir disappears with the Pods, no PVC to clean up)
```

## Main steps

1. **SSO sign-in.** The OAuth callback goes to `localhost:8080` (Phase 1). The API issues a session cookie that is `HttpOnly`, `SameSite=Lax` and not Secure.
2. **Click Start Lab.** The API checks the quota: at most 1 active lab per user, with rate limiting; Redis holds a distributed lock that prevents clicking Start twice.
3. **Create the LabSession.** The API only creates the CRD with a 2-hour TTL, a 30-minute idle timeout and the `labId`. Everything after that belongs to the operator.
4. **Build the sandbox.** The operator creates the Namespace, CiliumNetworkPolicy, ResourceQuota and vCluster (emptyDir), or claims an existing vCluster from the warm pool.
5. **Inject the bug and the Bastion.** The broken manifest of the lab is loaded and a Bastion pod with the vCluster kubeconfig is created. This takes about 10 to 15 seconds, under 3 seconds with the warm pool. The operator updates `status.phase` to `Ready`.
6. **Open the terminal.** The browser opens `ws://localhost:8080/ws` with a short-lived JWT. The Terminal Gateway validates the JWT and ownership of `labSessionId`, then opens a PTY into the Bastion (which only sees the vCluster). Ping/pong heartbeat every 20 to 30 seconds.
7. **Verify.** The user clicks Verify, and the operator runs the Grader Job in the sandbox to check Pod Running/Ready and HTTP 200; the result and score are stored in PostgreSQL.
8. **Reclaim.** When the 2-hour TTL expires, the user clicks Stop, or the lab is idle for 30 minutes, the operator deletes the Namespace and vCluster. Thanks to emptyDir there is no PVC to clean up.

## Why orchestrate with an operator

Reclamation is performed by a controller instead of `setTimeout` in the backend, so labs are still cleaned up even if the API server restarts. If the vCluster control plane pod is rescheduled, the lab state is lost and the user has to recreate the lab (see [Storage](../architecture/storage.md)).
