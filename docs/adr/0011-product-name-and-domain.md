# ADR 0011: Product name kbox, domain trykbox.com

- **Status:** Accepted
- **Date:** 2026-12-14
- **Decided by:** Hưng Trần

## Context

The project previously used the internal names IT Lab / eLab. A product name, CRD name, repo name and future domain are needed.

## Decision drivers

- Short, easy to type as a CLI, namespace or CRD group name
- Domain and GitHub org available in a form close to the name
- Avoid obvious brand conflicts

## Considered options

- LabForge, KubeDojo, PodPlay, Sandkube, FixMyPod
- klab (conflicts with KLab Inc.)
- kbox (k8s base sandbox) with the domain trykbox.com

## Decision

The product and CRD are named **kbox** (k8s base sandbox); the API group is **`kbox.trykbox.com`**. The future public domain is **trykbox.com** (not registered at the time of writing this ADR; not used in Phase 1). Docs repo: `hungtran84/kbox-docs`.

## Consequences

**Positive**

- Short name, suits CLI and CRD
- Low-cost .com domain (~9 to 11 USD/year)

**Negative and trade-offs**

- The name "kbox" is common, so search results will mix with other projects and products; kbox.com/.io/.sh/.dev cannot be bought or are already taken
- Trademark not checked yet

## Related

- [Overview](../index.md)
