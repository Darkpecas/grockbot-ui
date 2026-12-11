# Hermes Training — For the Principal (Alan)

You're the owner and only approver. This guide covers everything you need to know to run your Hermes stack.

## Your Role

- **Approve** all changes (`/lq_approve` or `/lq_reject`)
- **Send messages** via Telegram/WhatsApp to Hermes
- **Review** Trinity proposals (4 currently pending)
- **Monitor** the Daily Brief at 09:00 Dublin

## Daily Commands (iPhone)

```
# Check Hermes status
hermes status

# List pending approvals
hermes kanban list

# Check cron jobs
hermes cron list

# View Docker containers
docker ps

# Check disk space
df -h /
```

## Trinity Approvals (Pending)

| Agenda ID | Title |
|-----------|-------|
| 90bd6615 | Grockbot patterns into Hermes |
| 324337df | Grockbot-style UI |
| bd3be3ef | Grokbot 1.7.0 features |
| e1771276 | 31 Hermes use cases |

Say `/lq_approve <id>` or `/lq_reject <id>` for each.

## Grockbot UI

Open on iPhone: `https://srv2121019.tailc6d13b.ts.net/grockbot/`

- Select an agent (Chief, Becky, Dan, Chandler, Klouse)
- Send messages
- Use comment mode (💬 button) to add comments to messages
- Use action buttons (Edit, Summarize, Delegate, Chart) on outgoing messages
- Switch users (Alan, Becky, Dan, Chandler) for per-person views

## Daily Brief

Arrives via Telegram at 09:00 Dublin. Contains:
- Open kanban tasks
- Cron jobs schedule
- Hermes status
- n8n workflow health
- Disk usage warning (if >85%)

## Your VPS at a Glance

- **Host**: srv2121019 (Hostinger)
- **Tailscale**: srv2121019.tailc6d13b.ts.net
- **Disk**: 89% used (11GB free) — monitor this
- **Hermes**: v0.23.6, NVIDIA NIM provider
- **Platforms**: Telegram, WhatsApp
- **Containers**: n8n, openbot, openhuman, openmausbot, omniroute
- **GitHub backups**: Daily at 09:00

## Emergency

If Hermes stops:
```bash
systemctl restart hermes-gateway
hermes status
```

If Docker container dies:
```bash
docker restart <container-name>
```

If disk is full:
```bash
docker builder prune --filter until=168h --reserved-space 8589934592 --force
```

---

**You're in charge. Hermes serves you. Approve or reject everything.**
