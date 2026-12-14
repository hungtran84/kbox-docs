# ADR 0010: Tech stack: Next.js + xterm.js, OIDC in Go or Auth.js, CNPG PostgreSQL + Redis, lab content as YAML in Git

- **Status:** Accepted
- **Date:** 2026-12-14
- **Decided by:** Hưng Trần

## Context

The MVP needs to ship quickly, be light on RAM, make adding new labs easy and be operated uniformly on K3s.

## Decision drivers

- Smooth terminal over a same-origin WebSocket
- The MVP only needs Google + GitHub
- Adding labs should not require rebuilding the backend

## Considered options

- Keycloak from the start (heavy on RAM)
- OIDC directly in Go or Auth.js
- Lab content in the DB or in a Git repo

## Decision

**Frontend:** Next.js + xterm.js + Tailwind. **Auth:** OIDC directly in Go or Auth.js (Keycloak when SAML/complex RBAC is needed). **Backend and operator:** Go. **Data:** PostgreSQL via CloudNativePG (Ceph RBD) + Redis (rate limiting, realtime, distributed locks). **Gateway:** Nginx or BFF. **Lab content:** YAML in Git (`setup.yaml`, `instructions.md`, `verify.sh`). **Networking/observability:** Cilium + Hubble.

## Consequences

**Positive**

- Adding a lab only requires pushing a YAML folder
- CNPG manages HA/backup itself
- One language (Go) for the BE and the operator

**Negative and trade-offs**

- OIDC in Go vs Auth.js is not decided yet
- Redis persistence is not decided yet

## Related

- [Components and tech stack](../architecture/components.md)
- [Open questions](../open-questions.md)
