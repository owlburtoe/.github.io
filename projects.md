# Projects

This page tracks the major systems and services currently running in my homelab.

These projects are not experiments in isolation — they are integrated parts of a single environment and are maintained accordingly.  
Some are stable, some evolve, and some get retired when they stop being useful.

---

## Immich (Kubernetes)

**Purpose:** Primary photo storage and management

- Deployed in the k3s cluster
- Data stored on Synology-backed volumes
- Treated as a Tier-0 service due to data importance
- Backups and restores are tested and documented separately

This service is intentionally boring to operate and prioritized for data integrity over performance tweaks.

---

## Identity & Single Sign-On (Authentik)

**Purpose:** Centralized authentication for internal services

- Authentik provides OIDC-based login
- Integrated with multiple self-hosted applications
- Reduces credential sprawl and simplifies access management

Identity is treated as shared infrastructure rather than an application-specific concern.

---

## Reverse Proxy & DNS

**Purpose:** Controlled and predictable access to internal services

- Cloudflare used for DNS and selective public entry points
- Nginx Proxy Manager handles routing and TLS termination
- Internal services remain private by default

Traffic flow and exposure are explicit and intentional.

---

## Media Services

**Purpose:** Media consumption and automation

- Plex for media playback
- Overseerr and Tautulli for request management and visibility
- ARR stack for automation (running directly on the NAS)

Media workloads are separated from critical services where possible.

---

## Home Automation

**Purpose:** Local control and automation of the home environment

- Home Assistant running outside the Kubernetes cluster
- Integrates local devices and services
- Designed to function independently of internet connectivity

---

## Supporting Services

Additional services that support day-to-day operation:

- Vaultwarden for password management
- AdGuard Home for DNS filtering
- Kavita, Calibre, and Audiobookshelf for books and audiobooks

---

## Project Lifecycle

Not every project is permanent.

Services may be:
- Promoted when they become critical
- Modified as requirements change
- Retired when they no longer provide value

Only active and relevant projects are listed here.
