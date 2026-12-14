# ADR 0005: Lab dùng emptyDir, Ceph chỉ cho CNPG, registry và KubeVirt

- **Trạng thái:** Accepted
- **Ngày:** 2026-12-14
- **Người quyết định:** Hưng Trần

## Bối cảnh

Có thể có 80 đến 120 lab chạy đồng thời, mỗi lab sống tối đa 2 giờ. Ceph là storage của cụm.

## Các yếu tố quyết định

- Tránh tạo/xoá hàng trăm PVC ngắn hạn trên Ceph
- Giảm độ trễ provisioning
- Dữ liệu platform vẫn cần bền

## Các phương án đã xét

- Mỗi lab một PVC Ceph
- emptyDir cho lab, Ceph cho dữ liệu bền của platform

## Quyết định

vCluster của mỗi lab dùng **emptyDir**, không cấp Ceph PVC; ResourceQuota đặt `persistentvolumeclaims: "0"`. **Ceph RBD** dùng cho CNPG PostgreSQL, registry/pull-through cache và KubeVirt VM disk (Phase 3). Redis: emptyDir hoặc PVC nhỏ, chưa chốt.

## Hệ quả

**Tích cực**

- Thu hồi lab chỉ cần xoá Namespace
- Ceph không bị quá tải bởi volume ngắn hạn

**Tiêu cực và đánh đổi**

- Pod control plane vCluster bị reschedule thì mất toàn bộ state lab, cần hiển thị rõ trên UI
- emptyDir và log nằm trên disk cục bộ của node, có thể đầy; cần imageGC chặt và giới hạn ephemeral-storage

## Liên quan

- [Lưu trữ](../architecture/storage.md)
- [Sức chứa](../architecture/capacity.md)
