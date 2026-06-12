# Jiangtokoto Infrastructure Architecture

## Overview

This system is a multi-service production deployment, managed via Ansible and built reproducibly using Nix. Multiple independent services coexist on a single node, each isolated by system user and directory namespace, fronted by a shared Caddy reverse proxy.

## Nodes

- HK1: Primary production node (Hong Kong)

## System Flow

```
Client Requests
    ↓
Caddy (Reverse Proxy) — domain-based routing
    ↓
-------------------------
| per-service routing   |
-------------------------
    ↓                    ↓
jiangtokoto-server    classisland-hub   (service loop)
:3000                  :3002
    ↓
github-sync (shared)  — webhook-triggered git sync for all services
:3001
    ↓
/var/lib/<service>/
```

## Services

| Service | Port | User | Purpose |
|---------|------|------|---------|
| Caddy | 80, 443 | root | TLS termination, domain-based reverse proxy |
| github-sync | 3001 | root | Shared GitHub webhook handler, syncs image repos |
| jiangtokoto-server | 3000 | jiangtokoto | Meme image API server |
| classisland-hub | 3002 | classisland-hub | ClassIsland Hub server |

## Caddy Routing

```
api.jiangtokoto.cn    → localhost:3000  (jiangtokoto-server)
cihub.8693.world      → localhost:3002  (classisland-hub)
```

## Webhook Routing

github-sync listens on `127.0.0.1:3001`. Each service that needs webhook sync registers a webhook path in the aggregated config. GitHub webhooks target the primary domain:

```
https://api.jiangtokoto.cn/webhook/images → Caddy → localhost:3001/webhook/images
```

## Data Layout (per service)

Each service follows the same layout under its own namespace:

| Path | Purpose |
|------|---------|
| `/opt/<service>/` | Source & Nix build output |
| `/var/lib/<service>/` | Persistent application data |
| `/var/log/<service>/` | Service logs |
| `/etc/<service>/config.yml` | Application configuration |
| `/etc/systemd/system/<service>.service` | systemd unit |

Shared paths:

| Path | Purpose |
|------|---------|
| `/opt/github-sync/` | github-sync source & Nix build |
| `/etc/github-sync/config.yml` | Aggregated github-sync config |
| `/var/log/github-sync/` | github-sync logs |
| `/opt/infra/` | Deployment documentation |

## Ansible Roles

```
roles/
  common/     — Infrastructure (system, Nix, Caddy, github-sync)
  service/    — Per-service deployment (looped over services list)
```

Playbook execution: infrastructure → service loop → aggregated configs (Caddyfile + github-sync).

## Build Pipeline

```
GitHub (source repos)
    ↓  git clone
/opt/<service>/
    ↓  nix build (flake.nix + Crane)
/nix/store/<hash>-<service>-<version>/
    ↓  --out-link result
/opt/<service>/result → /nix/store/.../bin/<binary>
    ↓  systemd ExecStart
Running service
```

## Key Design Principles

- Reproducible builds (Nix)
- Per-service system user isolation
- Stateless infrastructure (rebuildable nodes)
- Declarative multi-service deployment (Ansible)
- Shared reverse proxy and webhook handler (Caddy + github-sync)
