# kbox docs

Tài liệu thiết kế, lộ trình và các quyết định kiến trúc (ADR) của **kbox** (k8s base sandbox): nền tảng lab Kubernetes thực hành, mỗi người dùng được cấp một cluster riêng trong khoảng 2 giờ để làm bài, ví dụ tìm và sửa một Pod bị lỗi.

- Tên sản phẩm, CRD: **kbox** (API group `kbox.trykbox.com`, kind `LabSession`)
- Domain công khai về sau: **trykbox.com**
- Ngôn ngữ tài liệu: tiếng Việt (code và YAML bằng tiếng Anh)

## Nội dung

| Mục | Đường dẫn |
| --- | --- |
| Tổng quan | `docs/index.md` |
| Kiến trúc (overview, components, access mode, networking và security, storage, capacity) | `docs/architecture/` |
| Operator (CRD LabSession, vòng đời lab) | `docs/operator/` |
| Lộ trình 3 phase | `docs/roadmap.md` |
| ADR (các quyết định đã chốt) | `docs/adr/` |
| Câu hỏi mở | `docs/open-questions.md` |

## Chạy local

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
mkdocs serve            # http://127.0.0.1:8000
mkdocs build --strict   # build kiểm tra, lỗi link hoặc cảnh báo sẽ làm fail
```

## Deploy

Workflow `.github/workflows/docs.yml` build bằng `mkdocs build --strict` rồi deploy lên GitHub Pages mỗi khi push lên `main`. Cần bật một lần: **Settings > Pages > Build and deployment > Source: GitHub Actions**.

## Quy ước viết

- Tiếng Việt, văn xuôi ngắn gọn, không dùng dấu gạch ngang dài.
- Sơ đồ viết bằng Mermaid (fence ```mermaid`).
- Quyết định kiến trúc mới thì thêm một ADR theo mẫu MADR trong `docs/adr/` và cập nhật `docs/adr/index.md` cùng `mkdocs.yml`.
- Nguồn gốc: nội dung ban đầu được chuyển từ Page "System Design: Nền tảng IT Lab K8s" (tên cũ của dự án là IT Lab / eLab).
