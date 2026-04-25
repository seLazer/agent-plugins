---
name: skill-promotion
description: "Promote a skill through the pipeline: WIP (local ~/.copilot/skills/) → personal plugin (seLazer/agent-plugins) → job plugin PR (nsbno/agent-plugins). Use when the user says \"promote this skill\", \"publish skill to personal\", \"open PR to job plugin\", \"ship this skill\", or \"graduate this skill\"."
---

# Skill Promotion Pipeline

Moves a skill from the local WIP stage to the personal or job plugin, or opens a PR from personal → job.

> **Read before starting:** [references/workflow.md](references/workflow.md) — full step-by-step process and repo conventions.

## Pipeline Stages

| Stage | Location | Precedence | Purpose |
|---|---|---|---|
| **WIP** | `~/.copilot/skills/<name>/` | Highest | Active development, local only |
| **Personal** | `seLazer/agent-plugins` | Medium | Tested, personal reuse |
| **Job** | `nsbno/agent-plugins` | Base | Team-wide, peer-reviewed |

## Quick Paths

- **"promote this skill"** → ask whether WIP→Personal or Personal→Job PR
- **"publish skill to personal"** → WIP→Personal workflow
- **"open PR to job plugin"** → Personal→Job PR workflow

## Critical Constraints

- A skill must live in WIP and be tested in real sessions before promoting to Personal
- A skill should provide clear team value before PRing to `nsbno/agent-plugins`
- The `plugin.json` in `seLazer/agent-plugins` must list the skill in its `skills` field
- **SKILL.md must be ≤ 80 lines** — preflight check before any promotion

## Auto-Promotion Check

Before manually promoting, check if the skill meets thresholds:
```bash
bash ~/.copilot/scripts/check-promotions.sh
```

Thresholds (tracked in `~/.copilot/skill-stats.json`):
- WIP → Personal: used 3+ times/30d · changed ≤5 times/90d
- Personal → Job PR: used 5+ times/30d · changed ≤2 times/90d

Proceed to [references/workflow.md](references/workflow.md) for the full workflow.
