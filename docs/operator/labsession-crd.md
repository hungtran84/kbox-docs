# CRD LabSession

CRD `LabSession` tách hoàn toàn lớp Web/API khỏi lớp điều phối hạ tầng. Backend chỉ tạo đối tượng này; Go Operator (controller-runtime) lo tạo Namespace, vCluster (emptyDir), Bastion Pod, CiliumNetworkPolicy, ResourceQuota và tự xoá đúng sau **7200 giây** hoặc khi idle **1800 giây**. Xem [ADR 0006](../adr/0006-go-operator-labsession.md).

- API group: `kbox.trykbox.com`, version `v1alpha1`, kind `LabSession`
- Phạm vi: namespaced, các đối tượng nằm trong namespace `lab-control-plane`
- Mỗi lab chạy trong một namespace sandbox riêng (ví dụ `lab-9f2a`)

!!! note "Đổi tên API group"
    Thiết kế gốc (IT Lab) dùng group `lab.platform.io` và label `lab.platform.io/role`. Khi đổi tên sản phẩm sang kbox, group là `kbox.trykbox.com` và label là `kbox.trykbox.com/role`. Group nằm trong domain `trykbox.com` (sẽ là domain công khai về sau); đây là quy ước đặt tên, không cần domain phải public.

## Ví dụ đối tượng

```yaml
apiVersion: kbox.trykbox.com/v1alpha1
kind: LabSession
metadata:
  name: lab-u1042-fix-pod-9f2a
  namespace: lab-control-plane
spec:
  userId: "u1042"
  labId: "k8s-debug-crashloop-01"
  runtime: "vcluster"          # Mặc định. "kubevirt" chỉ bật ở Phase 3 cho bài lab cấp Node/OS
  ttlSeconds: 7200             # Tự động hủy sau 2 giờ
  idleTimeoutSeconds: 1800     # Hủy sớm nếu không tương tác 30 phút
  storage: "emptyDir"          # Không cấp Ceph PVC cho từng lab
  networkProfile: "restricted-egress"   # CiliumNetworkPolicy default-deny + FQDN allowlist
  resources:                   # Áp vào ResourceQuota của namespace lab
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

## Các trường

| Trường | Ý nghĩa |
| --- | --- |
| `spec.userId` | User sở hữu lab (từ API & Auth) |
| `spec.labId` | Tên bài lab, trỏ tới thư mục trong repo nội dung lab (YAML trong Git) |
| `spec.runtime` | `vcluster` (mặc định) hoặc `kubevirt` (chỉ Phase 3) |
| `spec.ttlSeconds` | Thời gian sống tối đa, mặc định 7200 (2 giờ) |
| `spec.idleTimeoutSeconds` | Huỷ sớm nếu không tương tác, mặc định 1800 (30 phút) |
| `spec.storage` | `emptyDir`, không cấp Ceph PVC cho từng lab |
| `spec.networkProfile` | `restricted-egress`: CiliumNetworkPolicy default-deny + FQDN allowlist |
| `spec.resources` | Giá trị áp vào ResourceQuota: `cpuLimit`, `memoryLimit`, `ephemeralStorage`, `maxPods` (xem [ResourceQuota](../architecture/networking-security.md#priorityclass-va-resourcequota)) |
| `status.phase` | `Pending`, `Provisioning`, `Ready`, `Expiring`, `Deleted` |
| `status.sandboxNamespace` | Namespace sandbox của lab |
| `status.claimedFromWarmPool` | `true` nếu lab lấy từ Warm Pool (khởi tạo dưới 3 giây) |
| `status.expiresAt` | Thời điểm hết hạn |
| `status.checksPassed` | Kết quả của lần Verify gần nhất |

## Pha trạng thái

```mermaid
stateDiagram-v2
    [*] --> Pending
    Pending --> Provisioning
    Provisioning --> Ready
    Ready --> Expiring: hết TTL 2h, idle 30m, hoặc user bấm Stop
    Expiring --> Deleted
    Deleted --> [*]
```

## Operator quản lý những gì

Với mỗi LabSession, Operator tạo hoặc nhận từ Warm Pool:

- Namespace sandbox (PSS restricted, label cho Kyverno)
- vCluster (emptyDir, không PVC)
- Bastion Pod với kubeconfig trỏ vào vCluster
- Bộ CiliumNetworkPolicy (workload egress, vCluster control plane, bastion ingress)
- ResourceQuota (và LimitRange) theo `spec.resources`, PriorityClass `lab-sandbox`
- Grader Job khi user bấm Verify

Khi hết hạn, Operator xoá Namespace và vCluster; emptyDir mất theo Pod nên không có PVC để dọn.
