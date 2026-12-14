# Components and tech stack

## Component list

| Component | Role | Service type | Route |
| --- | --- | --- | --- |
| Gateway (Nginx or BFF) | Single entry point, proxies to the FE, BE and Terminal Gateway | ClusterIP (`svc/gateway` :80) | `/`, `/api`, `/ws` |
| Web Frontend | Next.js, two-column layout (instructions + terminal) | ClusterIP | `/` |
| API & Auth Service | Go + OIDC (Google/GitHub), REST, quota checks, creates LabSession | ClusterIP | `/api` |
| Terminal Gateway | Checks JWT + ownership, WebSocket PTY proxy into the Bastion | ClusterIP | `/ws` |
| Lab Operator (Go) | controller-runtime, reconciles the LabSession CRD, TTL, idle, warm pool | not exposed | none |
| CNPG PostgreSQL + Redis | Users, sessions, lab results, TTL, queue, rate limiting, distributed locks | ClusterIP | none |
| Local Registry Cache | Harbor or pull-through cache, stored on Ceph | ClusterIP | none |
| Cilium + Hubble | CNI, CiliumNetworkPolicy, DNS proxy for FQDN, flow observability | Hubble relay/UI ClusterIP only | none |
| Lab Bastion Pod | Lightweight pod with kubectl, k9s and a kubeconfig pointing to the vCluster | not exposed | none |
| vCluster Sandbox | Isolated virtual cluster, K3s API + broken Pods, uses emptyDir | not exposed | none |
| Grader Job | Checks Pod/Service state, returns Pass/Fail | Job | none |

Hubble UI is only reachable through its own port-forward, not through the gateway.

## Tech stack

| Component | Proposed technology | Rationale |
| --- | --- | --- |
| Frontend & terminal UI | Next.js + xterm.js + Tailwind | Two-column layout (instructions + terminal), smooth WebSocket connection over the same-origin `/ws` |
| Gateway / BFF | Nginx or a Go/Next.js BFF, `gateway` Service as ClusterIP | A single entry point, routing `/`, `/api`, `/ws` on one origin; Tailscale or Ingress can be attached here later |
| Auth / SSO | Auth.js or OIDC directly in Go (or Keycloak later) | The MVP only needs Google + GitHub, so handling OIDC directly in the backend keeps RAM low; move to Keycloak when SAML/complex RBAC is needed |
| Backend & Lab Operator | Go (REST/WS API + controller-runtime) | Same client-go ecosystem; the operator manages the LabSession CRD in a lightweight way and reconciles the 2-hour TTL and 30-minute idle timeout reliably |
| Database & state | PostgreSQL (CloudNativePG) on Ceph RBD + Redis | CNPG manages HA/backup itself; Redis handles rate limiting, realtime state and a distributed lock that prevents a user from clicking Start twice |
| Networking & observability | Cilium + Hubble | CiliumNetworkPolicy, DNS proxy for the FQDN allowlist, flow visibility between namespaces |
| Lab definition (content) | YAML in a Git repo (`setup.yaml` + `instructions.md` + `verify.sh`) | Adding a new lab only requires pushing a YAML folder, no backend rebuild |
| Speed optimization (under 3 seconds) | Warm Pool Controller | Keeps 3 to 5 empty vClusters on standby; when the user clicks Start it only needs to assign the userId and inject the broken manifest |

!!! note "OIDC: Go or Auth.js"
    Both options are part of the locked decision (see [ADR 0010](../adr/0010-tech-stack.md)). The default leans toward OIDC directly in Go to keep RAM low; Auth.js fits if you want Next.js to handle login sessions. Both use the same `/api/auth/callback/{github,google}` callback on the same origin.

## Lab content

Each lab is a folder in Git:

```text
labs/
  k8s-debug-crashloop-01/
    setup.yaml        # broken manifest injected into the vCluster
    instructions.md   # task shown in the left column
    verify.sh         # grading script based on actual state
```

`labId` in [LabSession](../operator/labsession-crd.md) refers to this folder name. The first labs (Phase 1): CrashLoopBackOff, ImagePullBackOff, OOMKilled, wrong Service selector.

## Warm pool

The Warm Pool Controller keeps 3 to 5 empty vClusters ready. When a user clicks Start, the operator assigns the userId, injects the broken manifest and creates the Bastion, which cuts provisioning time from 10 to 15 seconds to under 3 seconds. The cost is only about 1 to 1.75GB of RAM for 5 standby vClusters (see [Capacity](capacity.md)).
