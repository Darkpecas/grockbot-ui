# Hermes Training — For the Developer

Build skills, plugins, and tools for Hermes Agent on the VPS.

## Your Role

- Create Hermes skills (SKILL.md files)
- Build custom tools (like the Grockbot UI, MCP server)
- Write automation scripts
- Maintain the codebase

## Skill Structure

Every Hermes skill lives in `/root/.hermes/skills/lequtis/` or `/root/.hermes/skills/lequtis-harvest/`:

```
skill-name/
  SKILL.md          # Skill documentation (required)
```

### SKILL.md Format

```markdown
---
name: skill-name
description: "One-line description"
version: 1.0.0
author: Your Name
license: private
platforms: [linux]
metadata:
  hermes:
    tags: [tag1, tag2]
    related_skills: [skill-a, skill-b]
---

# Skill Name

Description of what the skill does.

## When to use

When to invoke this skill.

## Prerequisites

What's needed on the VPS.

## Skill Contract

```
goal: What the skill does
mode: How it operates
output: What it produces
rollback: How to undo it
```

## Procedure

Step-by-step instructions.

## Safety Rules

What the skill can and cannot do.

## Verification

How to test it works.

## References

Links to source material.
```

## Existing Skills (installed)

```
/root/.hermes/skills/lequtis/:
  borg-queen, grockbot-org, grockbot-ui, hermes-use-cases,
  lequtis-canonical, oracle, rea-video, trinity-view

/root/.hermes/skills/lequtis-harvest/:
  account-consolidation, adaptive-research-swarms,
  agent-capability-assimilation, beacon-host, capability-routing,
  evolution-lab, file-manager, github-access-policy,
  governance-verification, hermes-handoff, hf-capability-fabric,
  independent-verifier, lequtis-build-recovery,
  lequtis-launch-template, lequtis-live, lequtis-loop-engineering,
  lequtis-research-swarm, lequtis-verification-gate,
  plug-m, prime-continuation, rea-investigate, sentinel-doc,
  tbq-evolution, universal-work-agent, upstream-intelligence
```

## Creating a New Skill

1. Create directory: `mkdir -p /root/.hermes/skills/lequtis/skill-name`
2. Write SKILL.md following the format above
3. Test: `hermes skills list` should show it
4. Document in QUICK-REFERENCE.md
5. Trinity review if it changes Hermes behavior

## Building Artifacts

### Grockbot UI (React-free HTML/JS)
Location: `/var/www/grockbot-ui/index.html`
Serves at: `https://srv2121019.tailc6d13b.ts.net/grockbot/`

### MCP Server
Location: `/root/.hermes/mcp-servers/hermes-mcp/server.py`
Exposes: hermes.status, hermes.chat, hermes.kanban_list, etc.
Test: `fastmcp inspect server.py:mcp`

### Backup Script
Location: `/root/.hermes/scripts/github-backup.sh`
Cron: daily-github-backup at 09:00 Dublin

---

**You build it. Hermes runs it. The Principal approves it.**
