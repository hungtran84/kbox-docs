# ADR 0008: Pod Security Standards restricted combined with Kyverno

- **Status:** Accepted
- **Date:** 2026-12-14
- **Decided by:** Hưng Trần

## Context

A container escape from a lab pod could gain root on a K3s node shared with the DB.

## Decision drivers

- Block dangerous configurations at admission
- Defense in depth together with CiliumNetworkPolicy

## Considered options

- PSS restricted only
- PSS restricted + Kyverno policies

## Decision

Enforce **Pod Security Standards at the restricted level** on `lab-*` namespaces and use **Kyverno** to block privileged, hostPath, hostNetwork, hostPID, allowPrivilegeEscalation and mounting the Docker/containerd socket. Enabled in Phase 2.

## Consequences

**Positive**

- Greatly reduces the risk of container escape

**Negative and trade-offs**

- Some labs that need higher privileges will have to be redesigned or moved to the KubeVirt runtime (Phase 3)
- The shared kernel still carries zero-day risk; consider gVisor/Kata for sensitive labs

## Related

- [Networking and security](../architecture/networking-security.md)
- [Roadmap](../roadmap.md)
