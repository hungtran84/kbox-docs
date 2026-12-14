# ADR 0003: Expose only one gateway, one origin for /, /api, /ws

- **Status:** Accepted
- **Date:** 2026-12-14
- **Decided by:** Hưng Trần

## Context

The attack surface needs to be reduced and cookies, CORS and WebSockets simplified while the FE, BE and Terminal Gateway run on the same cluster.

## Decision drivers

- Only one entry point to protect and upgrade (Tailscale, Ingress) later
- SameSite=Lax cookies and no CORS needed
- The BE and Terminal Gateway must not be exposed directly

## Considered options

- Expose the FE, BE and Terminal Gateway separately (multiple origins, CORS needed, more exposure points)
- A single gateway (Nginx or BFF) as the only entry point

## Decision

Only **`svc/gateway` (ClusterIP, :80)** is the entry point. The gateway routes `/` to the FE, `/api` to the BE and `/ws` to the Terminal Gateway on **the same origin**. The BE, Terminal Gateway, PostgreSQL and Redis are all ClusterIP. Do not use NodePort/LoadBalancer for the BE or Terminal Gateway. Hubble UI is only reachable through its own port-forward.

## Consequences

**Positive**

- No CORS needed, the FE calls relative paths
- Moving to Tailscale or Ingress only requires pointing at the gateway; the internal architecture does not change

**Negative and trade-offs**

- The gateway is a single point of failure; HA is needed when public
- The gateway must be configured correctly for Upgrade/Connection and WebSocket timeouts

## Related

- [Access mode](../architecture/access-mode.md)
- [ADR 0004](0004-port-forward-phase1.md)
