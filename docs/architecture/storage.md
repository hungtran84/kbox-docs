# Lưu trữ

Tách rõ **dữ liệu bền (Platform)** và **dữ liệu tạm (Lab)** để Ceph không bị hàng trăm volume ngắn hạn làm nặng. Xem [ADR 0005](../adr/0005-emptydir-vs-ceph.md).

| Thành phần | Nơi lưu | Lý do |
| --- | --- | --- |
| CNPG PostgreSQL | Ceph RBD StorageClass (PVC) | Dữ liệu user, kết quả lab, cần bền và có backup/HA do CNPG quản lý |
| Registry / Pull-Through Cache | Ceph RBD (PVC) | Image cache dùng chung cho mọi lab, mất cache thì chậm chứ không mất dữ liệu |
| KubeVirt VM disk (Phase 3) | Ceph RBD (PVC) | VM cần disk bền trong suốt phiên lab, RBD hỗ trợ block mode phù hợp KubeVirt |
| vCluster của mỗi lab | emptyDir (không PVC) | Lab chỉ sống tối đa 2 giờ, không cần bền. Tránh tạo/xoá hàng trăm PVC trên Ceph, tránh thêm độ trễ provisioning, thu hồi chỉ cần xoá Namespace |
| Redis | Tuỳ chọn: emptyDir hoặc PVC nhỏ trên Ceph | Chỉ giữ rate-limit, khoá, pub/sub. Nếu mất thì dựng lại được. Cần chốt có bật persistence hay không |

!!! warning "Hệ quả của emptyDir"
    Nếu Pod control plane của vCluster bị reschedule (node lỗi, evict vì thiếu tài nguyên) thì toàn bộ state lab mất và user phải tạo lại. Đây là đánh đổi chấp nhận được cho lab 2 giờ nhưng nên hiển thị rõ trên UI. ResourceQuota đặt `persistentvolumeclaims: "0"` trong namespace lab để không ai vô tình tạo PVC trên Ceph.

## Disk cục bộ của node

emptyDir và log nằm trên **disk cục bộ của node**, không phải Ceph. Với ephemeral-storage 4Gi mỗi lab, 120 lab là 480Gi trên disk node (chưa tính layer image). Cần imageGC ngưỡng chặt và giới hạn ephemeral-storage; dung lượng disk mỗi node chưa biết, xem [Sức chứa](capacity.md) và [Câu hỏi mở](../open-questions.md).
