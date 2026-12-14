# ADR 0006: Go Operator (controller-runtime) với CRD LabSession, TTL 2 giờ, idle 30 phút, warm pool

- **Trạng thái:** Accepted
- **Ngày:** 2026-12-14
- **Người quyết định:** Hưng Trần

## Bối cảnh

Cần thu hồi lab chắc chắn kể cả khi API server restart, và tách lớp Web/API khỏi lớp điều phối hạ tầng.

## Các yếu tố quyết định

- Độ bền của TTL và idle-destroy
- Hệ sinh thái client-go
- Khởi tạo dưới 3 giây

## Các phương án đã xét

- `setTimeout` hoặc job nền trong Backend
- Operator Go (controller-runtime) với CRD
- Operator viết bằng ngôn ngữ khác

## Quyết định

Viết **Operator bằng Go (controller-runtime)** quản lý CRD **`LabSession`** (API group `kbox.trykbox.com/v1alpha1`). Backend chỉ tạo đối tượng LabSession; Operator tạo Namespace, vCluster, Bastion, CiliumNetworkPolicy, ResourceQuota và tự xoá sau **TTL 2 giờ (7200s)** hoặc **idle 30 phút (1800s)**. Có **Warm Pool** 3 đến 5 vCluster standby.

## Hệ quả

**Tích cực**

- Thu hồi bền, chạy theo reconcile loop
- Dễ tách Sandbox sang cụm khác về sau vì chỉ giao tiếp qua CRD
- Thêm runtime (KubeVirt) mà không đổi API

**Tiêu cực và đánh đổi**

- Phải viết và vận hành thêm một controller
- Cần thiết kế cẩn thận finalizer và idempotency khi xoá

## Liên quan

- [CRD LabSession](../operator/labsession-crd.md)
- [Vòng đời lab](../operator/lifecycle.md)
