# Networking and security

The FE, BE, PostgreSQL and lab sandboxes share the same 3 K3s nodes, so defense in depth is needed from the start. The cluster CNI is **Cilium**, not Flannel.

!!! info "Cilium is the CNI, not Flannel"
    K3s is installed with `--flannel-backend=none --disable-network-policy`. All documents and policies use **CiliumNetworkPolicy** instead of standard NetworkPolicy, because FQDN-based egress, entities (`host`, `kube-apiserver`) and `egressDeny` are required. Pods in lab namespaces are subject to policy at the host node level, including pods synced down by vCluster. See [ADR 0002](../adr/0002-cilium-cni-and-network-policy.md).

## Protection layers

| Protection layer | Concrete design on the 3-node K3s cluster | Risk blocked |
| --- | --- | --- |
| 3-node placement and PriorityClass | High PriorityClass for the `platform` namespace (Gateway, FE, BE, CNPG PostgreSQL, Redis), low PriorityClass for labs (`lab-sandbox`). Run the platform HA across all 3 nodes and set a ResourceQuota cap on the whole sandbox pool (at most 75% of cluster resources) | Lab users consuming all RAM/CPU, causing DB OOMKills or control plane hangs |
| CiliumNetworkPolicy | The operator attaches a default-deny egress CiliumNetworkPolicy to each `lab-*` namespace: only intra-lab traffic, the DNS proxy to kube-dns, the Local Registry Cache and an FQDN allowlist via `toFQDNs` are opened. `egressDeny` blocks host, remote-node, kube-apiserver, the metadata IP `169.254.169.254` and the platform/database namespaces | Users inside lab pods scanning the internal network, connecting directly to PostgreSQL/Redis, calling admin APIs or downloading payloads from arbitrary domains |
| Hubble | Enable Hubble (relay + UI, ClusterIP only) to inspect flows, drops and DNS queries per lab namespace. Used to debug policies and investigate abuse | Misconfigured policies are hard to detect, suspicious behavior leaves no trace |
| Pod Security and Kyverno | Enforce Pod Security Standards at the **restricted** level on `lab-*` namespaces and use Kyverno to block privileged, hostPath, hostNetwork, hostPID, allowPrivilegeEscalation and mounting the Docker/containerd socket | Container escape from a lab pod gaining root on a K3s node |
| Secure web terminal | No exec access to the K3s host. Each lab has 1 ultra-light Bastion pod that holds only a kubeconfig pointing to the vCluster API. The Terminal Gateway (ClusterIP, behind the gateway at `/ws`) validates the JWT + ownership of `labSessionId` before opening a PTY into that Bastion pod. Policy only allows the Terminal Gateway to reach the Bastion | Users escalating privileges to view other users' Pods or Secrets on the host cluster |
| Quota and abuse prevention | ResourceQuota + LimitRange per namespace (2 CPU, 3Gi RAM, 4Gi ephemeral-storage, at most 20 Pods), at most 1 concurrent lab per account, and automatic destruction after 30 minutes idle | Fork bombs, crypto mining, image pulls filling up node disks |

## Pros and cons of the all-in-one model on 3-node K3s

=== "Advantages"

    - Optimized infrastructure cost at the MVP stage, reusing the 3 large existing nodes.
    - Uniform operations with GitOps (Argo CD or Flux): apps, DB and the Lab Operator share one deploy and monitoring process.
    - Cilium provides L3/L4 + FQDN policies and Hubble out of the box, so no extra tooling is needed for isolation and observability.
    - An in-cluster local registry pull-through cache makes lab image pulls take only 1 to 2 seconds and avoids Docker Hub rate limits.
    - Easy to move sandboxes to separate K3s clusters or workers later, because the API only communicates through the LabSession CRD.

=== "Considerations"

    - The shared kernel with vCluster does not fully protect against kernel zero-days if arbitrary images from the internet are allowed; whitelist images/FQDNs or additionally enable gVisor/Kata for sensitive labs.
    - FQDN-based egress allowlisting only works well when DNS goes through the Cilium DNS proxy. A PoC with vCluster is needed because vCluster may run its own CoreDNS (see [Open questions](../open-questions.md)).
    - Ceph and labs share the RAM/disk of the 3 nodes, so the Ceph reserve must be counted within the 25% held back.
    - Local node disks fill up easily because labs use emptyDir (writing logs, pulling images); tight imageGC thresholds and ephemeral-storage limits are needed.

