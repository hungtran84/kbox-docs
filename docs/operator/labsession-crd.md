# LabSession CRD

The `LabSession` CRD fully separates the web/API layer from the infrastructure orchestration layer. The backend only creates this object; the Go operator (controller-runtime) creates the Namespace, vCluster (emptyDir), Bastion pod, CiliumNetworkPolicy and ResourceQuota, and deletes them on time after **7200 seconds** or after **1800 seconds** idle. See [ADR 0006](../adr/0006-go-operator-labsession.md).

- API group: `kbox.trykbox.com`, version `v1alpha1`, kind `LabSession`
- Scope: namespaced, objects live in the `lab-control-plane` namespace
- Each lab runs in its own sandbox namespace (for example `lab-9f2a`)

!!! note "API group rename"
    The original design (IT Lab) used the group `lab.platform.io` and the label `lab.platform.io/role`. When the product was renamed to kbox, the group became `kbox.trykbox.com` and the label `kbox.trykbox.com/role`. The group sits under the `trykbox.com` domain (the future public domain); this is a naming convention and does not require the domain to be public.

## Example object

```yaml
apiVersion: kbox.trykbox.com/v1alpha1
kind: LabSession
metadata:
  name: lab-u1042-fix-pod-9f2a
  namespace: lab-control-plane
spec:
  userId: "u1042"
  labId: "k8s-debug-crashloop-01"
  runtime: "vcluster"          # Default. "kubevirt" is only enabled in Phase 3 for node/OS-level labs
  ttlSeconds: 7200             # Automatically destroyed after 2 hours
  idleTimeoutSeconds: 1800     # Destroyed early after 30 minutes without interaction
  storage: "emptyDir"          # No Ceph PVC is provisioned per lab
  networkProfile: "restricted-egress"   # CiliumNetworkPolicy default-deny + FQDN allowlist
  resources:                   # Applied to the ResourceQuota of the lab namespace
    cpuLimit: "2"
    memoryLimit: "3Gi"
    ephemeralStorage: "4Gi"
    maxPods: 20
status:
  phase: Ready                 # Pending -> Provisioning -> Ready -> Expiring -> Deleted
  sandboxNamespace: "lab-9f2a"
  claimedFromWarmPool: true
  expiresAt: "2026-12-13T20:46:00+07:00"
  checksPassed: false
```

## Fields

| Field | Meaning |
| --- | --- |
| `spec.userId` | User who owns the lab (from API & Auth) |
| `spec.labId` | Lab name, referring to a folder in the lab content repo (YAML in Git) |
| `spec.runtime` | `vcluster` (default) or `kubevirt` (Phase 3 only) |
| `spec.ttlSeconds` | Maximum lifetime, default 7200 (2 hours) |
| `spec.idleTimeoutSeconds` | Destroy early if there is no interaction, default 1800 (30 minutes) |
| `spec.storage` | `emptyDir`, no Ceph PVC per lab |
| `spec.networkProfile` | `restricted-egress`: CiliumNetworkPolicy default-deny + FQDN allowlist |
| `spec.resources` | Values applied to the ResourceQuota: `cpuLimit`, `memoryLimit`, `ephemeralStorage`, `maxPods` (see [ResourceQuota](../architecture/networking-security.md#priorityclass-and-resourcequota)) |
| `status.phase` | `Pending`, `Provisioning`, `Ready`, `Expiring`, `Deleted` |
| `status.sandboxNamespace` | Sandbox namespace of the lab |
| `status.claimedFromWarmPool` | `true` if the lab was claimed from the warm pool (provisioning under 3 seconds) |
| `status.expiresAt` | Expiration time |
| `status.checksPassed` | Result of the latest Verify |

## Phases

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Provisioning
    Provisioning --> Ready
    Ready --> Expiring: TTL 2h expired, idle 30m, or user clicks Stop
    Expiring --> Deleted
    Deleted --> [*]
```

## What the operator manages

For each LabSession, the operator creates (or claims from the warm pool):

- Sandbox namespace (PSS restricted, labels for Kyverno)
- vCluster (emptyDir, no PVC)
- Bastion pod with a kubeconfig pointing to the vCluster
- CiliumNetworkPolicy set (workload egress, vCluster control plane, bastion ingress)
- ResourceQuota (and LimitRange) based on `spec.resources`, PriorityClass `lab-sandbox`
- Grader Job when the user clicks Verify

On expiry, the operator deletes the Namespace and vCluster; emptyDir disappears with the pods, so there is no PVC to clean up.
