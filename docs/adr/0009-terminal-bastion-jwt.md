# ADR 0009: Web terminal through a Bastion pod, authenticated with JWT

- **Status:** Accepted
- **Date:** 2026-12-14
- **Decided by:** Hưng Trần

## Context

Users need a terminal to use kubectl in the lab, but must not have exec access to K3s nodes or be able to see other users' Pods/Secrets on the host cluster.

## Decision drivers

- No exec access to the host
- Verify lab ownership
- Must work over port-forward and a single origin

## Considered options

- Exec directly into pods through the host API server
- A Bastion pod per lab + a Terminal Gateway that validates JWT

## Decision

Each lab has one ultra-light **Bastion pod** (kubectl, k9s) that holds only a kubeconfig pointing to the vCluster. The **Terminal Gateway** (ClusterIP, behind the gateway at `/ws`) validates a **short-lived JWT** and ownership of `labSessionId` before opening a PTY into that Bastion. A CiliumNetworkPolicy only allows the Terminal Gateway to reach the Bastion (PTY agent port assumed to be 8022). WebSocket `ws://` in Phase 1 with a 20 to 30 second heartbeat.

## Consequences

**Positive**

- Users only see their own vCluster
- The Terminal Gateway does not have to be exposed externally

**Negative and trade-offs**

- An additional component (Terminal Gateway) to operate and secure
- A heartbeat is needed to keep the WebSocket alive through port-forward and the gateway

## Related

- [Lab lifecycle](../operator/lifecycle.md)
- [Networking and security](../architecture/networking-security.md)
