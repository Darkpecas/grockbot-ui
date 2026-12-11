# Hermes Daily Brief Skill

Automatically compiles a morning briefing from kanban tasks, cron jobs, Hermes status, and n8n workflows. Delivered to Telegram each morning at 11:00 Dublin time.

## What it does

- Reads kanban board for open/blocked tasks
- Reads cron schedule for upcoming jobs
- Checks Hermes gateway status (model, provider, platforms)
- Checks n8n workflow health
- Generates a plain-text briefing (iPhone-safe, no code blocks)
- Delivers via Telegram

## Files

- `/root/.hermes/scripts/daily-brief.sh` — the brief generator script
- Kanban task `daily-brief-bot` — the scheduled job that runs it

## Usage

```bash
# Run manually
/root/.hermes/scripts/daily-brief.sh

# Via cron (auto, daily at 09:00 Dublin)
hermes cron list | grep daily-brief
```

## What's in the brief

```
HERMES DAILY BRIEF — 2026-12-10

OPEN TASKS:
- LeQutis #20: bind outstanding obligations (blocked, migration)
- Frontier Scan Attachment Recovery (blocked, default)

CRON JOBS:
- LeQutis morning briefing — 11:00 daily — Telegram
- LeQutis watchdog — every 6 hours — Telegram
- daily-github-backup — 09:00 daily — Telegram

HERMES STATUS:
- Model: nvidia/nemotron-3.5-super-vl-120b-a12b
- Provider: NVIDIA NIM
- Gateway: running
- Platforms: Telegram, WhatsApp
- Jobs: 4 active, 7 total

N8N WORKFLOWS:
- n8n-hostinger-n8n-1 — Up 4 days (healthy)

DISK: 89% used (11GB free) — consider cleanup
```

## Safety

- Read-only. No writes to production DB, no deployment, no credentials.
- Free-only. No paid inference.
- Reversible. Delete the script and kanban task to remove.

## References

- Trinity review: filed to LeQutis queue (Assimilate 31 Hermes use cases)
- Source: https://youtu.be/a12Gpoowjfs (Sharbel A.)
