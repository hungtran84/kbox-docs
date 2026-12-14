# ADR 0005: Labs use emptyDir, Ceph only for CNPG, registry and KubeVirt

- **Status:** Accepted
- **Date:** 2026-12-14
- **Decided by:** Hưng Trần

## Context

There may be 80 to 120 concurrent labs, each living at most 2 hours. Ceph is the cluster storage.

## Decision drivers

- Avoid creating/deleting hundreds of short-lived PVCs on Ceph
- Reduce provisioning latency
- Platform data still needs to be durable

## Considered options

- One Ceph PVC per lab
- emptyDir for labs, Ceph for persistent platform data

## Decision

The vCluster of each lab uses **emptyDir** and gets no Ceph PVC; the ResourceQuota sets `persistentvolumeclaims: "0"`. **Ceph RBD** is used for CNPG PostgreSQL, the registry/pull-through cache and KubeVirt VM disks (Phase 3). Redis: emptyDir or a small PVC, not decided.

## Consequences

**Positive**

- Cleaning up a lab only requires deleting the Namespace
- Ceph is not overloaded by short-lived volumes

**Negative and trade-offs**

- If the vCluster control plane pod is rescheduled, the entire lab state is lost; this should be made clear in the UI
- emptyDir and logs live on the node's local disk, which can fill up; tight imageGC and ephemeral-storage limits are needed

## Related

- [Storage](../architecture/storage.md)
- [Capacity](../architecture/capacity.md)
