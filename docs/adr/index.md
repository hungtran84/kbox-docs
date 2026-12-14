# Architecture Decision Records

Architecture decisions for kbox, written in a condensed MADR format (Context, Decision drivers, Considered options, Decision, Consequences). All have the status **Accepted**, dated **2026-12-14**.

| ADR | Decision | Status |
| --- | --- | --- |
| [0001](0001-vcluster-runtime.md) | vCluster as the default runtime, KubeVirt in Phase 3, no KinD/K3d | Accepted |
| [0002](0002-cilium-cni-and-network-policy.md) | Cilium CNI, CiliumNetworkPolicy default-deny egress + FQDN allowlist, Hubble | Accepted |
| [0003](0003-single-gateway-single-origin.md) | One gateway, one origin for /, /api, /ws | Accepted |
| [0004](0004-port-forward-phase1.md) | Phase 1 access via kubectl port-forward, localhost OAuth | Accepted |
| [0005](0005-emptydir-vs-ceph.md) | Labs use emptyDir, Ceph for CNPG, registry, KubeVirt | Accepted |
| [0006](0006-go-operator-labsession.md) | Go operator, LabSession CRD, TTL 2h, idle 30m, warm pool | Accepted |
| [0007](0007-resourcequota-priorityclass.md) | PriorityClass + per-lab ResourceQuota | Accepted |
| [0008](0008-pss-restricted-kyverno.md) | PSS restricted + Kyverno | Accepted |
| [0009](0009-terminal-bastion-jwt.md) | Terminal through a Bastion pod, JWT | Accepted |
| [0010](0010-tech-stack.md) | Tech stack | Accepted |
| [0011](0011-product-name-and-domain.md) | Name kbox, domain trykbox.com | Accepted |

## Adding a new ADR

1. Create `docs/adr/NNNN-short-name.md` following the template of the existing ADRs.
2. Add it to the table above and to `nav` in `mkdocs.yml`.
3. If it replaces an older decision, change the older ADR's status to **Superseded by NNNN**.