## CiliumNetworkPolicy attached to each lab

The operator attaches this policy set to every lab namespace automatically:

1. **`lab-workload-egress`**: default-deny egress for workloads, FQDN allowlist and `egressDeny`.
2. **`lab-vcluster-control-plane`**: opens `kube-apiserver` only for the vCluster control plane (not for workloads).
3. **`lab-bastion-ingress`**: only the Terminal Gateway may reach the Bastion.

The FQDN list is only an example and must be finalized per lab content. Port `8022` of the PTY agent on the Bastion is an assumption.

```yaml
# 1) Lab workloads: default-deny egress, only DNS, intra-lab traffic, the registry and the FQDN allowlist are opened
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: lab-workload-egress
  namespace: lab-9f2a
spec:
  endpointSelector:
    matchLabels:
      kbox.trykbox.com/role: workload
  ingress:
    - fromEndpoints:
        - {}                         # Only accept traffic from this lab namespace itself
  egress:
    - toEndpoints:
        - {}                         # Intra-lab traffic (vCluster, Bastion, workloads)
    - toEndpoints:                   # Cilium DNS proxy: required for toFQDNs to work
        - matchLabels:
            k8s:io.kubernetes.pod.namespace: kube-system
            k8s:k8s-app: kube-dns
      toPorts:
        - ports:
            - port: "53"
              protocol: ANY
          rules:
            dns:
              - matchPattern: "*"
    - toEndpoints:                   # In-cluster Local Registry Cache
        - matchLabels:
            k8s:io.kubernetes.pod.namespace: registry
      toPorts:
        - ports:
            - port: "5000"
              protocol: TCP
    - toFQDNs:                       # Domain allowlist (example, finalize per lab content)
        - matchName: "registry.k8s.io"
        - matchName: "ghcr.io"
        - matchPattern: "*.githubusercontent.com"
      toPorts:
        - ports:
            - port: "443"
              protocol: TCP
  egressDeny:                        # Deny always wins over allow
    - toEntities:
        - host
        - remote-node
        - kube-apiserver
    - toCIDR:
        - 169.254.169.254/32         # Metadata IP
    - toEndpoints:                   # Platform and database namespaces
        - matchExpressions:
            - key: k8s:io.kubernetes.pod.namespace
              operator: In
              values: ["platform", "database"]
---
# 2) vCluster control plane: allowed to call the host kube-apiserver for syncing, workloads are not
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: lab-vcluster-control-plane
  namespace: lab-9f2a
spec:
  endpointSelector:
    matchLabels:
      kbox.trykbox.com/role: vcluster-control-plane
  egress:
    - toEntities:
        - kube-apiserver
    - toEndpoints:
        - {}
---
# 3) Bastion Pod: only the Terminal Gateway may connect (PTY agent, assumed port 8022)
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: lab-bastion-ingress
  namespace: lab-9f2a
spec:
  endpointSelector:
    matchLabels:
      kbox.trykbox.com/role: bastion
  ingress:
    - fromEndpoints:
        - matchLabels:
            k8s:io.kubernetes.pod.namespace: platform
            app: terminal-gateway
      toPorts:
        - ports:
            - port: "8022"
              protocol: TCP
```

## PriorityClass and ResourceQuota { #priorityclass-and-resourcequota }

**2 CPU / 3Gi are interpreted as limits**, 4Gi is ephemeral-storage, at most 20 Pods, no PVC creation allowed. See [ADR 0007](../adr/0007-resourcequota-priorityclass.md).

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: lab-sandbox              # Lower than platform-critical so labs are evicted before DB/BE
value: 1000
preemptionPolicy: Never
---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: lab-quota
  namespace: lab-9f2a
spec:
  hard:
    limits.cpu: "2"
    limits.memory: 3Gi
    limits.ephemeral-storage: 4Gi
    pods: "20"
    persistentvolumeclaims: "0"  # Block PVCs: labs only use emptyDir, never touch Ceph
```

!!! note "Missing from the original design"
    The PriorityClass `platform-critical` is mentioned (labs rank below it), but the original design has no YAML or concrete value for it. It needs to be added when building Phase 1. Also, because the quota only sets `limits.*`, every pod in a lab namespace must have limits (or a default LimitRange), otherwise the pod is rejected.
