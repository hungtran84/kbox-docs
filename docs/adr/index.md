# Architecture Decision Records

Các quyết định kiến trúc của kbox, viết theo mẫu MADR rút gọn (Bối cảnh, Yếu tố quyết định, Phương án, Quyết định, Hệ quả). Tất cả đều có trạng thái **Accepted**, ngày **2026-12-14**.

| ADR | Quyết định | Trạng thái |
| --- | --- | --- |
| [0001](0001-vcluster-runtime.md) | vCluster là runtime mặc định, KubeVirt Phase 3, không KinD/K3d | Accepted |
| [0002](0002-cilium-cni-and-network-policy.md) | Cilium CNI, CiliumNetworkPolicy default-deny egress + FQDN allowlist, Hubble | Accepted |
| [0003](0003-single-gateway-single-origin.md) | Một gateway, một origin cho /, /api, /ws | Accepted |
| [0004](0004-port-forward-phase1.md) | Phase 1 truy cập qua kubectl port-forward, OAuth localhost | Accepted |
| [0005](0005-emptydir-vs-ceph.md) | Lab dùng emptyDir, Ceph cho CNPG, registry, KubeVirt | Accepted |
| [0006](0006-go-operator-labsession.md) | Go Operator, CRD LabSession, TTL 2h, idle 30m, warm pool | Accepted |
| [0007](0007-resourcequota-priorityclass.md) | PriorityClass + ResourceQuota mỗi lab | Accepted |
| [0008](0008-pss-restricted-kyverno.md) | PSS restricted + Kyverno | Accepted |
| [0009](0009-terminal-bastion-jwt.md) | Terminal qua Bastion Pod, JWT | Accepted |
| [0010](0010-tech-stack.md) | Tech stack | Accepted |
| [0011](0011-product-name-and-domain.md) | Tên kbox, domain trykbox.com | Accepted |

## Thêm ADR mới

1. Tạo file `docs/adr/NNNN-ten-ngan.md` theo mẫu của các ADR hiện có.
2. Thêm vào bảng trên và vào `nav` trong `mkdocs.yml`.
3. Nếu thay thế quyết định cũ, đổi trạng thái ADR cũ thành **Superseded by NNNN**.
