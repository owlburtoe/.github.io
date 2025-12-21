# Infrastructure

This page describes the **current physical and logical components** of my homelab.

It is a snapshot of what exists, not a justification for why it exists.  
Design rationale, trade-offs, and failure boundaries are documented separately in `architecture.md`.

![Homelab architecture diagram](architecture.png)

---

## Network

- UniFi Dream Machine SE acting as gateway, firewall, and router
- UniFi switching for internal connectivity
- Cloudflare used for DNS and controlled public entry points
- Nginx Proxy Manager running on a Raspberry Pi 4 for reverse proxy and TLS termination
- Internal services remain on the LAN; nothing is exposed unintentionally

---

## Compute

- **MS-01**  
  Primary node running the k3s control plane and acting as a worker  
  Also hosts a small number of Docker-managed services outside Kubernetes

- **GMK Mini PC**  
  Additional k3s worker node for application workloads  
  Hosts supplemental Docker-managed services

- **Raspberry Pi 4**  
  Runs Nginx Proxy Manager and the primary AdGuard Home instance  
  Not part of the Kubernetes cluster

Most application workloads run inside the k3s cluster.  
Some services intentionally remain outside Kubernetes when orchestration adds no value.

---

## Storage

- **Synology NAS**
  - Primary data store
  - Exposes NFS shares primarily used for backups
  - Hosts media libraries and large datasets

- Media and application data for:
  - Immich originals
  - ARR stack
  - Other stateful workloads

- Backups and snapshots are handled through a combination of NAS features and scheduled jobs

Containers are treated as disposable; data ownership remains explicit and external to the cluster.

---

## Kubernetes

- Lightweight Kubernetes (k3s) used for orchestration
- Traefik ingress controller routes internal traffic from Nginx Proxy Manager to cluster services
- Mix of media services, automation tools, and internal utilities

Kubernetes is used where it improves consistency and control, not as a default for everything.

---

## Identity and access

- Authentik provides centralized authentication and OIDC
- Single sign-on across supported internal services
- Centralized identity reduces credential sprawl and simplifies access management

---

## Applications

Core services currently running include:

- **Immich** — photo management and ML-backed features
- **Plex**, **Overseerr**, **Tautulli** — media consumption and management
- **Kavita**, **Calibre**, **Audiobookshelf** — books and audiobooks
- **Vaultwarden** — password management
- **ARR stack** — media automation (running directly on the NAS)
- **Home Assistant** — home automation (running on the GMK Mini PC)

This list reflects active services and will change over time.
