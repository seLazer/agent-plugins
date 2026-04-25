# Capture Workflows — Full Workflow

Read this before creating or updating skills.

---

## How to review a session

1. **Daily log**: `cat ~/.copilot/daily-log.md` — bullet summary of today's tasks
2. **Ask yourself**: "If I had to do this again from scratch, what would save me time?"
3. **Pattern check**: Did a multi-step process emerge that I'd repeat? That's a workflow.
4. **Not worth capturing**: one-off fixes, repo-specific hacks, anything that won't transfer

---

## What makes a good skill

| Criterion | Good | Bad |
|---|---|---|
| Scope | Captures the workflow | Captures implementation details |
| Reuse | Works across repos/contexts | Only works in one specific repo |
| Triggers | Clear phrases that invoke it | Vague or too broad |
| Size | SKILL.md ≤ 80 lines | Everything crammed into SKILL.md |
| Success | Measurable outcome defined | "It should work somehow" |

---

## SKILL.md template

```markdown
---
name: <kebab-case-name>
description: One line covering trigger phrases. Use when: "phrase 1", "phrase 2".
---

# Skill Title

2-sentence overview of what this skill enables.

> Full detail: [references/workflow.md](references/workflow.md)

## When to use
- Situation 1
- Situation 2

## Quick process
1. Step 1
2. Step 2
3. Step 3

## Success
What "done" looks like — specific and verifiable.
```

**Line budget:** frontmatter (4) + title (2) + overview (3) + pointer (2) + when (4) + process (5) + success (3) = ~23 lines. Plenty of room. Keep it scannable.

---

## Check existing skills before creating

```bash
ls ~/.copilot/skills/
head -5 ~/.copilot/skills/<name>/SKILL.md
```

**Update** if the skill exists and you're adding a variant or fixing accuracy.
**Create new** if the trigger phrases are clearly different or the context is different.

---

## Creating a new skill

```bash
mkdir -p ~/.copilot/skills/<name>/references
# Write SKILL.md (≤ 80 lines)
# Write references/workflow.md (no limit)
bash ~/.copilot/scripts/update-skill-stats.sh
```

The skill is **immediately available** — no restart needed. The agent reads from `skillDirectories` on every request.

---

## After creating/updating

Run to register with the tracking system:
```bash
bash ~/.copilot/scripts/update-skill-stats.sh
bash ~/.copilot/scripts/check-promotions.sh  # see if anything is ready to promote
```

---

## Promotion pipeline

When a skill is stable and useful, promote it through the pipeline:

| Stage | Location | Trigger |
|---|---|---|
| WIP | `~/.copilot/skills/` | Use `capture-workflows` skill |
| Personal | `seLazer/agent-plugins` | `promote this skill` |
| Job PR | `nsbno/agent-plugins` | `open PR to job plugin` |

Auto-promotion thresholds (checked by `check-promotions.sh`):
- WIP → Personal: used 3+ times in 30 days, changed ≤5 times in 90 days
- Personal → Job: used 5+ times in 30 days, changed ≤2 times in 90 days
