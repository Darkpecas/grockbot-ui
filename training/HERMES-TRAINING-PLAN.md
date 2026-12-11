# Hermes Team Training Plan — Universal Edition

Complete training curriculum for every Hermes team role on srv2121019 (Hostinger VPS). Every role has a defined path from Trainee → Practitioner → Expert → Trainer, with clear skills, verification criteria, and rollback procedures.

---

## Table of Contents

1. [Training Philosophy](#training-philosophy)
2. [Team Roles & Prerequisites](#team-roles)
3. [The Universal Training Loop](#universal-training-loop)
4. [Role-Specific Curricula](#role-curricula)
5. [Cross-Team Certification](#cross-team-certification)
6. [Shared Artifacts](#shared-artifacts)
7. [Rollback & Safety](#rollback-safety)
8. [Timeline & Milestones](#timeline)

---

## Training Philosophy

**Alan alone approves.** Every team member trains under the Trinity review process: Oracle lens (foresight), Borg Queen lens (assimilation), LeQutis recommendation. Nothing deploys without Alan's explicit `/lq_approve`.

**Free-only, multi-provider.** No paid APIs, no vendor lock-in, no proprietary tooling that can't be replaced.

**Read-only first.** Every trainee starts with read-only operations. Write access requires demonstrated competency and explicit approval.

**Reversible by default.** Every change must have a rollback path. If you can't undo it, you don't ship it.

---

## Team Roles & Prerequisites

| Role | Who | Prerequisites | Access Level |
|------|-----|-------------|--------------|
| **Principal** | Alan Gibson | Owner of VPS, iPhone, Telegram/WhatsApp | Full approval authority |
| **Hermes Operator** | Daily operations | Read access to Hermes, SSH to VPS | Read + limited write (restart services) |
| **Developer** | Skills, plugins, artifacts | Terminal access, git, Python, Node | Read + write to skills/ and mcp-servers/ |
| **DevOps** | VPS, Docker, Caddy, Tailscale | Root access, systemd, nginx/caddy knowledge | Root + full server access |
| **Content Creator** | rea-video, n8n, content workflows | Video editing, n8n, basic scripting | Read + write to n8n, media, content dirs |

---

## Universal Training Loop

Every team follows the same 6-stage loop:

```
Stage 1: OBSERVE     → Read docs, watch demos, shadow operations
Stage 2: ASSIST      → Help execute under supervision
Stage 3: EXECUTE     → Perform tasks independently (read-only first)
Stage 4: TEACH       → Train the next trainee
Stage 5: AUDIT       → Review others' work, verify compliance
Stage 6: MENTOR      → Design curriculum, approve promotions
```

**Advancement requires:**
- All stage tasks completed
- Verification by current role-holder
- Trinity review approval (for role changes)
- Alan's explicit `/lq_approve`

---

## Role-Specific Curricula

### Principal (Alan Gibson)

**Goal:** Maintain sovereignty, approve all changes, receive daily briefings.

| Stage | Objective | Tasks | Verification |
|-------|-----------|-------|--------------|
| Trainee | Understand Hermes architecture | Read QUICK-REFERENCE.md, HERMES-INVENTORY.md | Can explain stack in own words |
| Practitioner | Approve/reject Trinity proposals | Review 3 proposals, approve/reject each | Correct verdicts on 3/3 |
| Expert | Set policy, define roadmap | Define one new policy, document it | Policy is clear, reversible, tested |
| Trainer | Mentor successor, document decisions | Write decision log, train backup | Successor can run approvals independently |

---

### Hermes Operator

**Goal:** Keep Hermes running, deliver daily brief, handle alerts.

| Stage | Objective | Tasks | Verification |
|-------|-----------|-------|--------------|
| Trainee | Learn Hermes CLI | `hermes status`, `hermes doctor`, `hermes kanban list` | All commands return expected output |
| Practitioner | Run Daily Brief | Execute `/root/.hermes/scripts/github-backup.sh`, deliver via Telegram | Brief delivered without errors |
| Expert | Handle incidents | Restart hermes-gateway, restart Docker containers, resolve alerts | All services restored within 15 min |
| Trainer | Train next operator | Document runbook, run joint shift | Successor passes solo shift |

---

### Developer

**Goal:** Build and maintain Hermes skills, plugins, tools.

| Stage | Objective | Tasks | Verification |
|-------|-----------|-------|--------------|
| Trainee | Read existing skills | Read 5 SKILL.md files, understand format | Can explain skill contract |
| Practitioner | Create a skill | Write one new SKILL.md, pass lint | Skill loads in `hermes skills list` |
| Expert | Build an artifact | Create UI, MCP server, or script (like grockbot-ui, hermes-mcp) | Artifact passes end-to-end test |
| Trainer | Review others' skills | Review 3 skill PRs, provide feedback | All reviews include: dependency, second-order consequence, counter-hypothesis |

---

### DevOps

**Goal:** Keep VPS, Docker, Caddy, Tailscale running.

| Stage | Objective | Tasks | Verification |
|-------|-----------|-------|--------------|
| Trainee | Monitor infrastructure | `docker ps`, `systemctl status`, `tailscale status`, `df -h /` | All commands return expected output |
| Practitioner | Restart services | Restart hermes-gateway, n8n, openbot without data loss | Services restored within 5 min |
| Expert | Manage Caddy routes | Add/remove proxy routes, test accessibility | New route accessible from iPhone |
| Trainer | Train next DevOps | Document runbook, run joint incident | Successor handles solo incident |

---

### Content Creator

**Goal:** Use rea-video, n8n, Hermes for content workflows.

| Stage | Objective | Tasks | Verification |
|-------|-----------|-------|--------------|
| Trainee | Analyze a video | `rea-video decompose` on test video, read VIDEO.md | Correctly identifies shot types |
| Practitioner | Build n8n workflow | Create one automated workflow | Workflow runs without errors |
| Expert | Full content pipeline | Video → analysis → summary → kanban task → brief | Pipeline runs end-to-end |
| Trainer | Train next creator | Document workflow, run joint project | Successor publishes solo content |

---

## Cross-Team Certification

Every role must complete these shared certifications before advancing:

| Certification | Description | Required By |
|---------------|-------------|-------------|
| **Trinity Literacy** | Explain Oracle, Borg Queen, LeQutis lenses; file a proposal | All roles, Stage 2 |
| **Plain Text Protocol** | All messages plain text, no code blocks, bold ≤1 word | All roles, Stage 1 |
| **Audio Delivery** | Every reply has a Kokoro TTS audio link | All roles, Stage 1 |
| **Reversibility** | Every change has undo path documented | Developer, DevOps, Stage 3 |
| **Free-Only** | No paid APIs, no paid tiers, multi-provider | All roles, Stage 1 |

---

## Shared Artifacts

All training materials live in `/root/grockbot-ui/training/`:

| File | Audience | Purpose |
|------|----------|---------|
| `README.md` | All | Master index, role mapping, Trinity approvals |
| `install/HERMES-INSTALL-GUIDE.md` | DevOps, Principal | Bare VPS to running Hermes |
| `teams/PRINCIPAL-GUIDE.md` | Principal | Approval authority, daily commands |
| `teams/HERMES-OPERATOR-GUIDE.md` | Operator | Daily checklist, common issues |
| `teams/DEVELOPER-GUIDE.md` | Developer | Skill structure, artifact building |
| `teams/DEVOPS-GUIDE.md` | DevOps | VPS, Docker, Caddy, Tailscale |
| `teams/CONTENT-CREATOR-GUIDE.md` | Content Creator | rea-video, n8n, content workflows |
| `QUICK-REFERENCE.md` | All | Commands, URLs, Trinity approvals, diagnostics |
| `HERMES-INVENTORY.md` | All | Complete system inventory |

---

## Rollback & Safety

Every change must document its rollback:

| Change Type | Rollback Method |
|-------------|-----------------|
| Skill file | `rm /root/.hermes/skills/lequtis/<name>/SKILL.md` |
| Kanban task | `hermes kanban archive <task-id>` |
| Cron job | `hermes cron stop <job-name>` |
| Caddy route | Remove from Caddyfile, `systemctl reload caddy` |
| Docker container | `docker stop <name>` |
| Hermes config | Restore from backup (daily-github-backup repo) |

**Rule:** If you can't undo it in 5 minutes, you don't ship it.

---

## Timeline & Milestones

| Week | Milestone | Deliverable |
|------|-----------|-------------|
| Week 1 | All trainees complete Stage 1 (Observe) | Each trainee reads their guide + QUICK-REFERENCE.md |
| Week 2 | All trainees complete Stage 2 (Assist) | Each trainee shadows one real operation |
| Week 3 | All trainees complete Stage 3 (Execute) | Each trainee runs one task independently |
| Week 4 | Certification review | Trinity review of all trainees, Alan approves promotions |
| Week 5 | Cross-training | Each trainee shadows one other role |
| Week 6 | Full autonomy | All trainees certified, Principal signs off |

---

## Getting Started

1. **Principal:** Review the 4 pending Trinity proposals (`/lq_approve` or `/lq_reject`)
2. **Each trainee:** Read your role guide + QUICK-REFERENCE.md
3. **Operator:** Run the Daily Brief script once manually
4. **Developer:** Read 3 SKILL.md files, write one new skill
5. **DevOps:** Run `docker ps`, `tailscale status`, `df -h /`
6. **Content Creator:** Run `rea-video decompose` on a test video

**Every question starts with: read the guide. Every change starts with: Trinity review. Every approval starts with: Alan's words.**
