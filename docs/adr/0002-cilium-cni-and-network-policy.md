# ADR 0002: Cilium làm CNI, CiliumNetworkPolicy default-deny egress với FQDN allowlist, Hubble để quan sát

- **Trạng thái:** Accepted
- **Ngày:** 2026-12-14
- **Người quyết định:** Hưng Trần

## Bối cảnh

Lab và DB/BE cùng một cụm K3s. User có quyền cluster-admin trong lab của họ nhưng không được chạm tới PostgreSQL, Redis, API host, metadata IP hay lab khác. Cụm đã dùng Cilium (không dùng Flannel).

## Các yếu tố quyết định

- Cần egress theo FQDN, entity (`host`, `kube-apiserver`) và `egressDeny`
- Cần quan sát flow, drop và DNS theo namespace lab
- NetworkPolicy chuẩn không đủ khả năng cho các yêu cầu trên

## Các phương án đã xét

- NetworkPolicy chuẩn trên Flannel: thiếu FQDN, entity và deny
- Cilium + CiliumNetworkPolicy + Hubble

## Quyết định

Cilium là CNI của cụm (K3s cài với `--flannel-backend=none --disable-network-policy`). Mỗi namespace lab được gắn **CiliumNetworkPolicy default-deny egress**, chỉ mở nội bộ lab, DNS proxy, Local Registry Cache và allowlist FQDN (`toFQDNs`); `egressDeny` chặn host, remote-node, kube-apiserver, metadata `169.254.169.254` và namespace platform/database. **Hubble** (relay + UI, ClusterIP) dùng để quan sát và debug. Default-deny được đưa lên Phase 1; FQDN allowlist ở Phase 2.

## Hệ quả

**Tích cực**

- Cô lập mạnh, có dấu vết quan sát
- Một công cụ cho cả CNI, policy L3/L4, FQDN và observability

**Tiêu cực và đánh đổi**

- FQDN allowlist chỉ hiệu quả khi DNS đi qua DNS proxy của Cilium; cần PoC với CoreDNS của vCluster
- Phải viết tài liệu và policy theo CRD của Cilium, không phải NetworkPolicy chuẩn

## Liên quan

- [Mạng và bảo mật](../architecture/networking-security.md)
- [Câu hỏi mở](../open-questions.md)
