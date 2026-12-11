# Hermes Training — For the Content Creator

Use Hermes, n8n, rea-video, and the Grockbot UI for content creation workflows.

## Your Role

- Create and manage content workflows
- Analyze videos with rea-video
- Build n8n automations
- Use Hermes for research and summarization

## rea-video — Reverse Engineer Any Video

Installed at `/root/.venvs/rea-video/`

### Basic Usage

```bash
source /root/.venvs/rea-video/bin/activate
rea-video decompose <video-file> -o <output-dir> --lang en
rea-video summary <output-dir>/breakdown.json
```

### What It Does

- Breaks video into shots
- Determines if each shot is filmed, AI-generated, code-rendered, or screen-recorded
- Extracts captions, styled text, stickers
- Extracts audio stems (voice/music/effects)
- Detects cut timings, BPM, beat-matched cuts
- Produces VIDEO.md package — layer-by-layer analysis

### VIDEO.md Structure

```
VIDEO.md          # Card: what the video is, how made, confidence
video/timeline.md # One shot per line with made~ (method), remake route
video/content.md  # Content and structure
video/cast.md     # Characters, scenes, props
video/sound.md    # Voice, music, sound effects
video/rhythm.md   # Cuts per minute, shot lengths, key frames
video/remake.md   # Remake plan: generation units, shooting schedule
video/shots/<id>.md # Per-shot detail with frames
```

### Example Output

```
Verdict: code / template render 100%; audio: 1 sound effects
Confidence: 0.845
Shot 1: 0.00-10.00 | code_render 84% | material: rendered by creator
Sound: 1 SFX (ding at 4.3s)
```

## n8n — Workflow Automation

Running at: `https://srv2121019.tailc6d13b.ts.net:13443`

Container: `n8n-hostinger-n8n-1` (healthy)

### What You Can Do

- Automate content publishing
- Connect YouTube, Reddit, X (via API)
- Create approval workflows
- Trigger Hermes tasks on events

### Access

Tailnet only — reachable from your iPhone via Tailscale.
Owner account exists but needs email activation (first login).

## Hermes Use Cases for Content

From the "31 Hermes Use Cases" video:

| Use Case | How |
|----------|-----|
| Product research | Hermes researches competitors |
| Content analysis | rea-video breaks down videos |
| Message summarization | 82 messages → 3 lines |
| Budget tracking | Track content spend via chat |

## Quick Commands

```bash
# Analyze a video
source /root/.venvs/rea-video/bin/activate
rea-video decompose video.mp4 -o out/ --lang en
rea-video summary out/breakdown.json

# Read VIDEO.md
cat out/VIDEO.md

# Access n8n
# https://srv2121019.tailc6d13b.ts.net:13443 (tailnet only)
```

---

**Create content. Hermes analyzes it. n8n automates it.**
