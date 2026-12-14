# kbox

**kbox** (k8s base sandbox) is a hands-on lab platform in the style of LabEx. Users sign in with SSO (Google or GitHub), click to create a lab, and the system provisions a dedicated Kubernetes cluster for about 2 hours so they can work through a task, for example finding and fixing a broken Pod. The lab is then destroyed automatically.

!!! info "General information"
    - Product and CRD name: **kbox** (API group `kbox.trykbox.com/v1alpha1`, kind `LabSession`)
    - Future public domain: **trykbox.com** (Phase 1 is not public)
    - Former names in internal documents: IT Lab, eLab

## Infrastructure and locked decisions

The entire FE, BE, DB and their dependencies run on **a single large 3-node K3s cluster (~192GB RAM total)**. The CNI is **Cilium** (not Flannel) and storage is **Ceph**.

| Topic | Decision | ADR |
| --- | --- | --- |
| Lab runtime | vCluster by default, KubeVirt in Phase 3, no KinD/K3d (Docker-in-Docker) because they need privileged containers | [0001](adr/0001-vcluster-runtime.md) |
| CNI and network policy | Cilium, CiliumNetworkPolicy default-deny egress + FQDN allowlist, Hubble | [0002](adr/0002-cilium-cni-and-network-policy.md) |
| Entry point | A single gateway, one origin for `/`, `/api`, `/ws`; BE and Terminal Gateway are ClusterIP | [0003](adr/0003-single-gateway-single-origin.md) |
| Phase 1 access | `kubectl port-forward svc/gateway 8080:80`, localhost OAuth callbacks, non-Secure cookie, `ws://` | [0004](adr/0004-port-forward-phase1.md) |
| Storage | Labs use emptyDir; Ceph for CNPG PostgreSQL, registry, KubeVirt | [0005](adr/0005-emptydir-vs-ceph.md) |
| Orchestration | Go Operator (controller-runtime), LabSession CRD, TTL 2 hours, idle 30 minutes, warm pool | [0006](adr/0006-go-operator-labsession.md) |
| Quota | PriorityClass + per-lab ResourceQuota (2 CPU / 3Gi / 4Gi / 20 pods) | [0007](adr/0007-resourcequota-priorityclass.md) |
| Pod security | PSS restricted + Kyverno | [0008](adr/0008-pss-restricted-kyverno.md) |
| Terminal | Bastion pod, JWT authentication | [0009](adr/0009-terminal-bastion-jwt.md) |
| Tech stack | Next.js + xterm.js, OIDC in Go or Auth.js, CNPG PostgreSQL + Redis, lab content as YAML in Git | [0010](adr/0010-tech-stack.md) |
| Name and domain | kbox, trykbox.com | [0011](adr/0011-product-name-and-domain.md) |

Estimated load: about **80 to 120 concurrent labs**. The roadmap has **3 phases**; see [Roadmap](roadmap.md).

## Reading order

1. [Architecture overview](architecture/overview.md): requirements, constraints, runtime choice, component diagram.
2. [Components and tech stack](architecture/components.md).
3. [Access mode](architecture/access-mode.md): port-forward, single origin, localhost OAuth.
4. [Networking and security](architecture/networking-security.md): Cilium, quotas, hardening.
5. [Storage](architecture/storage.md) and [Capacity](architecture/capacity.md).
6. [LabSession CRD](operator/labsession-crd.md) and [lab lifecycle](operator/lifecycle.md).
7. [Roadmap](roadmap.md), [ADRs](adr/index.md) and [open questions](open-questions.md).

## Why not public yet

In the early stage kbox has no Ingress, LoadBalancer or domain. Users (the project owner and a few testers) reach it through `kubectl port-forward`. This reduces the attack surface while the DB and labs share the cluster, and because the gateway is already the single entry point, moving to the Tailscale Operator or Ingress + TLS later does not change the internal architecture.
