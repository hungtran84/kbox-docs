# Mạng và bảo mật

FE, BE, PostgreSQL và Lab Sandbox nằm chung trên 3 node K3s, nên cần bảo vệ nhiều lớp (Defense in Depth) ngay từ đầu. CNI của cụm là **Cilium**, không dùng Flannel.

!!! info "Cilium là CNI, không phải Flannel"
    K3s được cài với `--flannel-backend=none --disable-network-policy`. Mọi tài liệu và policy dùng **CiliumNetworkPolicy** thay cho NetworkPolicy chuẩn, vì cần egress theo FQDN, entity (`host`, `kube-apiserver`) và `egressDeny`. Pod trong namespace lab chịu policy ở cấp node host, kể cả Pod được vCluster đồng bộ xuống. Xem [ADR 0002](../adr/0002-cilium-cni-and-network-policy.md).

## Các lớp bảo vệ

| Lớp bảo vệ | Thiết kế cụ thể trên cụm K3s 3 node | Rủi ro được chặn |
| --- | --- | --- |
| Phân bổ 3 node và PriorityClass | PriorityClass cao cho namespace `platform` (Gateway, FE, BE, CNPG PostgreSQL, Redis), PriorityClass thấp cho lab (`lab-sandbox`). Chạy HA Platform trên cả 3 node và đặt ResourceQuota trần cho tổng vùng Sandbox (tối đa 75% tài nguyên cụm) | Lab user ăn hết RAM/CPU gây OOMKilled DB hoặc treo Control Plane |
| CiliumNetworkPolicy | Mỗi namespace `lab-*` được Operator gắn CiliumNetworkPolicy default-deny egress: chỉ mở nội bộ lab, DNS proxy tới kube-dns, Local Registry Cache và allowlist FQDN bằng `toFQDNs`. Dùng `egressDeny` chặn host, remote-node, kube-apiserver, metadata `169.254.169.254` và namespace platform/database | User trong Pod lab quét mạng nội bộ, kết nối trực tiếp vào PostgreSQL/Redis, gọi API quản trị hoặc tải payload từ domain tùy ý |
| Hubble | Bật Hubble (relay + UI, chỉ ClusterIP) để xem flow, drop và truy vấn DNS theo namespace lab. Dùng khi debug policy và điều tra lạm dụng | Policy sai khó phát hiện, hành vi đáng ngờ không có dấu vết |
| Pod Security và Kyverno | Ép Pod Security Standards mức **restricted** trên namespace `lab-*` và dùng Kyverno chặn privileged, hostPath, hostNetwork, hostPID, allowPrivilegeEscalation và mount Docker/containerd socket | Container escape từ Pod lab chiếm quyền root trên node K3s |
| Web Terminal an toàn | Không cấp quyền exec vào K3s host. Mỗi lab có 1 Bastion Pod siêu nhẹ chứa đúng kubeconfig trỏ vào vCluster API. Terminal Gateway (ClusterIP, sau gateway tại `/ws`) xác thực JWT + ownership của `labSessionId` rồi mới mở PTY vào Bastion Pod đó. Policy chỉ cho Terminal Gateway vào Bastion | User vượt quyền xem Pod hoặc Secret của user khác trên cụm host |
| Quota và chống lạm dụng | ResourceQuota + LimitRange cho từng namespace (2 CPU, 3Gi RAM, 4Gi ephemeral-storage, tối đa 20 Pod), giới hạn mỗi tài khoản 1 lab cùng lúc và tự huỷ khi idle quá 30 phút | Fork-bomb, đào coin, kéo image làm đầy ổ đĩa node |

## Ưu và nhược của mô hình All-in-One trên K3s 3 node

=== "Lợi thế"

    - Tối ưu chi phí hạ tầng ở giai đoạn MVP, tận dụng ngay 3 node lớn sẵn có.
    - Vận hành đồng nhất bằng GitOps (Argo CD hoặc Flux): ứng dụng, DB lẫn Lab Operator chung một quy trình deploy và giám sát.
    - Cilium cho sẵn policy L3/L4 + FQDN và Hubble, không cần thêm công cụ riêng để cô lập và quan sát.
    - Local Registry Pull-Through Cache trong cụm giúp kéo image bài lab chỉ mất 1 đến 2 giây và không bị Docker Hub rate-limit.
    - Dễ tách Sandbox sang cụm K3s hoặc worker riêng sau này vì API chỉ giao tiếp qua CRD LabSession.

=== "Điểm cần lưu ý"

    - Shared kernel trên vCluster không chống được 100% lỗi kernel zero-day nếu cho phép chạy image tùy ý từ internet; nên whitelist image/FQDN hoặc bật thêm gVisor/Kata cho lab nhạy cảm.
    - Egress allowlist theo FQDN chỉ chặn tốt khi DNS đi qua DNS proxy của Cilium. Cần PoC với vCluster vì vCluster có thể chạy CoreDNS riêng (xem [Câu hỏi mở](../open-questions.md)).
    - Ceph và lab dùng chung RAM/disk của 3 node, nên phần dự phòng cho Ceph phải tính vào mức 25% giữ lại.
    - Disk cục bộ của node dễ đầy vì lab dùng emptyDir (ghi log, kéo image); cần imageGC ngưỡng chặt và giới hạn ephemeral-storage.

