# Storage

Separate **persistent data (platform)** from **ephemeral data (labs)** so that Ceph is not burdened by hundreds of short-lived volumes. See [ADR 0005](../adr/0005-emptydir-vs-ceph.md).

| Component | Location | Reason |
| --- | --- | --- |
| CNPG PostgreSQL | Ceph RBD StorageClass (PVC) | User data and lab results; must be durable, with backup/HA managed by CNPG |
| Registry / pull-through cache | Ceph RBD (PVC) | Image cache shared by all labs; losing the cache only makes things slower, no data is lost |
| KubeVirt VM disks (Phase 3) | Ceph RBD (PVC) | VMs need a durable disk for the whole lab session; RBD supports block mode, which suits KubeVirt |
| vCluster of each lab | emptyDir (no PVC) | Labs live at most 2 hours and do not need persistence. Avoids creating/deleting hundreds of PVCs on Ceph, avoids extra provisioning latency, and cleanup only requires deleting the Namespace |
| Redis | Optional: emptyDir or a small PVC on Ceph | Only holds rate limits, locks and pub/sub. It can be rebuilt if lost. Whether to enable persistence is still to be decided |

!!! warning "Consequence of emptyDir"
    If the vCluster control plane pod is rescheduled (node failure, eviction due to resource pressure), the entire lab state is lost and the user has to recreate the lab. This is an acceptable trade-off for 2-hour labs but should be made clear in the UI. The ResourceQuota sets `persistentvolumeclaims: "0"` in lab namespaces so nobody accidentally creates PVCs on Ceph.

## Local node disk

emptyDir and logs live on the **node's local disk**, not on Ceph. With 4Gi of ephemeral-storage per lab, 120 labs take 480Gi of node disk (excluding image layers). Tight imageGC thresholds and ephemeral-storage limits are needed; the disk size per node is unknown, see [Capacity](capacity.md) and [Open questions](../open-questions.md).
