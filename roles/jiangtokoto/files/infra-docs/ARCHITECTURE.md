# Jiangtokoto Infrastructure Architecture

## Overview

This system is a small-scale production deployment consisting of multiple Rust HTTP services, managed via Ansible and built reproducibly using Nix.

## Nodes

- HK1: Primary production node (Hong Kong)

## System Flow

```
Client Request
    ↓
Caddy (Reverse Proxy)
    ↓
-------------------------
| service routing layer |
-------------------------
    ↓                    ↓
Jiangtokoto Server    github-sync
(Rust / Axum)         (Rust / Axum)
:3000                  :3001
    ↓
/var/lib/jiangtokoto/assets/jiangtokoto-images/
```

## Services

| Service | Port | Purpose |
|---------|------|---------|
| Caddy | 80, 443 | TLS termination, reverse proxy, webhook routing |
| jiangtokoto-server | 3000 | Meme image API server |
| github-sync | 3001 | GitHub webhook handler, auto-syncs jiangtokoto-images repo |

## Caddy Routing

```
api.jiangtokoto.cn
├── /webhook/*      → localhost:3001 (github-sync)
└── /*              → localhost:3000 (jiangtokoto-server)
```

## Data Layout

| Path | Purpose |
|------|---------|
| `/var/lib/jiangtokoto/` | Persistent application data root |
| `/var/lib/jiangtokoto/assets/jiangtokoto-images/` | Meme image assets (git-managed) |
| `/var/lib/jiangtokoto/assets/jiangtokoto-images/images/` | Actual meme files served by the API |
| `/var/log/jiangtokoto/` | Service logs |
| `/etc/jiangtokoto/config.yml` | jiangtokoto-server configuration |
| `/etc/jiangtokoto/github-sync.yml` | github-sync configuration |
| `/opt/jiangtokoto-server/` | jiangtokoto-server source & Nix build |
| `/opt/github-sync/` | github-sync source & Nix build |
| `/opt/infra/` | Deployment documentation & metadata |

## Deployment Model

- Infrastructure is managed via Ansible playbooks (`playbooks/site.yml`)
- Services are built via Nix (flake-based, using Crane for Rust)
- Runtime is systemd on Debian
- Reverse proxy and TLS via Caddy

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
- Stateless infrastructure (rebuildable nodes)
- Declarative deployment (Ansible)
- Minimal manual SSH intervention
