---
name: grockbot-ui
description: "Grockbot-style UI for Hermes — leadership-team dashboard, per-agent specialist views, cross-agent communication, routines/triggers display. Built on Hermes skills, plug-m, kanban, OmniRoute. Zero cost, zero install, zero deployment."
version: 1.0.0
author: LeQutis (adapted from Grockbot patterns, trinity-reviewed and Alan-approved)
license: private
platforms: [linux]
metadata:
  hermes:
    tags: [Grockbot, UI, dashboard, multi-agent, kanban, plug-m, OmniRoute, delegation]
    related_skills: [grockbot-org, plug-m, kanban, trinity-review]
---

# Grockbot UI — Adapted to Hermes

A minimal Grockbot-style interface for Hermes: leadership-team dashboard, per-agent specialist views, cross-agent communication, and routines/triggers display. Built on existing Hermes infrastructure — zero cost, zero install, zero deployment.

## What This Is

A single-page HTML dashboard served through Caddy (or the Hermes dashboard) that shows:
- **Leadership team**: Chief of staff + specialist agents with their current status
- **Task delegation**: Create, assign, and track specialist tasks
- **Cross-agent communication**: Kanban comment threads as the message bus
- **Routines/triggers**: Scheduled tasks and their last run times

## What This Is Not

This is NOT a replacement for Hermes's existing Telegram/WhatsApp gateways or the dashboard on port 9119. It's a complementary web view — same data, different interface.

## Infrastructure

| Component | Hermes equivalent |
|-----------|-------------------|
| Leadership dashboard | Kanban board + grockbot-ui HTML |
| Specialist agents | Kanban child tasks + plug-m routing |
| Cross-agent chat | Kanban comments + task threads |
| Always-on | Hermes gateway + systemd |
| Routines | n8n + Hermes cron |
| Model per task | OmniRoute free-only routing |

## Deployment

1. Place `index.html` and `style.css` in `/var/www/grockbot-ui/` (or serve through Caddy)
2. Add a Caddyfile entry: `srv2121019.tailc6d13b.ts.net:XXXX { reverse_proxy 127.0.0.1:XXXX }` or file_server
3. Access from iPhone app or any tailnet device

## Safety Rules

- Read-only by default for viewing. Task creation requires explicit action.
- No writes to production DB, no deployment, no credentials.
- Alan alone approves all spending, server changes, outward messages.
- Free providers only via OmniRoute.
