# Hermes VPS Installation Guide

Complete step-by-step guide to installing and configuring Hermes Agent on your Hostinger VPS (srv2121019).

## Prerequisites

- Hostinger VPS (LXC container)
- Root access
- Tailscale installed (for tailnet access)
- Docker (optional, for containers like n8n, OpenBot)
- Python 3.14+

---

## Step 1: Install Tailscale

```bash
curl -fsSL https://tailscale.com/install.sh | sh
tailscale up
```

Verify:
```bash
tailscale status
```

Your VPS will get a MagicDNS address like `srv2121019.tailc6d13b.ts.net` — this is how your iPhone reaches Hermes.

---

## Step 2: Install Hermes Agent

```bash
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | sh
```

Verify:
```bash
hermes --version
# Should show: Hermes Agent v0.23.6
```

---

## Step 3: Configure Hermes Gateway

Start the gateway:
```bash
hermes gateway install --system
hermes gateway start
```

Verify:
```bash
systemctl status hermes-gateway
hermes status
```

You should see:
- Gateway: running
- Platforms: Telegram, WhatsApp
- Model: nvidia/nemotron-3.5-super-vl-120b-a12b

---

## Step 4: Connect Platforms

### Telegram
```bash
hermes whatsapp --help  # Telegram is configured via the Hermes app
```
Connect via the iPhone app at `https://srv2121019.tailc6d13b.ts.net/`.

### WhatsApp
```bash
hermes whatsapp --passkey-browser /path/to/chrome
```

---

## Step 5: Configure Models

```bash
hermes model
```
Select: NVIDIA NIM (free), OpenRouter (free), OmniRoute (free)

Verify free-only mode:
```bash
hermes model list
```

---

## Step 6: Install Skills

```bash
# List available skills
hermes skills list

# Install a skill
hermes skills install <skill-name>

# List installed skills
hermes skills
```

Skills installed on this VPS:
- lequtis-canonical, oracle, trinity-review, borg-queen
- grockbot-org, grockbot-ui, hermes-use-cases, rea-video
- plus 30+ lequtis-harvest skills

---

## Step 7: Set Up Caddy (Web Server)

Caddy is already installed on the VPS. Configure `/etc/caddy/Caddyfile`:

```
srv2121019.tailc6d13b.ts.net {
    handle_path /audio/* {
        uri strip_prefix /audio
        root * /root/.hermes/audio_cache
        file_server
    }
    handle_path /grockbot/* {
        uri strip_prefix /grockbot
        root * /var/www/grockbot-ui
        file_server
    }
}
```

Reload:
```bash
systemctl reload caddy
```

---

## Step 8: Set Up Daily Backup

```bash
# The backup script is at /root/.hermes/scripts/github-backup.sh
# Cron job: daily-github-backup at 09:00 Dublin
hermes cron list | grep daily-github-backup
```

---

## Step 9: Verify Everything

```bash
hermes doctor
hermes status
hermes mcp list
docker ps
tailscale status
```

All should show healthy/running.

---

## Verification Checklist

- [ ] Hermes v0.23.6 installed
- [ ] Gateway running
- [ ] Telegram connected
- [ ] WhatsApp connected
- [ ] Model: NVIDIA NIM (free)
- [ ] Tailscale active
- [ ] Caddy serving /grockbot/ and /audio/
- [ ] Daily backup cron scheduled
- [ ] Docker containers running (n8n, openbot, etc.)

---

## Troubleshooting

**Hermes not responding?**
```bash
systemctl status hermes-gateway
hermes doctor
hermes pause && hermes resume
```

**Can't reach from iPhone?**
```bash
tailscale status
# Check iPhone is on same tailnet
# Use MagicDNS: srv2121019.tailc6d13b.ts.net
```

**Docker container down?**
```bash
docker ps
docker restart <container-name>
```

---

## Support

- Read `/root/grockbot-ui/QUICK-REFERENCE.md` for daily commands
- Read `/root/grockbot-ui/HERMES-INVENTORY.md` for full inventory
- Read skills in `/root/.hermes/skills/lequtis/` for detailed usage
