# ADR 0001: vCluster as the default runtime, KubeVirt in Phase 3, no KinD/K3d

- **Status:** Accepted
- **Date:** 2026-12-14
- **Decided by:** Hưng Trần

## Context

Each lab needs its own Kubernetes cluster, created within seconds, running on the same 3-node K3s cluster (~192GB RAM) as the DB and backend. A technology for creating a cluster per lab has to be chosen.

## Decision drivers

- Provisioning speed (target under 15 seconds, under 3 seconds with the warm pool)
- RAM overhead per lab (80 to 120 concurrent labs)
- Isolation level when sharing the cluster with the DB
- Supported lab scope

## Considered options

- vCluster: 5 to 15 seconds, ~200 to 350 MB, namespace + policy level isolation, covers ~90% of K8s labs
- KubeVirt (VM + K3s inside the VM): 30 to 90 seconds, 2 to 4 GB, VM-level isolation, supports 100% of labs including node-level ones
- KinD/K3d (Docker-in-Docker): 20 to 40 seconds, 500 MB to 1 GB, but requires privileged containers

## Decision

Use **vCluster as the default runtime** (Phase 1). **Defer KubeVirt to Phase 3** for node/OS-level labs (kubelet, etcd upgrades, Linux kernel), adding it via `runtime: kubevirt` in the same LabSession CRD. **Do not use KinD/K3d** because they need privileged containers, which makes escaping to the host easy on a cluster shared with the DB.

## Consequences

**Positive**

- Fast provisioning, low RAM, fits 80 to 120 concurrent labs
- Adding KubeVirt later does not change the FE/BE architecture
- No privileged containers in the cluster

**Negative and trade-offs**

- Shared kernel: does not fully protect against kernel zero-days if arbitrary images are allowed; image/FQDN whitelisting is needed, consider gVisor/Kata
- Node-level labs are not supported until Phase 3

## Related

- [Architecture overview](../architecture/overview.md)
- [LabSession CRD](../operator/labsession-crd.md)
- [ADR 0006](0006-go-operator-labsession.md)
