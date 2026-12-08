---
name: grockbot-org
description: "Adapt Grockbot's organizational patterns into Hermes: leadership-team delegation, per-agent specialist bots, cross-agent communication, routines/triggers — built on Hermes skills, plug-m, kanban, OmniRoute. Zero cost, zero install, zero deployment."
version: 1.0.0
author: LeQutis (adapted from Grockbot patterns, trinity-reviewed and Alan-approved)
license: private
platforms: [linux]
metadata:
  hermes:
    tags: [Grockbot, organization, multi-agent, kanban, plug-m, OmniRoute, delegation]
    related_skills: [plug-m, kanban, trinity-review, independent-verifier]
---

# Grockbot Organization — Adapted to Hermes

Adapted from Grockbot's proven organizational patterns (leadership team, per-agent specialists, cross-agent communication, routines/triggers) into Hermes's existing infrastructure. Zero cost, zero install, zero deployment — uses skills, plug-m, kanban, OmniRoute, and the existing gateway.

## Core Patterns

### 1. Chief of Staff (Delegation Layer)

One agent owns the "chief of staff" role. It does not do the work itself — it:
- Receives requests from Alan (principal)
- Delegates to the right specialist based on the task
- Cross-references agent responses
- Sends one consolidated briefing with only what needs Alan's decision

Hermes implementation: A kanban board where the chief of staff task owns parent tasks, and specialist tasks are children. Delegation happens via kanban task creation and assignment.

### 2. Per-Agent Specialists

Each agent has one specific job — not a generalist. From the Grockbot video, examples:
- **Content Researcher**: researches topics, gathers sources, summarizes
- **Lead Researcher**: finds prospects, qualifies leads
- **Finance Assistant**: tracks costs, budgets, subscription spend
- **Chief of Staff**: delegates, synthesizes, briefs Alan

Hermes implementation: Each specialist is a kanban task with a defined scope, assigned to a profile, with plug-m routing the right model per task type.

### 3. Cross-Agent Communication

Agents can talk to each other. If the content researcher needs data from the finance assistant, it routes through the shared kanban/comment thread — not direct coupling.

Hermes implementation: kanban comments as the message bus between specialist tasks. Each agent reads parent/child task threads for context.

### 4. Routines/Triggers

Scheduled actions (daily morning briefing, weekly review, prune old data). From Grockbot: "Sunday work log archive" runs every Sunday night.

Hermes implementation: n8n schedules or Hermes cron jobs triggering specialist tasks on a schedule.

## How to Use

1. **Create a specialist task** on the grockbot-org kanban board with:
   - Title: what the specialist does
   - Body: full spec, acceptance criteria, input/output
   - Assignee: the profile that runs it
   - Model override: plug-m routes the right provider per task type

2. **Delegate from chief of staff**: Create child tasks under a parent "chief of staff" task. The parent tracks overall progress; children do the work.

3. **Cross-agent communication**: Specialists comment on each other's tasks to request data or hand off work.

4. **Routines**: Set cron jobs on specialist tasks for recurring execution.

## Existing Hermes Infrastructure Used

| Grockbot concept | Hermes equivalent |
|-----------------|-------------------|
| Chief of staff | Kanban parent task + chief-of-staff skill |
| Specialist agents | Kanban child tasks + plug-m model routing |
| Cross-agent chat | Kanban comments + task threads |
| Always-on | Hermes gateway (Telegram/WhatsApp) + systemd |
| Routines | n8n + Hermes cron |
| Model per task | OmniRoute multi-provider routing |
| Team interface | Telegram/WhatsApp + iPhone app |

## Safety Rules

- Read-only by default. No writes to production DB, no deployment, no credentials.
- Alan alone approves all spending, server changes, outward messages.
- No paid inference — free providers only (OmniRoute free-only route).
- Every specialist task must have acceptance criteria and a verifiable output.
