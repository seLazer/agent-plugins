---
name: capture-workflows
description: "Review a session and extract reusable workflows as skills. Use when: \"capture workflows\", \"save this workflow\", \"what's worth saving\", \"skill from this session\", \"capture this as a skill\", or when prompted after task completion with 💡."
---

# Capture Workflows

After completing significant work, review the session and decide what workflows
are worth preserving as skills in `~/.copilot/skills/`.

> Full process: [references/workflow.md](references/workflow.md)

## What makes a good skill
- Captures the **workflow**, not implementation details
- Reusable across different repos or contexts
- Clear trigger phrases (when would you invoke it?)
- SKILL.md ≤ 80 lines — all detail goes in `references/`
- Has a success definition

## Quick process
1. Scan `~/.copilot/daily-log.md` for today's task summaries
2. Ask: "If I had to do this again, what would save me time?"
3. Check existing skills — update rather than duplicate
4. Create/update `~/.copilot/skills/<name>/SKILL.md` + `references/`
5. Run `~/.copilot/scripts/update-skill-stats.sh` to register it

## Skill structure
```
~/.copilot/skills/<name>/
  SKILL.md         # ≤ 80 lines: frontmatter + overview + pointers
  references/
    workflow.md    # Full detail (no line limit)
```

## Success
You have a SKILL.md ≤ 80 lines with clear triggers, and a references/ file
with all the detail needed to execute the workflow independently.
