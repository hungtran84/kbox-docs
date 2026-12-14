# 3-phase roadmap

Split into 3 compact phases to get a working version on the 3-node K3s cluster with Cilium + Ceph early. The checklists below reflect the plan as of 2026-12-14 (nothing completed yet).

```mermaid
flowchart LR
    p1["Phase 1: MVP 2-3 weeks<br/>End-to-end, port-forward"] --> p2["Phase 2: Hardening & UX<br/>safer, provisioning under 3s"] --> p3["Phase 3: Scaling<br/>KubeVirt, public, multi-cluster"]
```

## Phase 1: MVP (2 to 3 weeks), end-to-end, access via port-forward

On K3s that already has Cilium + Ceph. Goal: a user signs in, creates a lab, fixes a broken Pod in the terminal, and the lab destroys itself.

- [ ] Gateway (ClusterIP) + FE + BE
- [ ] CNPG PostgreSQL (Ceph RBD) + Redis
- [ ] Access via `kubectl port-forward svc/gateway 8080:80`
- [ ] Google/GitHub OAuth with localhost callbacks (dedicated GitHub OAuth App for dev)
- [ ] Non-Secure cookie, `ws://` with a 20 to 30 second heartbeat
- [ ] Go operator for the LabSession CRD (`kbox.trykbox.com/v1alpha1`) with vCluster (emptyDir) + Bastion pod
- [ ] xterm.js terminal through the Terminal Gateway (JWT)
- [ ] TTL 2 hours, idle 30 minutes
- [ ] ResourceQuota + PriorityClass
- [ ] Basic default-deny CiliumNetworkPolicy (because the DB shares the cluster)
- [ ] 3 to 5 Pod debugging labs: CrashLoopBackOff, ImagePullBackOff, OOMKilled, wrong Service selector

## Phase 2: Hardening and UX, safer and provisioning under 3 seconds

- [ ] Kyverno + Pod Security restricted
- [ ] FQDN allowlist (`toFQDNs` + DNS proxy)
- [ ] Hubble dashboard
- [ ] Local registry pull-through cache on Ceph
- [ ] Grader Job that grades based on actual state
- [ ] Warm pool of 3 to 5 standby vClusters
- [ ] Prometheus/Grafana tracking active labs, resources, max-pods and disk
- [ ] (Proposed, not decided) Tailscale Operator exposing `svc/gateway` to the tailnet if testers outside the dev machine need access

## Phase 3: Scaling, KubeVirt, public access and multi-cluster

- [ ] KubeVirt (disks on Ceph RBD) for node/OS/etcd-level labs
- [ ] Multi-step labs with hints and learning progress
- [ ] When going public: Ingress + TLS to `svc/gateway` (domain trykbox.com), enable Secure cookie, `wss://`, production OAuth App
- [ ] When 3 nodes are no longer enough: keep the platform plane on the current cluster and connect the Lab Operator to new K3s sandbox clusters

!!! note "Change from the first design draft"
    Default-deny egress and quotas were moved up to Phase 1 (instead of Phase 2) because the DB shares the cluster with labs. The FQDN allowlist and Kyverno remain in Phase 2.

For open items (Tailscale, CPU/disk figures, max-pods, FQDN PoC) see [Open questions](open-questions.md).
