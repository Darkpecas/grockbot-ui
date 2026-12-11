# Hermes VPS Inventory

Complete manifest of everything deployed on srv2121019 (Hostinger VPS).
Generated 2026-12-10. Read-only snapshot.

## Hermes Agent

- Version: v0.23.6 (a6d60eda2aa6)
- Install dir: /root/.hermes/hermes-agent
- Gateway: running (systemd hermes-gateway.service)
- Web dashboard: port 9119 (hermes-dashboard-local.service)
- Platforms: Telegram (connected), WhatsApp (connected)
- Voice: Kokoro TTS (/opt/lequtis-tts/bin/lequtis-tts)
- Local LLM: Qwen2.5 0.5B via llama-server (127.0.0.1:18799)

## Model Providers (OmniRoute)

- NVIDIA NIM, Google AI Studio, OpenRouter, cloudflare, gemini-lite31, groq
- Free-only. No paid inference.

## Kanban Tasks

| ID | Title | Status | Assignee |
|----|-------|--------|----------|
| t_950bcd27 | LeQutis #20: bind outstanding obligations | blocked | migration |
| t_4cd43255 | Frontier Scan Attachment Recovery | blocked | default |

## Cron Jobs

| Name | Schedule | Deliver | Next Run |
|------|----------|---------|----------|
| LeQutis morning briefing | 0 11 * * * | Telegram | 2026-12-11 11:00 |
| LeQutis watchdog | 15 */6 * * | Telegram | every 6h |
| daily-github-backup | 0 9 * * * | Telegram | 2026-12-11 09:00 |

## MCP Servers

| Name | Transport | Tools | Status |
|------|-----------|-------|--------|
| lequtis | http://127.0.0.1:8765/mcp | 7 | enabled |
| lequtis_intake | stdio | 5 | enabled |
| lequtis_workstation | stdio | 6 | enabled |
| antigravity | stdio | 5 | enabled |

## MCP Skills (available to add)

- fastmcp — Build/deploy Python MCP servers
- mcporter — Terminal CLI to call MCP servers
- mcp-oauth-remote-gateway — OAuth gateway for remote MCP servers

## Docker Containers

| Name | Image | Status |
|------|-------|--------|
| n8n-hostinger-n8n-1 | fabce3e9678a | Up 4 days (healthy) |
| openbot-lequtis | ghcr.io/nightly-labs/openbot:0.82.0 | Up 4 days |
| openhuman-lequtis-core-1 | c694baccddb4 | Up 4 days (healthy) |
| openmausbot-omb-1 | openmausbot-local:latest | Up 4 days (healthy) |
| openmausbot-caddy-1 | caddy:2 | Up 4 days |
| omniroute-ios | 2c4c755a54f8 | Up 4 days (healthy) |
| abbot-postgres | postgres:16-alpine | Exited (255) |

## Skills Installed

### LeQutis skills
- borg-queen, lequtis-canonical, oracle, trinity-review
- grockbot-org, grockbot-ui, hermes-use-cases, rea-video

### LeQutis-harvest skills
- account-consolidation, adaptive-research-swarms, agent-capability-assimilation
- beacon-host, capability-routing, evolution-lab, file-manager
- github-access-policy, governance-verification, hermes-handoff
- hf-capability-fabric, independent-verifier, lequtis-build-recovery
- lequtis-launch-template, lequtis-live, lequtis-loop-engineering
- lequtis-research-swarm, lequtis-verification-gate
- plug-m, prime-continuation, rea-investigate, sentinel-doc
- tbq-evolution, universal-work-agent, upstream-intelligence

## URLs (tailnet only)

| Service | URL |
|---------|-----|
| Hermes app | https://srv2121019.tailc6d13b.ts.net/ |
| Hermes gateway | https://srv2121019.tailc6d13b.ts.net:9443 |
| Grockbot UI | https://srv2121019.tailc6d13b.ts.net/grockbot/ |
| n8n | https://srv2121019.tailc6d13b.ts.net:13443 |
| OmniRoute | https://srv2121019.tailc6d13b.ts.net:9443 |
| Audio files | https://srv2121019.tailc6d13b.ts.net/audio/ |

## Disk

- /dev/sda1: 96G total, 86G used, 11G free (89%)
- /root/.hermes/audio_cache/: 6MB
- /root/.hermes/cache/scratch/: 1.2GB (pruned after 24h idle)

## Tailscale

- VPS: srv2121019.tailc6d13b.ts.net (100.91.42.13)
- iPhone: iphone-15-pro (100.76.162.101) — idle
- Android A71: alans-a71 (100.78.255.23) — offline, last seen 32m ago

## Approved Trinity Proposals (awaiting approval)

| Agenda ID | Title | Status |
|-----------|-------|--------|
| 90bd6615-a3d0-5438-a881-35214e0f6f9a | PROPOSAL: Trinity review - assimilate Grockbot patterns into Hermes | awaiting_approval |
| 324337df-5ff4-5507-a8df-22e852c85299 | PROPOSAL: Build Grockbot-style UI for Hermes | awaiting_approval |
| bd3be3ef-7373-5617-8512-191bf550fa31 | PROPOSAL: Trinity review - assimilate Grokbot 1.7.0 features into Hermes | awaiting_approval |
| e1771276-2905-5f37-a259-3270fd4d7850 | PROPOSAL: Trinity review - assimilate 31 Hermes use cases | awaiting_approval |
