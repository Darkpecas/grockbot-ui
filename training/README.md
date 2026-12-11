# Hermes Training — Master Index

Welcome to the Hermes training program. This directory contains everything you need to install, configure, train, and operate the Hermes Agent stack on srv2121019 (Hostinger VPS).

## Training by Role

| Role | Guide | Who |
|------|-------|-----|
| Principal | `teams/PRINCIPAL-GUIDE.md` | Alan — owner and approver |
| Hermes Operator | `teams/HERMES-OPERATOR-GUIDE.md` | Daily operations |
| Developer | `teams/DEVELOPER-GUIDE.md` | Skills, plugins, tools |
| DevOps | `teams/DEVOPS-GUIDE.md` | VPS, Docker, Caddy |
| Content Creator | `teams/CONTENT-CREATOR-GUIDE.md` | rea-video, n8n, content |

## Installation

`install/HERMES-INSTALL-GUIDE.md` — Step-by-step from bare VPS to running Hermes.

## Reference

- `QUICK-REFERENCE.md` — Essential commands and URLs
- `HERMES-INVENTORY.md` — Complete system inventory
- `SKILL.md` — Hermes use cases skill (from Sharbel's 31 ways video)
- `SKILL-ORG.md` — Grockbot organizational patterns
- `daily-brief-skill.md` — Daily brief generator skill

## Skills Available

| Skill | Location | Purpose |
|-------|----------|---------|
| grockbot-org | /root/.hermes/skills/lequtis/grockbot-org | Multi-agent organization patterns |
| grockbot-ui | /root/.hermes/skills/lequtis/grockbot-ui | Light-themed UI dashboard |
| hermes-use-cases | /root/grockbot-ui/hermes-use-cases.md | 6 use cases from Sharbel's video |
| rea-video | /root/.hermes/skills/lequtis/rea-video | Reverse-engineer any video |
| daily-brief-skill | /root/grockbot-ui/daily-brief-skill.md | Morning briefing generator |

## Active Trinity Proposals (Need Alan's Approval)

| Agenda ID | Title | Say |
|-----------|-------|-----|
| 90bd6615 | Grockbot patterns into Hermes | `/lq_approve 90bd6615` |
| 324337df | Grockbot-style UI | `/lq_approve 324337df` |
| bd3be3ef | Grokbot 1.7.0 features | `/lq_approve bd3be3ef` |
| e1771276 | 31 Hermes use cases | `/lq_approve e1771276` |

## Daily Routine

1. **09:00** — Daily Brief arrives via Telegram (automatic)
2. **Review** — Check kanban, Docker, disk space
3. **Approve** — Review any pending Trinity proposals
4. **Operate** — Use Hermes via Telegram/WhatsApp or Grockbot UI

## URLs (tailnet only — iPhone with Tailscale)

| Service | URL |
|---------|-----|
| Hermes app | https://srv2121019.tailc6d13b.ts.net/ |
| Hermes gateway | https://srv2121019.tailc6d13b.ts.net:9443 |
| Grockbot UI | https://srv2121019.tailc6d13b.ts.net/grockbot/ |
| n8n | https://srv2121019.tailc6d13b.ts.net:13443 |
| Audio files | https://srv2121019.tailc6d13b.ts.net/audio/ |

## Get Help

- Read this guide first
- Check QUICK-REFERENCE.md for commands
- Check HERMES-INVENTORY.md for system state
- Ask Hermes via Telegram/WhatsApp

---

**Install. Train. Operate. Approve.**
