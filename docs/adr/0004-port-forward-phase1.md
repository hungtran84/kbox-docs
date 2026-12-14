# ADR 0004: Phase 1 access via kubectl port-forward, localhost OAuth callbacks, non-Secure cookie, ws://

- **Status:** Accepted
- **Date:** 2026-12-14
- **Decided by:** Hưng Trần

## Context

In the early stage the platform is not public; the users are the project owner and a few testers. No domain, TLS or Ingress is needed yet.

## Decision drivers

- Not being public reduces risk while the DB shares the cluster
- Get running early, without depending on a domain or certificates
- A clear upgrade path

## Considered options

- Public Ingress/LoadBalancer with TLS from the start
- Tailscale Operator from Phase 1
- `kubectl port-forward svc/gateway 8080:80`

## Decision

Phase 1 uses **`kubectl -n platform port-forward svc/gateway 8080:80`**. Google/GitHub OAuth uses localhost callbacks (`http://localhost:8080/api/auth/callback/{github,google}`); create a **dedicated GitHub OAuth App for dev**. The cookie is `HttpOnly`, `SameSite=Lax` and **not Secure**; the WebSocket uses `ws://` with a ping/pong heartbeat every 20 to 30 seconds. Upgrade gradually: the **Tailscale Operator** (timing not decided, proposed for Phase 2), then Ingress + TLS (domain trykbox.com) in Phase 3, at which point the Secure cookie, `wss://` and the production OAuth App are enabled.

## Consequences

**Positive**

- Works immediately and is not exposed externally
- No code changes needed when moving to TLS (Secure is enabled via configuration)

**Negative and trade-offs**

- The local port must always be 8080 to match the callbacks
- Port-forward is bound to one gateway pod; if the pod restarts the session breaks
- Cannot serve users outside the cluster

## Related

- [Access mode](../architecture/access-mode.md)
- [Open questions](../open-questions.md)
