# ADR 0002: Cilium as CNI, CiliumNetworkPolicy default-deny egress with FQDN allowlist, Hubble for observability

- **Status:** Accepted
- **Date:** 2026-12-14
- **Decided by:** Hưng Trần

## Context

Labs and the DB/BE share one K3s cluster. Users have cluster-admin inside their lab but must not be able to reach PostgreSQL, Redis, the host API, the metadata IP or other labs. The cluster already uses Cilium (not Flannel).

## Decision drivers

- FQDN-based egress, entities (`host`, `kube-apiserver`) and `egressDeny` are required
- Flows, drops and DNS need to be observable per lab namespace
- Standard NetworkPolicy lacks the capabilities for these requirements

## Considered options

- Standard NetworkPolicy on Flannel: no FQDN, entities or deny
- Cilium + CiliumNetworkPolicy + Hubble

## Decision

Cilium is the cluster CNI (K3s installed with `--flannel-backend=none --disable-network-policy`). Each lab namespace gets a **default-deny egress CiliumNetworkPolicy** that only opens intra-lab traffic, the DNS proxy, the Local Registry Cache and an FQDN allowlist (`toFQDNs`); `egressDeny` blocks host, remote-node, kube-apiserver, the metadata IP `169.254.169.254` and the platform/database namespaces. **Hubble** (relay + UI, ClusterIP) is used for observability and debugging. Default-deny is moved up to Phase 1; the FQDN allowlist is in Phase 2.

## Consequences

**Positive**

- Strong isolation with observability traces
- One tool for CNI, L3/L4 and FQDN policy, and observability

**Negative and trade-offs**

- The FQDN allowlist only works well when DNS goes through the Cilium DNS proxy; a PoC with vCluster's CoreDNS is needed
- Documentation and policies must be written against Cilium CRDs, not standard NetworkPolicy

## Related

- [Networking and security](../architecture/networking-security.md)
- [Open questions](../open-questions.md)
