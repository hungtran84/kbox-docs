# Ước tính sức chứa (192GB RAM)

!!! warning "Đây là phép tính, chưa phải số đo"
    Các con số dưới đây suy ra từ giả định ghi rõ. Cần đo thực tế bằng vài lab mẫu rồi chỉnh lại.

## Giả định

- 3 node cấu hình bằng nhau (~64GB RAM mỗi node).
- Giữ lại 25% (48GB) cho hệ điều hành, K3s, Cilium + Hubble, Ceph, CNPG, Redis, FE/BE/Gateway, Registry và monitoring.
- Phần còn lại **144GB là vùng Sandbox**, khớp với trần 75% ở [Mạng và bảo mật](networking-security.md).
- Mức dùng trung bình mỗi lab (control plane vCluster, Bastion và Pod lỗi) giả định ~1 đến 1,5GB. Request thấp hơn limit 3Gi vì phần lớn thời gian user đọc đề và gõ lệnh.

## Bảng tính

| Kịch bản | Phép tính | Kết quả | Nhận xét |
| --- | --- | --- | --- |
| Ngân sách RAM mỗi lab ở 80 lab | 144GB / 80 | 1,8GB | Thoải mái |
| Ngân sách RAM mỗi lab ở 100 lab | 144GB / 100 | 1,44GB | Vừa đủ nếu trung bình ~1,4GB |
| Ngân sách RAM mỗi lab ở 120 lab | 144GB / 120 | 1,2GB | Chỉ ổn nếu trung bình thực tế ≤ 1,2GB |
| Số lab tối đa nếu trung bình 1,5GB | 144GB / 1,5GB | ~96 lab | Không đạt 120 |
| Số lab tối đa nếu trung bình 1GB | 144GB / 1GB | ~144 lab | Dư cho 120 lab |
| Tất cả lab chạm limit 3Gi | 144GB / 3Gi | ~48 lab | **Trường hợp xấu nhất**, chỉ tránh được nhờ overcommit và idle-destroy |
| Mất 1 node (còn ~128GB, 75% = 96GB) | 96GB / 1,2GB | ~80 lab | Mức chịu lỗi: 80 lab chịu được mất 1 node, 120 lab cần đủ 3 node |
| Overhead vCluster ở 120 lab | 120 x 0,2 đến 0,35GB | 24 đến 42GB | Đã nằm trong ngân sách mỗi lab, chiếm khoảng 17 đến 29% vùng 144GB |
| Warm Pool 5 vCluster standby | 5 x 0,2 đến 0,35GB | ~1 đến 1,75GB | Không đáng kể |
| Lab KubeVirt (Phase 3) | 144GB / 2 đến 4GB | 36 đến 72 VM | Giới hạn riêng cho loại lab này |

## Các ràng buộc ngoài RAM

### Pod: giới hạn max-pods

Giới hạn `max-pods` mặc định của kubelet là **110 mỗi node**. Quota cho phép 20 Pod mỗi lab, thực tế giả định trung bình ~8 Pod host mỗi lab (vCluster, CoreDNS, Bastion, workload đồng bộ xuống). 120 lab là ~960 Pod, trong khi 3 node x 110 chỉ có 330. Cần nâng `max-pods` của kubelet và kiểm tra dải Pod CIDR mỗi node của Cilium (mặc định /24 chỉ có 254 IP).

### Disk

`ephemeral-storage` 4Gi x 120 lab là **480Gi** trên disk node. emptyDir và log nằm trên disk cục bộ của node, chưa tính layer image. Chưa biết dung lượng disk mỗi node nên cần xác nhận.

### CPU

Chưa có số core để kết luận. Giả định mỗi lab dùng thực tế ~0,5 đến 1 vCPU, tức 60 đến 120 vCPU ở 120 lab. Quota limit 2 CPU x 120 là 240 vCPU nên dựa vào overcommit. Cần biết tổng số core của 3 node.

Ba mục trên đều là câu hỏi mở, xem [Câu hỏi mở](../open-questions.md).