## CiliumNetworkPolicy gắn cho mỗi lab

Bộ policy được Operator gắn tự động vào mọi namespace lab:

1. **`lab-workload-egress`**: default-deny egress cho workload, allowlist FQDN và `egressDeny`.
2. **`lab-vcluster-control-plane`**: mở riêng `kube-apiserver` cho control plane của vCluster (workload thì không).
3. **`lab-bastion-ingress`**: chỉ Terminal Gateway được vào Bastion.

Danh sách FQDN chỉ là ví dụ, cần chốt theo nội dung từng bài lab. Port `8022` của agent PTY trên Bastion là giả định.

```yaml
# 1) Workload của lab: default-deny egress, chỉ mở DNS, nội bộ lab, registry và FQDN allowlist
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: lab-workload-egress
  namespace: lab-9f2a
spec:
  endpointSelector:
    matchLabels:
      kbox.trykbox.com/role: workload
  ingress:
    - fromEndpoints:
        - {}                         # Chỉ nhận traffic từ chính namespace lab này
  egress:
    - toEndpoints:
        - {}                         # Nội bộ lab (vCluster, Bastion, workload)
    - toEndpoints:                   # DNS proxy của Cilium: bắt buộc để toFQDNs hoạt động
        - matchLabels:
            k8s:io.kubernetes.pod.namespace: kube-system
            k8s:k8s-app: kube-dns
      toPorts:
        - ports:
            - port: "53"
              protocol: ANY
          rules:
            dns:
              - matchPattern: "*"
    - toEndpoints:                   # Local Registry Cache trong cụm
        - matchLabels:
            k8s:io.kubernetes.pod.namespace: registry
      toPorts:
        - ports:
            - port: "5000"
              protocol: TCP
    - toFQDNs:                       # Allowlist theo domain (ví dụ, chốt theo nội dung từng bài lab)
        - matchName: "registry.k8s.io"
        - matchName: "ghcr.io"
        - matchPattern: "*.githubusercontent.com"
      toPorts:
        - ports:
            - port: "443"
              protocol: TCP
  egressDeny:                        # Deny luôn thắng allow
    - toEntities:
        - host
        - remote-node
        - kube-apiserver
    - toCIDR:
        - 169.254.169.254/32         # Metadata IP
    - toEndpoints:                   # Namespace platform và database
        - matchExpressions:
            - key: k8s:io.kubernetes.pod.namespace
              operator: In
              values: ["platform", "database"]
---
# 2) Control plane của vCluster: được gọi kube-apiserver của host để sync, workload thì không
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: lab-vcluster-control-plane
  namespace: lab-9f2a
spec:
  endpointSelector:
    matchLabels:
      kbox.trykbox.com/role: vcluster-control-plane
  egress:
    - toEntities:
        - kube-apiserver
    - toEndpoints:
        - {}
---
# 3) Bastion Pod: chỉ Terminal Gateway được vào (agent PTY, giả định cổng 8022)
apiVersion: cilium.io/v2
kind: CiliumNetworkPolicy
metadata:
  name: lab-bastion-ingress
  namespace: lab-9f2a
spec:
  endpointSelector:
    matchLabels:
      kbox.trykbox.com/role: bastion
  ingress:
    - fromEndpoints:
        - matchLabels:
            k8s:io.kubernetes.pod.namespace: platform
            app: terminal-gateway
      toPorts:
        - ports:
            - port: "8022"
              protocol: TCP
```

## PriorityClass và ResourceQuota

Hiểu **2 CPU / 3Gi là limits**, 4Gi là ephemeral-storage, tối đa 20 Pod, không cho tạo PVC. Xem [ADR 0007](../adr/0007-resourcequota-priorityclass.md).

```yaml
apiVersion: scheduling.k8s.io/v1
kind: PriorityClass
metadata:
  name: lab-sandbox              # Thấp hơn platform-critical để lab bị evict trước DB/BE
value: 1000
preemptionPolicy: Never
---
apiVersion: v1
kind: ResourceQuota
metadata:
  name: lab-quota
  namespace: lab-9f2a
spec:
  hard:
    limits.cpu: "2"
    limits.memory: 3Gi
    limits.ephemeral-storage: 4Gi
    pods: "20"
    persistentvolumeclaims: "0"  # Chặn PVC: lab chỉ dùng emptyDir, không đụng Ceph
```

!!! note "Chưa có trong thiết kế gốc"
    PriorityClass `platform-critical` được nhắc tới (lab thấp hơn nó) nhưng thiết kế gốc chưa có YAML và giá trị cụ thể cho nó. Cần bổ sung khi dựng Phase 1. Cũng vì quota chỉ đặt `limits.*`, mọi Pod trong namespace lab phải có limits (hoặc dùng LimitRange mặc định), nếu không Pod sẽ bị từ chối.
