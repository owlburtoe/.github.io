# owlburtoe

I build and operate small systems as if they matter because sometimes they do.

This site is a technical notebook documenting how I design, break, and stabilize a personal homelab with production-style constraints: backups before features, restore paths before upgrades, and documentation written for moments when something is already on fire.

I prefer boring reliability over clever fragility. I assume disks fail, configs drift, and humans make mistakes (especially future me).

---

## What this site is

This is not a tutorial blog or a resume.
It’s a record of decisions, trade-offs, and failures encountered while running real services for real people.

You’ll find:

- Architectural notes explaining **why** systems are shaped the way they are
- Short write-ups on things that broke, how they broke, and what changed afterward
- Links to supporting repositories where the operational details live

If something isn’t documented here, it’s either unimportant or I haven’t been burned by it yet.

---

## Current focus

Most of my work revolves around:

- Tiered service reliability (what must *never* be lost vs what can be rebuilt)
- Backup and restore workflows that can be executed under stress
- Lightweight Kubernetes (k3s) for home infrastructure without enterprise cosplay
- Identity, ingress, and network boundaries that fail predictably

These systems prioritize recovery time and data integrity over novelty.

---

## Architecture

High-level architecture, failure boundaries, and design rationale live here:

→ **[Architecture Overview](./architecture.md)**

---

## Infrastructure

A snapshot of the physical and logical components currently in use:

→ **[Infrastructure](./infrastructure.md)**

---

## Projects and artifacts

Supporting repositories, scripts, and manifests live here:

→ **[Projects](./projects.md)**


---

## Failures and lessons

Mistakes are logged so they only happen once.

→ **[Failure Log](./failures.md)**


---

## About me

By training, I work in critical care environments where downtime has consequences. That bias carries into how I approach systems: assume failure, design for recovery, and document everything.

This lab exists to practice those habits deliberately.
