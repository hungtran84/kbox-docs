# ADR 0010: Tech stack: Next.js + xterm.js, OIDC bằng Go hoặc Auth.js, CNPG PostgreSQL + Redis, nội dung lab bằng YAML trong Git

- **Trạng thái:** Accepted
- **Ngày:** 2026-12-14
- **Người quyết định:** Hưng Trần

## Bối cảnh

MVP cần ra nhanh, nhẹ RAM, dễ thêm bài lab mới và vận hành đồng nhất trên K3s.

## Các yếu tố quyết định

- Terminal mượt qua WebSocket cùng origin
- MVP chỉ cần Google + GitHub
- Thêm bài lab không cần build lại Backend

## Các phương án đã xét

- Keycloak ngay từ đầu (nặng RAM)
- OIDC trực tiếp trong Go hoặc Auth.js
- Nội dung lab trong DB hoặc trong repo Git

## Quyết định

**Frontend:** Next.js + xterm.js + Tailwind. **Auth:** OIDC trực tiếp trong Go hoặc Auth.js (Keycloak khi cần SAML/RBAC phức tạp). **Backend và Operator:** Go. **Dữ liệu:** PostgreSQL qua CloudNativePG (Ceph RBD) + Redis (rate-limit, realtime, khoá phân tán). **Gateway:** Nginx hoặc BFF. **Nội dung lab:** YAML trong Git (`setup.yaml`, `instructions.md`, `verify.sh`). **Mạng/quan sát:** Cilium + Hubble.

## Hệ quả

**Tích cực**

- Thêm bài lab chỉ cần push thư mục YAML
- CNPG tự quản HA/backup
- Một ngôn ngữ (Go) cho BE và Operator

**Tiêu cực và đánh đổi**

- Chưa chốt giữa OIDC bằng Go và Auth.js
- Redis chưa chốt persistence

## Liên quan

- [Thành phần và tech stack](../architecture/components.md)
- [Câu hỏi mở](../open-questions.md)
