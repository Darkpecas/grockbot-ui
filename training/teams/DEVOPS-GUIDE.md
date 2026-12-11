# Hermes Training — For DevOps

VPS infrastructure, Docker, Caddy, and Tailscale management for srv2121019.

## Your Role

- Keep the VPS running
- Manage Docker containers
- Maintain Caddy web server
- Monitor Tailscale tailnet
- Handle disk space and backups

## VPS Identity

- Host: srv2121019 (Hostinger)
- MagicDNS: srv2121019.tailc6d13b.ts.net
- Private IPv4: 100.91.42.13
- IPv6: fd7a:115c:a1e0::2931:2a0e
- OS: Linux 7.0.0-44-generic (LXC container)

## Tailscale

```bash
# Check status
tailscale status

# Check connections
tailscale status --json

# Re-authenticate (if needed)
tailscale up
```

Your iPhone connects via MagicDNS. No public ports exposed.

## Docker

```bash
# List containers
docker ps

# Restart a container
docker restart <container-name>

# View logs
docker logs <container-name>

# Check images
docker images

# Prune build cache
docker builder prune --filter until=168h --reserved-space 8589934592 --force
```

### Running Containers

| Container | Image | Purpose |
|-----------|-------|---------|
| n8n-hostinger-n8n-1 | fabce3e9678a | Workflow automation |
| openbot-lequtis | openbot:0.82.0 | OpenBot agent |
| openhuman-lequtis-core-1 | c694baccddb4 | OpenHuman |
| openmausbot-omb-1 | openmausbot-local | OpenMausBot |
| openmausbot-caddy-1 | caddy:2 | Caddy web server |
| omniroute-ios | 2c4c755a54f8 | Model routing |
| abbot-postgres | postgres:16-alpine | Database (exited) |

## Caddy Web Server

Config: `/etc/caddy/Caddyfile`

Current routes:
- `srv2121019.tailc6d13b.ts.net` → Hermes gateway (port 9443)
- `/audio/*` → Audio cache files
- `/grockbot/*` → Grockbot UI
- `maus.alanmgibson.tech` → Port 18080
- `alanmgibson.tech` → Port 8000 (auth required)

Reload Caddy:
```bash
systemctl reload caddy
```

## Disk Management

Current: 89% used (11GB free on 96G)

Check:
```bash
df -h /
du -sh /root/.hermes/*
```

Clean:
```bash
docker builder prune --filter until=168h --reserved-space 8589934592 --force
rm -rf /root/.hermes/cache/scratch/*  # Pruned after 24h idle anyway
```

## Hermes Logs

```bash
# Gateway logs
journalctl -u hermes-gateway -n 50

# Hermes monitor log
tail -f /root/.hermes/logs/hermes-monitor.log

# Backup log
tail -f /root/.hermes/logs/gh-backup.log
```

## Emergency Contacts

- Principal (Alan): Telegram/WhatsApp
- Hermes gateway: systemd hermes-gateway.service
- All services: systemd

---

**You keep the lights on. Hermes runs on top.**
