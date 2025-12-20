# Architecture Overview

This page documents the *shape* of the homelab, not its implementation details.

The goal is to explain **why the system is structured the way it is**, where failure boundaries exist, and which trade-offs were made deliberately. This is not a deployment guide.

If you are looking for exact manifests, scripts, or restore procedures, those live in their respective repositories and runbooks.

---

## Design principles

A few principles drive every architectural decision here:

- **Assume failure**  
  Disks fail, nodes disappear, configs drift, and humans make mistakes.

- **Design for recovery, not uptime at all costs**  
  Fast, predictable restores matter more than chasing five nines at home.

- **Tier services by consequence**  
  Some data must never be lost. Other services can be rebuilt.

- **Prefer boring, explainable systems**  
  If I can’t explain how traffic flows or how data is restored, the system is incomplete.

---

## Service tiers

Not all services are equal. They are intentionally categorized by blast radius.

### Tier 0 — Irreplaceable

These services protect data that cannot be recreated:

- Family photos (Immich)
- Password management (Vaultwarden)

Properties:
- Multiple backups
- Documented restore paths
- Changes are slow, deliberate, and reversible

Tier 0 failures are treated as incidents, not inconveniences.

---

### Tier 1 — Important but rebuildable

These services matter, but their data can be reconstructed:

- Media management
- Request tracking
- Quality-of-life internal tools

Properties:
- Backups preferred, but not existential
- Faster iteration allowed
- Rebuild time measured in hours, not minutes

---

### Tier 2 — Ephemeral

Everything else:

- Experiments
- Monitoring toys
- Proofs of concept

Properties:
- No guarantees
- Expected to break
- Deleted without ceremony

---

## Compute model

The cluster favors **a small number of well-understood nodes** over horizontal sprawl.

- Lightweight Kubernetes (k3s) is used to enforce consistency and declarative state
- Bare metal remains the source of truth for storage and critical workloads
- Not everything belongs in Kubernetes, and that is intentional

Kubernetes is treated as a *tool for control*, not an ideology.

---

## Storage and data flow

Storage decisions are biased toward **clarity and recoverability**:

- Primary data lives outside the cluster
- Containers are treated as disposable
- Persistent volumes exist, but data ownership is explicit

Backups are:
- Automated
- Versioned
- Tested through restore drills

If a backup has never been restored, it does not exist.

---

## Networking and ingress

Network design prioritizes **predictable traffic flow** and **clear trust boundaries**:

- External access is intentionally constrained
- Internal services assume a hostile network by default
- Identity and access are enforced at the edge, not inside apps

When something is exposed, it is exposed *deliberately* and documented as such.

---

## Identity and authentication

Authentication is centralized to reduce configuration drift and credential sprawl.

Design goals:
- One identity source
- Fewer secrets scattered across services
- Clear revoke paths when something goes wrong

If access cannot be revoked quickly, it is considered a design failure.

---

## Failure boundaries

Failures are expected and compartmentalized:

- A broken app should not corrupt unrelated data
- A failed node should not destroy state
- A bad deploy should be reversible without panic

When failures violate these boundaries, they are logged and corrected at the architectural level, not patched over.

---

## What is intentionally missing

Some things are *not* optimized for:

- Maximum performance
- Minimal resource usage
- Cutting-edge tooling for its own sake

This lab is optimized for **understanding, recovery, and sleep**.

---

## Related documentation

- Operational runbooks and restore procedures:  
  → `homelab-docs` repository

- Supporting scripts and manifests:  
  → Project repositories linked from the main page

This page exists to keep the *why* from being lost while chasing the *how*.
