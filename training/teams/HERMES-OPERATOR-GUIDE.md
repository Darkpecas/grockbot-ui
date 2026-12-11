# Hermes Training — For the Hermes Operator

Daily operations guide for running Hermes Agent on the VPS.

## Your Role

- Monitor Hermes health daily
- Run the Daily Brief script
- Manage kanban tasks
- Monitor Docker containers
- Handle alerts from the watchdog cron

## Daily Checklist (09:00 Dublin)

```
# 1. Check Hermes status
hermes status

# 2. Check Docker containers
docker ps

# 3. Check disk space
df -h /

# 4. Run the Daily Brief script
/root/.hermes/scripts/github-backup.sh

# 5. Check kanban for blocked tasks
hermes kanban list

# 6. Review pending Trinity approvals
hermes kanban list | grep -i awaiting
```

## Daily Brief Script

Location: `/root/.hermes/scripts/github-backup.sh`

Runs automatically at 09:00 Dublin via cron job `daily-github-backup`.

What it does:
1. Copies essential Hermes data (config, skills, memories, profiles)
2. Commits to GitHub (Darkpecas/hermes-backups)
3. Pushes to remote
4. Logs to `/root/.hermes/logs/gh-backup.log`

## Hermes Commands Cheat Sheet

```bash
# Status
hermes status
hermes doctor

# Model
hermes model          # Select provider/model
hermes model list     # List available

# Gateway
hermes gateway run    # Start gateway
hermes gateway install --system  # Install as systemd

# Platforms
hermes whatsapp       # WhatsApp setup
# Telegram configured via iPhone app

# Kanban
hermes kanban list
hermes kanban create "title" --body "..." --assignee default
hermes kanban show <task-id>

# Cron
hermes cron list
hermes cron create "name" "schedule" --script script.sh --deliver telegram

# Skills
hermes skills list
hermes skills install <name>

# MCP
hermes mcp list
hermes mcp get <name> --probe

# TTS (Kokoro)
/opt/lequtis-tts/bin/lequtis-tts --input text.txt --output audio.ogg --format ogg
```

## Common Issues

| Issue | Fix |
|-------|-----|
| Gateway not running | `systemctl restart hermes-gateway` |
| Docker container down | `docker restart <name>` |
| Disk full | `docker builder prune --filter until=168h` |
| Telegram not responding | Check Tailscale: `tailscale status` |
| n8n not responding | `docker restart n8n-hostinger-n8n-1` |

## Watchdog Alerts

The LeQutis watchdog runs every 6 hours. If it alerts:
1. Check Hermes status
2. Check Docker containers
3. Restart any failed services
4. Report to Principal via Telegram

---

**You keep Hermes running. The Principal approves changes. You execute.**
