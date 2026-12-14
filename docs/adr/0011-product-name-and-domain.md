# ADR 0011: Tên sản phẩm kbox, domain trykbox.com

- **Trạng thái:** Accepted
- **Ngày:** 2026-12-14
- **Người quyết định:** Hưng Trần

## Bối cảnh

Dự án trước đó dùng tên nội bộ IT Lab / eLab. Cần tên sản phẩm, tên CRD, tên repo và domain về sau.

## Các yếu tố quyết định

- Ngắn, dễ gõ làm tên CLI, namespace, CRD group
- Domain và org GitHub còn trống ở dạng gần tên
- Tránh trùng thương hiệu rõ ràng

## Các phương án đã xét

- LabForge, KubeDojo, PodPlay, Sandkube, FixMyPod
- klab (trùng KLab Inc.)
- kbox (k8s base sandbox) với domain trykbox.com

## Quyết định

Sản phẩm và CRD tên **kbox** (k8s base sandbox); API group **`kbox.trykbox.com`**. Domain công khai về sau là **trykbox.com** (chưa đăng ký tại thời điểm viết ADR này; chưa dùng ở Phase 1). Repo docs: `hungtran84/kbox-docs`.

## Hệ quả

**Tích cực**

- Tên ngắn, hợp CLI và CRD
- Domain .com giá thấp (~9 đến 11 USD/năm)

**Tiêu cực và đánh đổi**

- Tên "kbox" phổ biến, tìm kiếm sẽ lẫn với các project và sản phẩm khác; kbox.com/.io/.sh/.dev không mua được hoặc đã có chủ
- Chưa kiểm tra nhãn hiệu

## Liên quan

- [Tổng quan](../index.md)
