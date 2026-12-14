# Capacity estimate (192GB RAM)

!!! warning "These are calculations, not measurements"
    The numbers below are derived from the assumptions stated here. They need to be measured with a few sample labs and then adjusted.

## Assumptions

- 3 nodes with identical specs (~64GB RAM each).
- 25% (48GB) is reserved for the OS, K3s, Cilium + Hubble, Ceph, CNPG, Redis, FE/BE/Gateway, registry and monitoring.
- The remaining **144GB is the sandbox pool**, matching the 75% cap in [Networking and security](networking-security.md).
- Average usage per lab (vCluster control plane, Bastion and broken Pods) is assumed to be ~1 to 1.5GB. Requests are lower than the 3Gi limit because most of the time users read instructions and type commands.

## Calculations

| Scenario | Calculation | Result | Notes |
| --- | --- | --- | --- |
| RAM budget per lab at 80 labs | 144GB / 80 | 1.8GB | Comfortable |
| RAM budget per lab at 100 labs | 144GB / 100 | 1.44GB | Just enough if the average is ~1.4GB |
| RAM budget per lab at 120 labs | 144GB / 120 | 1.2GB | Only fine if the real average is ≤ 1.2GB |
| Maximum labs at an average of 1.5GB | 144GB / 1.5GB | ~96 labs | Does not reach 120 |
| Maximum labs at an average of 1GB | 144GB / 1GB | ~144 labs | Headroom for 120 labs |
| All labs hit the 3Gi limit | 144GB / 3Gi | ~48 labs | **Worst case**, only avoided through overcommit and idle-destroy |
| Loss of 1 node (~128GB left, 75% = 96GB) | 96GB / 1.2GB | ~80 labs | Fault tolerance: 80 labs survive losing 1 node, 120 labs need all 3 nodes |
| vCluster overhead at 120 labs | 120 x 0.2 to 0.35GB | 24 to 42GB | Already included in the per-lab budget, about 17 to 29% of the 144GB pool |
| Warm pool of 5 standby vClusters | 5 x 0.2 to 0.35GB | ~1 to 1.75GB | Negligible |
| KubeVirt labs (Phase 3) | 144GB / 2 to 4GB | 36 to 72 VMs | Separate limit for this lab type |

## Constraints beyond RAM

### Pods: the max-pods limit

The kubelet default `max-pods` is **110 per node**. The quota allows 20 Pods per lab; in practice an average of ~8 host pods per lab is assumed (vCluster, CoreDNS, Bastion, synced-down workloads). 120 labs means ~960 pods, while 3 nodes x 110 only provide 330. The kubelet `max-pods` must be raised and the per-node pod CIDR range of Cilium checked (the default /24 only has 254 IPs).

### Disk

`ephemeral-storage` of 4Gi x 120 labs is **480Gi** on node disk. emptyDir and logs live on the node's local disk, excluding image layers. The disk size per node is unknown and needs to be confirmed.

### CPU

There is no core count yet to draw a conclusion. Each lab is assumed to actually use ~0.5 to 1 vCPU, i.e. 60 to 120 vCPU at 120 labs. The quota limit of 2 CPU x 120 is 240 vCPU, so this relies on overcommit. The total core count of the 3 nodes is needed.

All three items above are open questions; see [Open questions](../open-questions.md).
