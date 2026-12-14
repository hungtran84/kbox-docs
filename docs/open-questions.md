# Open questions

Items that are undecided or need verification before scaling. Update this page when conclusions are reached, and record an ADR if a decision changes.

| # | Question | Status | Impact |
| --- | --- | --- | --- |
| 1 | Is the "2 CPU / 3Gi" quota limits or requests? | Currently interpreted as **limits** | Determines how ResourceQuota, LimitRange and overcommit are set |
| 2 | How many CPU cores per node? | Unknown | Cannot conclude on CPU for 120 labs |
| 3 | How much disk per node? | Unknown | 480Gi of emptyDir at 120 labs, excluding images |
| 4 | `max-pods` of 110 per node vs ~960 pods at 120 labs | Must be addressed before scaling | `max-pods` must be raised, Cilium pod CIDR checked |
| 5 | Does the FQDN allowlist work through vCluster's CoreDNS? | PoC needed | Determines the reliability of the egress policy |
| 6 | When to introduce the Tailscale Operator? | Proposed for Phase 2, not decided | Affects how testers get access |
| 7 | Should Redis enable persistence? | Not decided | emptyDir or a small PVC on Ceph |
| 8 | OIDC in Go or Auth.js? | Not decided (both are in the decision) | Where login sessions are kept |
| 9 | Concrete FQDN allowlist | Finalized per lab | Content of the `toFQDNs` policy |
| 10 | Value of the `platform-critical` PriorityClass | Not in the original design | Eviction order between platform and labs |

## 1. Quota: limits or requests

The design interprets **2 CPU / 3Gi as limits** (`limits.cpu`, `limits.memory`), with 4Gi as `limits.ephemeral-storage` and 20 Pods. Hưng Trần needs to confirm this. If they are actually requests, `requests.*` must be added to the ResourceQuota and the overcommit part in [Capacity](architecture/capacity.md) recalculated. Note that a quota that only sets limits requires every pod in the lab to declare limits (or a default LimitRange).

## 2 and 3. CPU and disk per node

- **CPU:** each lab is assumed to use ~0.5 to 1 vCPU (60 to 120 vCPU at 120 labs), while the total limit is 240 vCPU, so this relies on overcommit. The actual core count of the 3 nodes is needed.
- **Disk:** `ephemeral-storage` of 4Gi x 120 labs is 480Gi on local disk, excluding image layers. The disk size per node and the imageGC configuration are needed.

## 4. max-pods

The default is 110 per node, i.e. 330 across the cluster. Assuming ~8 host pods per lab, 120 labs need ~960 pods. To do: raise the kubelet `max-pods` (on K3s via `kubelet-arg`), check the per-node pod CIDR range of Cilium (the default /24 only has 254 IPs), and monitor with Prometheus in Phase 2.

## 5. PoC: FQDN allowlist through vCluster CoreDNS

FQDN-based egress (`toFQDNs`) only works when DNS goes through the Cilium DNS proxy. vCluster may run its own CoreDNS, so pods inside the lab may not take the DNS path the policy expects. The PoC needs to check:

- Do pods synced down to the host by vCluster resolve through the host kube-dns or through vCluster's CoreDNS?
- Does the `dns` rule in the CiliumNetworkPolicy capture queries from vCluster's CoreDNS?
- If not, does vCluster need to be configured to use the host DNS, or does a policy need to target the vCluster CoreDNS pod?

## 6. Tailscale timing

The proposal is to introduce the Tailscale Operator in Phase 2 if testers outside the dev machine need access. Not decided. When HTTPS is enabled on the tailnet, the OAuth callbacks change, the Secure cookie is enabled and `wss://` is used.

## Other recorded risks

- vCluster uses a shared kernel and does not fully protect against kernel zero-days if arbitrary images are allowed; consider gVisor or Kata for sensitive labs.
- Ceph and labs share the RAM/disk of the 3 nodes, so the Ceph reserve sits within the 25% held back.
- If the vCluster control plane pod is rescheduled, the lab state is lost (a consequence of emptyDir); this should be made clear in the UI.
- `kubectl port-forward` attaches to one gateway pod; if the pod restarts the session breaks.
