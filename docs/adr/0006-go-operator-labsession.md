# ADR 0006: Go operator (controller-runtime) with the LabSession CRD, TTL 2 hours, idle 30 minutes, warm pool

- **Status:** Accepted
- **Date:** 2026-12-14
- **Decided by:** Hưng Trần

## Context

Labs must be reclaimed reliably even if the API server restarts, and the web/API layer should be separated from the infrastructure orchestration layer.

## Decision drivers

- Reliability of the TTL and idle-destroy
- client-go ecosystem
- Provisioning under 3 seconds

## Considered options

- `setTimeout` or a background job in the backend
- Go operator (controller-runtime) with a CRD
- An operator written in another language

## Decision

Write an **operator in Go (controller-runtime)** that manages the **`LabSession`** CRD (API group `kbox.trykbox.com/v1alpha1`). The backend only creates the LabSession object; the operator creates the Namespace, vCluster, Bastion, CiliumNetworkPolicy and ResourceQuota, and deletes them after the **2-hour TTL (7200s)** or after **30 minutes idle (1800s)**. There is a **warm pool** of 3 to 5 standby vClusters.

## Consequences

**Positive**

- Durable reclamation driven by the reconcile loop
- Easy to move sandboxes to other clusters later because communication only goes through the CRD
- Add runtimes (KubeVirt) without changing the API

**Negative and trade-offs**

- An extra controller has to be written and operated
- Finalizers and idempotency on deletion need careful design

## Related

- [LabSession CRD](../operator/labsession-crd.md)
- [Lab lifecycle](../operator/lifecycle.md)
