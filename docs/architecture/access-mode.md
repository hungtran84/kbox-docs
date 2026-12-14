# Access mode

In the early stage kbox is **not public**. There is no Ingress, LoadBalancer or domain; there is only a ClusterIP `gateway` Service, and users (the project owner and a few testers) reach it with `kubectl port-forward`. This decision is recorded in [ADR 0003](../adr/0003-single-gateway-single-origin.md) and [ADR 0004](../adr/0004-port-forward-phase1.md).

## Access command

```bash
# Phase 1: access via port-forward, no public Ingress/LoadBalancer
kubectl -n platform port-forward svc/gateway 8080:80

# Open the browser: http://localhost:8080
#   /      -> Next.js (FE)
#   /api   -> API & Auth (OIDC, REST)
#   /ws    -> Terminal Gateway (WebSocket, ws://localhost:8080/ws)

# Dev OAuth callbacks (dedicated GitHub OAuth App for dev):
#   http://localhost:8080/api/auth/callback/github
#   http://localhost:8080/api/auth/callback/google
```

## Details by topic

| Topic | Phase 1 (port-forward, not public) | Implementation notes |
| --- | --- | --- |
| Entry point | Only `svc/gateway` (Nginx or BFF). FE, BE, Terminal Gateway, PostgreSQL and Redis are all ClusterIP | Do not use NodePort/LoadBalancer for the BE or Terminal Gateway. Hubble UI is also only reachable through its own port-forward |
| Single origin | `http://localhost:8080` serves `/`, `/api` and `/ws`. The gateway proxies `/` to the FE, `/api` to the BE, `/ws` to the Terminal Gateway | Same origin means no CORS, the `SameSite=Lax` cookie works normally, and the FE calls relative paths |
| OAuth Google / GitHub | Localhost callbacks. Create a **dedicated GitHub OAuth App for dev** with callback `http://localhost:8080/api/auth/callback/github`. Add the redirect `http://localhost:8080/api/auth/callback/google` to the Google OAuth client | The local port must always be 8080 to match the callbacks. Do not share the OAuth App with the future public environment |
| Cookie | `HttpOnly`, `SameSite=Lax`, **not** marked `Secure` (because it runs on http://localhost) | Do not use the `__Host-` or `__Secure-` prefixes because they require Secure. When moving to TLS, enable Secure via configuration, without code changes |
| WebSocket | `ws://localhost:8080/ws` with a short-lived JWT. Ping/pong heartbeat every 20 to 30 seconds | The heartbeat prevents idle disconnects at the gateway (`proxy_read_timeout`) or on the port-forward connection. The gateway must enable the `Upgrade`/`Connection` headers for `/ws` |
| Limits of port-forward | Suitable for dev and a few testers, each running their own port-forward | `kubectl port-forward` attaches to one gateway pod at startup; if that pod restarts the session breaks and must be restarted. It cannot serve users outside the cluster |

!!! warning "The non-Secure cookie is only for Phase 1"
    A non-Secure cookie and `ws://` are only acceptable because traffic goes through the port-forward tunnel to `localhost`. When exposing externally (Tailscale HTTPS or Ingress), Secure must be enabled, `wss://` used, and a separate OAuth App registered with the new redirect URI.

## Three access upgrade steps

```mermaid
flowchart LR
    a["Now<br/>kubectl port-forward"] --> b["Next<br/>Tailscale Operator"] --> c["Later<br/>Public Ingress + TLS"]
```

1. **Now, kubectl port-forward.** Access at `http://localhost:8080`, non-Secure cookie, `ws://`. Suitable for Phase 1 and internal use.
2. **Next, Tailscale Operator.** Expose `svc/gateway` to the tailnet so testers can reach it by its MagicDNS name, still not public. Tailscale can provide HTTPS for the tailnet; in that case switch the OAuth callbacks to the tailnet domain, enable the Secure cookie and use `wss://`.
3. **Later, public Ingress with TLS.** Add a domain (planned: **trykbox.com**), cert-manager, and an Ingress or Gateway API pointing to the same `svc/gateway`. Enable the Secure cookie, HSTS, `wss://`, edge rate limiting, and register the production OAuth App and redirect URIs. The internal architecture does not change because the gateway is already the single entry point.

The timing for introducing Tailscale is not decided yet; see [Open questions](../open-questions.md).
