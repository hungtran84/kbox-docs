# ADR 0007: PriorityClass and per-lab ResourceQuota (2 CPU / 3Gi / 4Gi / 20 pods)

- **Status:** Accepted
- **Date:** 2026-12-14
- **Decided by:** Hưng Trần

## Context

Lab users can consume all RAM/CPU, causing DB OOMKills or control plane hangs; fork bombs, crypto mining and image pulls can fill up node disks.

## Decision drivers

- Protect the platform (DB, BE) from labs
- Limit each lab and the whole sandbox pool
- Prevent labs from creating PVCs on Ceph

## Considered options

- No quota, rely on idle-destroy
- ResourceQuota + LimitRange + PriorityClass

## Decision

Each lab namespace has a **ResourceQuota**: `limits.cpu: 2`, `limits.memory: 3Gi`, `limits.ephemeral-storage: 4Gi`, `pods: 20`, `persistentvolumeclaims: 0` (2 CPU / 3Gi are interpreted as **limits**), plus a LimitRange. The PriorityClass **`lab-sandbox`** (value 1000, `preemptionPolicy: Never`) is lower than the platform PriorityClass (`platform-critical`) so labs are evicted before the DB/BE. The `platform` namespace uses a high PriorityClass and runs HA across all 3 nodes. The whole sandbox pool has a ResourceQuota cap of at most 75% of cluster resources. Each account gets 1 lab at a time.

## Consequences

**Positive**

- Labs are evicted before the platform under resource pressure
- Unintended PVCs on Ceph are blocked

**Negative and trade-offs**

- The quota only sets limits, so pods must declare limits (or have a default LimitRange)
- Whether these are limits or requests needs confirmation from Hưng Trần; see open questions
- The value of the `platform-critical` PriorityClass is not defined

## Related

- [Networking and security](../architecture/networking-security.md#priorityclass-and-resourcequota)
- [Capacity](../architecture/capacity.md)
- [Open questions](../open-questions.md)
