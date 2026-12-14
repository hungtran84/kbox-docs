# Architecture overview

The entire platform (FE, BE, DB) and the lab sandboxes run together on a single 3-node K3s cluster, using Cilium as the CNI and Ceph as storage. The hardest problems for kbox are not CRUD but **provisioning speed, automatic reclamation and security isolation**.

## 1. Core requirements and constraints

| Topic | Requirement | Notes |
| --- | --- | --- |
| Auth | SSO sign-in with Google and GitHub (OAuth2/OIDC), so users can start learning immediately without creating a password | In Phase 1 the callback points to localhost through port-forward. Each user has a concurrency quota (default 1 running lab) and rate limiting to prevent cluster-creation spam |
| Access | Expose only a single entry point | Only the FE or a gateway (Nginx/BFF) is the entry point. The BE and Terminal Gateway are ClusterIP behind it, routing `/`, `/api`, `/ws` on the same origin. Not public in the early stage; access is via `kubectl port-forward` |
| Provision | Provision a dedicated K8s cluster within seconds, TTL 2 hours | When a user clicks Start Lab, the system creates an isolated vCluster, preloads the broken scenario (Pod CrashLoopBackOff, wrong Service selector, RBAC error, etc.) and opens the web terminal. Target under 15 seconds |
| Grading | Automatic grading based on actual state | The user fixes the issue with kubectl and clicks Verify. The system checks the real state in the cluster (Pod Ready, Service returns 200, constraints preserved) instead of only checking which commands were typed |
| Isolation | Complete isolation from the DB and backend on the same K3s cluster | The user has cluster-admin inside the lab but must not be able to see or connect to PostgreSQL, Redis, the K3s host API, the metadata IP or other users' labs. This is the highest risk |
| Cleanup | Reliable resource reclamation after 2 hours (or after 30 minutes idle) | Use a Kubernetes operator (LabSession CRD) to manage the lifecycle instead of `setTimeout` in the backend, so labs are still cleaned up even if the API server restarts |

## 2. Choosing the technology that creates a K8s cluster per lab

This is the most important architecture decision: it directly determines provisioning speed, the number of concurrent users on 3 nodes and the security level. See [ADR 0001](../adr/0001-vcluster-runtime.md) for details.

| Option | Provisioning time | RAM overhead per lab | Isolation level | Supported lab scope | Assessment |
| --- | --- | --- | --- | --- | --- |
| **vCluster** (virtual K8s on K3s) | 5 to 15 seconds (under 3 seconds with the warm pool) | ~200 to 350 MB | Namespace + CiliumNetworkPolicy + PSS restricted + Kyverno | ~90% of K8s labs: Pod, Deployment, Service, Ingress, RBAC, Helm, ArgoCD, CRD | **Default (Phase 1)** |
| **KubeVirt** (KVM VM on K3s) + K3s inside the VM | 30 to 90 seconds | 2 to 4 GB | Kernel/VM-level isolation (strongest) | 100% of labs, including node-level ones: kubelet, systemd, etcd upgrades, CNI, Linux OS | **Phase 3** (VM disks on Ceph RBD) |
| KinD / K3d (Docker-in-Docker) | 20 to 40 seconds | 500 MB to 1 GB | Requires privileged containers (easy to escape to the host) | Most K8s labs, but very dangerous on a cluster shared with the DB | **Not used** |

!!! tip "Hybrid strategy"
    vCluster is the default runtime for every lab that works with Kubernetes objects (such as finding and fixing a broken Pod). KubeVirt is deferred to Phase 3 for labs about fixing kubelet, upgrading clusters or debugging the Linux kernel; it only requires adding a second runtime to the same LabSession CRD, without changing the frontend or backend architecture. KinD/K3d are ruled out entirely because they need privileged containers.

## 3. Overall architecture diagram

The gateway is the single entry point; every other service is ClusterIP. Dashed lines are secondary or verification flows.

```mermaid
flowchart TB
    user["User Browser<br/>http://localhost:8080 + xterm.js<br/>(Phase 1, via port-forward)"]

    subgraph platform["Namespace platform (ClusterIP, high PriorityClass)"]
        gw["Gateway (Nginx / BFF)<br/>svc/gateway :80<br/>single origin: /, /api, /ws"]
        fe["Web Frontend<br/>Next.js, route /"]
        be["API & Auth Service<br/>Go + OIDC (Google/GitHub)<br/>route /api"]
        tgw["Terminal Gateway<br/>JWT check + WebSocket PTY proxy<br/>route /ws"]
        op["Lab Operator (Go)<br/>controller-runtime<br/>CRD LabSession, TTL 2h, idle 30m, Warm Pool"]
    end

    subgraph data["Persistent data (Ceph RBD)"]
        db[("CNPG PostgreSQL + Redis<br/>Users / Sessions / TTL / Queue")]
        reg["Local Registry Cache<br/>Harbor / Pull-Through"]
        ceph[("Ceph RBD StorageClass<br/>CNPG, Registry, KubeVirt Phase 3")]
    end

    subgraph lab["Namespace lab-xxxx (one namespace per lab, low PriorityClass)"]
        bastion["Lab Bastion Pod<br/>kubectl + k9s + vCluster kubeconfig"]
        vc["vCluster Sandbox<br/>K3s API + Broken Pods<br/>emptyDir, no PVC"]
        grader["Grader Job<br/>verify Pod/Service state, Pass/Fail"]
    end

    cilium["Cilium + Hubble<br/>CNI, CiliumNetworkPolicy,<br/>DNS proxy for FQDN, flow observability"]

    user -->|"kubectl port-forward 8080:80<br/>HTTP + ws://"| gw
    gw -->|"/"| fe
    gw -->|"/api (REST + OAuth callback)"| be
    gw -->|"/ws (Upgrade, heartbeat 20-30s)"| tgw
    fe -.->|"Start / Verify Lab (via gateway)"| be
    be -->|"Users & Sessions"| db
    db -->|"PVC (RBD)"| ceph
    reg -.->|"PVC (RBD)"| ceph
    be -->|"Create LabSession CRD"| op
    op -->|"Provision + Inject Bug"| vc
    op -->|"Mount vCluster kubeconfig"| bastion
    op -.->|"Run Verify Job"| grader
    tgw -->|"PTY Exec"| bastion
    bastion -->|"kubectl / debug"| vc
    vc -.->|"Fast Image Pull"| reg
    grader -.->|"Assert Fix"| vc
    cilium -.->|"Default-deny egress + FQDN allowlist"| vc
```

!!! note "About the grouping"
    The `subgraph` boxes (platform, data, lab) are a visual grouping added when converting to Mermaid. The original design only had a list of components and edges, with no notion of groups; the real namespace boundaries are described in [Networking and security](networking-security.md).

The lifecycle of a lab (from SSO sign-in to automatic destruction) has its own sequence diagram in [Lab lifecycle](../operator/lifecycle.md).
