# Jiangtokoto Disaster Recovery Guide

## Overview

This guide covers restoring the full Jiangtokoto infrastructure from scratch on a fresh Debian VPS. All services are designed to be stateless and rebuildable — the only persistent data is the meme image assets, which are stored in a separate Git repository.

## Prerequisites

- Fresh Debian 12 (Bookworm) VPS
- Root SSH access (password or key)
- Domain `api.jiangtokoto.cn` pointing to the VPS IP
- Local machine with Ansible installed
- Access to:
  - `https://github.com/unDefFtr/jiangtokoto-server`
  - `https://github.com/unDefFtr/github-sync`
  - `https://github.com/unDefFtr/jiangtokoto-images`
  - `https://github.com/unDefFtr/jiangtokoto-infra` (this repo)

## Step 1: Prepare Local Environment

```bash
git clone https://github.com/unDefFtr/jiangtokoto-infra
cd jiangtokoto-infra
```

## Step 2: Configure Ansible Vault

Create the vault file with server credentials:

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

## Step 3: Run Ansible Playbook

```bash
ansible-playbook -i inventory/production.yml playbooks/site.yml --ask-vault-pass
```

This single command performs the full deployment:

1. Updates APT and installs system dependencies (git, curl)
2. Installs Nix via Determinate Systems installer
3. Clones and builds jiangtokoto-server via Nix Flake
4. Creates `jiangtokoto` system user and directory structure
5. Deploys service configurations
6. Sets up systemd units for both services
7. Clones jiangtokoto-images assets
8. Installs and configures Caddy reverse proxy

## Step 4: Verify Services

```bash
# Check service status
systemctl status jiangtokoto
systemctl status github-sync
systemctl status caddy

# Check service logs
journalctl -u jiangtokoto -f
journalctl -u github-sync -f

# Test the API endpoint
curl -s https://api.jiangtokoto.cn/memes/health | jq

# Test webhook endpoint (should return 401 - expected without valid signature)
curl -s -o /dev/null -w "%{http_code}" https://api.jiangtokoto.cn/webhook/images
```

## Step 5: Configure GitHub Webhook

After deployment, configure the webhook in the jiangtokoto-images repository:

- **Payload URL**: `https://api.jiangtokoto.cn/webhook/images`
- **Content type**: `application/json`
- **Secret**: Same value as `vault_github_sync_webhook_secret`
- **Events**: Just the push event

## Re-running After Changes

To update services after code changes, simply re-run the playbook:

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
journalctl -u jiangtokoto -n 50 --no-pager
```

Common causes:
- Config file syntax error (check `/etc/jiangtokoto/config.yml`)
- Port already in use (`ss -tlnp | grep 3000`)
- Missing data directories (check permissions on `/var/lib/jiangtokoto/`)

### Caddy TLS fails

```bash
journalctl -u caddy -n 20 --no-pager
```

Common causes:
- DNS not pointing to the VPS (check `dig api.jiangtokoto.cn`)
- Port 80/443 blocked by firewall (`ufw status`)
