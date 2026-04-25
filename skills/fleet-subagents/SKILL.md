---
name: fleet-subagents
description: "Orchestrate parallel sub-agents with the implementer+reviewer pattern. Use when: \"fleet mode\", \"dispatch subagents\", \"parallel agents\", \"implementer reviewer pattern\", \"orchestrate agents\", or any task needing parallel implementation and review."
---

# Fleet Sub-Agents

Structured multi-agent orchestration: one orchestrator decomposes work,
implementers execute in parallel, reviewers validate against repo criteria.

> Full patterns + templates: [references/patterns.md](references/patterns.md)

## The 3-role pattern

```
Orchestrator (main agent)
├── Implementer  (background, < 25 tools, spawns explore for context)
└── Reviewer     (background, < 25 tools, preloads repo success criteria)
```

## Hard constraints
- **< 25 tool calls per sub-agent** — split tasks if you'd exceed this
- Implementer uses `explore` agent (sync) for heavy read phases
- Reviewer always reads repo success criteria **first** (before any code)
- Use `write_agent` for refinement rounds (agent retains context)
- Max 2 refinement rounds before escalating to orchestrator

## When to use sync vs background
- **sync**: < 30s, need result immediately, single-step
- **background**: builds, tests, multi-file changes, parallel work

## Success
All reviewer criteria pass. Todo status = `done` in SQL. No pending
refinements. CI green.
