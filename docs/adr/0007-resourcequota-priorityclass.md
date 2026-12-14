# ADR 0007: PriorityClass và ResourceQuota cho mỗi lab (2 CPU / 3Gi / 4Gi / 20 pods)

- **Trạng thái:** Accepted
- **Ngày:** 2026-12-14
- **Người quyết định:** Hưng Trần

## Bối cảnh

Lab user có thể ăn hết RAM/CPU, làm OOMKilled DB hoặc treo control plane; fork-bomb, đào coin, kéo image làm đầy disk node.

## Các yếu tố quyết định

- Bảo vệ Platform (DB, BE) trước lab
- Giới hạn mỗi lab và tổng vùng Sandbox
- Ngăn lab tạo PVC trên Ceph

## Các phương án đã xét

- Không đặt quota, tin vào idle-destroy
- ResourceQuota + LimitRange + PriorityClass

## Quyết định

Mỗi namespace lab có **ResourceQuota**: `limits.cpu: 2`, `limits.memory: 3Gi`, `limits.ephemeral-storage: 4Gi`, `pods: 20`, `persistentvolumeclaims: 0` (hiểu 2 CPU / 3Gi là **limits**), kèm LimitRange. PriorityClass **`lab-sandbox`** (value 1000, `preemptionPolicy: Never`) thấp hơn PriorityClass của Platform (`platform-critical`) để lab bị evict trước DB/BE. Namespace `platform` dùng PriorityClass cao và chạy HA trên cả 3 node. Tổng vùng Sandbox có ResourceQuota trần tối đa 75% tài nguyên cụm. Mỗi tài khoản 1 lab cùng lúc.

## Hệ quả

**Tích cực**

- Lab bị evict trước Platform khi thiếu tài nguyên
- Chặn PVC ngoài ý muốn trên Ceph

**Tiêu cực và đánh đổi**

- Quota chỉ đặt limits nên Pod phải khai báo limits (hoặc có LimitRange mặc định)
- Câu hỏi limits hay requests cần anh Hưng xác nhận, xem câu hỏi mở
- Giá trị PriorityClass `platform-critical` chưa định nghĩa

## Liên quan

- [Mạng và bảo mật](../architecture/networking-security.md#priorityclass-va-resourcequota)
- [Sức chứa](../architecture/capacity.md)
- [Câu hỏi mở](../open-questions.md)
