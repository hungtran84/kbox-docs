# ADR 0001: vCluster là runtime mặc định, KubeVirt để Phase 3, không dùng KinD/K3d

- **Trạng thái:** Accepted
- **Ngày:** 2026-12-14
- **Người quyết định:** Hưng Trần

## Bối cảnh

Mỗi lab cần một cluster Kubernetes riêng, tạo trong vài giây, chạy chung cụm K3s 3 node (~192GB RAM) với DB và backend. Cần chọn công nghệ tạo cluster cho từng lab.

## Các yếu tố quyết định

- Tốc độ khởi tạo (mục tiêu dưới 15 giây, dưới 3 giây với Warm Pool)
- RAM overhead mỗi lab (80 đến 120 lab đồng thời)
- Mức cô lập khi dùng chung cụm với DB
- Phạm vi bài lab hỗ trợ

## Các phương án đã xét

- vCluster: 5 đến 15 giây, ~200 đến 350 MB, cô lập ở mức namespace + policy, đủ cho ~90% lab K8s
- KubeVirt (VM + K3s trong VM): 30 đến 90 giây, 2 đến 4 GB, cô lập mức VM, hỗ trợ 100% lab kể cả cấp Node
- KinD/K3d (Docker-in-Docker): 20 đến 40 giây, 500 MB đến 1 GB, nhưng cần privileged container

## Quyết định

Dùng **vCluster làm runtime mặc định** (Phase 1). **KubeVirt để Phase 3** cho bài lab cấp Node/OS (kubelet, nâng cấp etcd, Linux kernel), thêm bằng cách bổ sung `runtime: kubevirt` vào cùng CRD LabSession. **Không dùng KinD/K3d** vì cần privileged container, dễ thoát ra host trên cụm dùng chung DB.

## Hệ quả

**Tích cực**

- Khởi tạo nhanh, RAM thấp, hợp với 80 đến 120 lab đồng thời
- Thêm KubeVirt sau không đổi kiến trúc FE/BE
- Không có privileged container trong cụm

**Tiêu cực và đánh đổi**

- Shared kernel: không chống được 100% lỗi kernel zero-day nếu cho phép image tuỳ ý; cần whitelist image/FQDN, cân nhắc gVisor/Kata
- Không hỗ trợ bài lab cấp Node cho tới Phase 3

## Liên quan

- [Tổng quan kiến trúc](../architecture/overview.md)
- [CRD LabSession](../operator/labsession-crd.md)
- [ADR 0006](0006-go-operator-labsession.md)
