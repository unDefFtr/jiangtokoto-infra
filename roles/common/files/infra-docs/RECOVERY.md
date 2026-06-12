# Disaster Recovery Guide

## Overview

This guide covers restoring the full multi-service infrastructure from scratch on a fresh Debian VPS. All services are designed to be stateless and rebuildable — persistent data (meme images, etc.) is stored in separate Git repositories.

## Prerequisites

- Fresh Debian 12 (Bookworm) VPS
- Root SSH access (password or key)
- Domains pointing to the VPS IP (e.g. `api.jiangtokoto.cn`, `cihub.8693.world`)
- Local machine with Ansible installed
- Access to:
  - `https://github.com/unDefFtr/jiangtokoto-server`
  - `https://github.com/unDefFtr/github-sync`
  - `https://github.com/unDefFtr/jiangtokoto-images`
  - `https://github.com/ClassIsland/classisland-hub`
  - `https://github.com/unDefFtr/jiangtokoto-infra` (this repo)

## Step 1: Prepare Local Environment

```bash
git clone https://github.com/unDefFtr/jiangtokoto-infra
cd jiangtokoto-infra
```

## Step 2: Configure Ansible Vault

```bash
ansible-vault create inventory/group_vars/all/vault.yml
```

Content:

```yaml
vault_ansible_host: "<vps-ip-or-hostname>"
vault_ansible_user: "root"
vault_ansible_password: "<ssh-password>"
vault_github_sync_webhook_secret: "<github-webhook-secret>"
```

## Step 3: Review Service Definitions

Check `group_vars/all.yml` to ensure all services are listed:

```yaml
services:
  - name: jiangtokoto
    domain: api.jiangtokoto.cn
    port: 3000
    repo: https://github.com/unDefFtr/jiangtokoto-server
    binary: jiangtokoto-server
    github_sync:
      enabled: true
      webhook_path: images
      webhook_secret: "{{ vault_jiangtokoto_webhook_secret }}"
      image_repo_url: https://github.com/unDefFtr/jiangtokoto-images
      image_path: /var/lib/jiangtokoto/assets/jiangtokoto-images

  - name: classisland-hub
    domain: cihub.8693.world
    port: 3002
    repo: https://github.com/ClassIsland/classisland-hub
    binary: classisland-hub
```

## Step 4: Run Ansible Playbook

```bash
ansible-playbook -i inventory/production.yml playbooks/site.yml --ask-vault-pass
```

This single command performs the full deployment in three phases:

1. **Prepare infrastructure** — APT update, system dependencies (git, curl), Nix installation, Caddy package, github-sync clone & build
2. **Deploy services** — for each service in the list: clone & build via Nix, create system user, create directories, deploy app config, deploy systemd unit, clone image repo (if github_sync enabled)
3. **Configure shared services** — aggregate Caddyfile from all domains, aggregate github-sync webhook configs, start/reload Caddy and github-sync

## Step 5: Verify Services

```bash
# Check service status
systemctl status jiangtokoto
systemctl status classisland-hub
systemctl status github-sync
systemctl status caddy

# Check service logs
journalctl -u jiangtokoto -f
journalctl -u classisland-hub -f
journalctl -u github-sync -f

# Test API endpoints
curl -s https://api.jiangtokoto.cn/memes/health | jq
curl -s https://cihub.8693.world/ | jq

# Test webhook endpoint (should return 401 - expected without valid signature)
curl -s -o /dev/null -w "%{http_code}" https://api.jiangtokoto.cn/webhook/images
```

## Step 6: Configure GitHub Webhooks

For each service that uses github-sync, configure the webhook in its repository:

- **Payload URL**: `https://<domain>/webhook/<webhook_path>` (e.g. `https://api.jiangtokoto.cn/webhook/images`)
- **Content type**: `application/json`
- **Secret**: Same value as in vault
- **Events**: Just the push event

## Adding a New Service

1. Add a service entry in `group_vars/all.yml` under `services`
2. Create app config template at `roles/service/templates/<name>/config.yml.j2`
3. If webhook sync is needed, add a `github_sync` block
4. Run the playbook

## Re-running After Changes

```bash
ansible-playbook -i inventory/production.yml playbooks/site.yml --ask-vault-pass
```

The playbook is idempotent — it will only rebuild and restart services when source code or configuration has changed.

## Troubleshooting

### Nix build fails

```bash
ssh root@<vps>
cd /opt/<service>
. /nix/var/nix/profiles/default/etc/profile.d/nix-daemon.sh
nix build --out-link result
```

### Service won't start

```bash
journalctl -u <service-name> -n 50 --no-pager
```

Common causes:
- Config file syntax error (check `/etc/<service>/config.yml`)
- Port already in use (`ss -tlnp | grep <port>`)
- Missing data directories (check permissions on `/var/lib/<service>/`)

### Caddy TLS fails

```bash
journalctl -u caddy -n 20 --no-pager
```

Common causes:
- DNS not pointing to the VPS (check `dig <domain>`)
- Port 80/443 blocked by firewall (`ufw status`)

### github-sync webhook not triggering

```bash
journalctl -u github-sync -n 20 --no-pager
```

Common causes:
- Webhook config missing from `/etc/github-sync/config.yml`
- `github_sync.enabled: true` not set in service definition
- GitHub webhook not configured on the repository
