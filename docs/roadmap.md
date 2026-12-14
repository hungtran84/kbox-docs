# Lộ trình 3 phase

Chia thành 3 giai đoạn gọn để sớm có bản chạy thật trên cụm K3s 3 node với Cilium + Ceph. Danh sách checklist dưới đây là trạng thái kế hoạch tại ngày 2026-12-14 (chưa mục nào hoàn thành).

```mermaid
flowchart LR
    p1["Phase 1: MVP 2-3 tuần<br/>End-to-end, port-forward"] --> p2["Phase 2: Hardening & UX<br/>an toàn hơn, khởi tạo dưới 3s"] --> p3["Phase 3: Mở rộng<br/>KubeVirt, public, đa cụm"]
```

## Phase 1: MVP (2 đến 3 tuần), end-to-end, truy cập bằng port-forward

Trên K3s đã có Cilium + Ceph. Mục tiêu: một người dùng đăng nhập, tạo lab, sửa Pod lỗi trong terminal và lab tự huỷ.

- [ ] Gateway (ClusterIP) + FE + BE
- [ ] CNPG PostgreSQL (Ceph RBD) + Redis
- [ ] Truy cập bằng `kubectl port-forward svc/gateway 8080:80`
- [ ] OAuth Google/GitHub callback localhost (GitHub OAuth App riêng cho dev)
- [ ] Cookie không Secure, `ws://` với heartbeat 20 đến 30 giây
- [ ] Go Operator cho CRD LabSession (`kbox.trykbox.com/v1alpha1`) với vCluster (emptyDir) + Bastion Pod
- [ ] xterm.js terminal qua Terminal Gateway (JWT)
- [ ] TTL 2 giờ, idle 30 phút
- [ ] ResourceQuota + PriorityClass
- [ ] CiliumNetworkPolicy default-deny cơ bản (vì DB nằm chung cụm)
- [ ] 3 đến 5 bài lab debug Pod: CrashLoopBackOff, ImagePullBackOff, OOMKilled, sai Service selector

## Phase 2: Hardening và UX, an toàn hơn và khởi tạo dưới 3 giây

- [ ] Kyverno + Pod Security restricted
- [ ] FQDN allowlist (`toFQDNs` + DNS proxy)
- [ ] Hubble dashboard
- [ ] Local Registry Pull-Through Cache trên Ceph
- [ ] Grader Job chấm điểm theo trạng thái thực tế
- [ ] Warm Pool 3 đến 5 vCluster chờ sẵn
- [ ] Prometheus/Grafana theo dõi số lab active, tài nguyên, max-pods và disk
- [ ] (Đề xuất, chưa chốt) Tailscale Operator expose `svc/gateway` lên tailnet nếu cần mở cho tester ngoài máy dev

## Phase 3: Mở rộng, KubeVirt, public và đa cụm

- [ ] KubeVirt (disk trên Ceph RBD) cho bài lab cấp Node/OS/etcd
- [ ] Lab nhiều bước có hint và tiến độ học tập
- [ ] Khi cần public: Ingress + TLS vào `svc/gateway` (domain trykbox.com), bật Secure cookie, `wss://`, OAuth App production
- [ ] Khi vượt tải 3 node: giữ Platform Plane ở cụm hiện tại, nối Lab Operator sang các cụm K3s Sandbox mới

!!! note "Điều chỉnh so với bản thiết kế đầu"
    Default-deny egress và quota được đưa lên Phase 1 (thay vì để Phase 2) vì DB nằm chung cụm với lab. Phần FQDN allowlist và Kyverno vẫn ở Phase 2.

Các việc chưa chốt (Tailscale, số liệu CPU/disk, max-pods, PoC FQDN) xem [Câu hỏi mở](open-questions.md).
