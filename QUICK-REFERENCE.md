# Hermes Quick Reference

## Essential Commands

| Task | Command |
|------|---------|
| Hermes status | `hermes status` |
| Hermes doctor | `hermes doctor` |
| List kanban tasks | `hermes kanban list` |
| Create kanban task | `hermes kanban create "title" --body "..."` |
| List cron jobs | `hermes cron list` |
| Create cron job | `hermes cron create "name" "schedule" --script script.sh --deliver telegram` |
| List MCP servers | `hermes mcp list` |
| Probe MCP server | `hermes mcp get <name> --probe` |
| Select model/provider | `hermes model` |
| Pause Hermes | `hermes pause` |
| Resume Hermes | `hermes resume` |
| Doctor | `hermes doctor` |

## URLs (tailnet only — iPhone Tailscale)

| Service | URL |
|---------|-----|
| Hermes app | https://srv2121019.tailc6d13b.ts.net/ |
| Hermes gateway | https://srv2121019.tailc6d13b.ts.net:9443 |
| Grockbot UI | https://srv2121019.tailc6d13b.ts.net/grockbot/ |
| n8n | https://srv2121019.tailc6d13b.ts.net:13443 |
| OmniRoute | https://srv2121019.tailc6d13b.ts.net:9443 |
| Audio files | https://srv2121019.tailc6d13b.ts.net/audio/ |

## Daily Brief Bot (kanban task t_add14c7a)

Generates morning briefing from kanban + cron + Hermes status.
Delivered via Telegram at 09:00 Dublin.

## Quick Diagnostics

```bash
# Is Hermes running?
systemctl is-active hermes-gateway

# Is Tailscale up?
tailscale status

# Is Docker healthy?
docker ps

# Disk space
df -h /

# n8n health
curl -fsS http://127.0.0.1:5678/api/v1/workflows
```

## Trinity Approvals (pending)

Say `/lq_approve` or `/lq_reject` for:
- Agenda 90bd6615: Grockbot patterns into Hermes
- Agenda 324337df: Grockbot-style UI
- Agenda bd3be3ef: Grokbot 1.7.0 features (comment-to-edit, action buttons, per-person views, visuals)
- Agenda e1771276: 31 Hermes use cases (family budget, kanban brief, product monitoring, etc.)

## Disk Warning

VPS is at 89% used. If it fills, services will break. Run:
`docker builder prune --filter until=168h --reserved-space 8589934592 --force`
(returns 0B currently — nothing reclaimable without touching images)
