# Fleet Sub-Agents — Patterns & Templates

---

## Tool Budget: < 25 Tool Calls Per Agent

Typical allocation:
| Phase | Tools | Examples |
|---|---|---|
| Explore/read | ~8 | glob, grep, view |
| Implement | ~10 | edit, create, bash |
| Validate | ~4 | bash (test, lint, typecheck) |
| Report | 1 | sql (todo update) |
| **Total** | **≤ 23** | |

If the task needs more: delegate the read phase to an `explore` sub-agent (sync), then implement with results in context.

---

## Implementer Agent Prompt Template

```
## Task: <title>

## Context
<Repo, problem, key files. Include file paths you already know.>

## What to do
<Specific steps. Be precise — the agent has no prior context.>

## Tool Budget
~22 tool calls. Spend:
- ~6 reading (glob, grep, view) — or use one sync explore agent instead
- ~12 implementing (edit, create, bash)
- ~3 validating (bash: test/lint/typecheck)
- 1 marking done (sql)

## Success criteria
<List of verifiable outcomes — what does "done" look like?>

## When done
Run: UPDATE todos SET status = 'done' WHERE id = '<todo-id>';
Return: files changed, what was done, any blockers.
```

---

## Reviewer Agent Prompt Template

```
## Review: <title>

## Repo success criteria — read these first
<Paste checklist or: "First action: read <path/to/criteria>">

For digitalekanaler-main-frontend:
- [ ] tsc --noEmit passes
- [ ] prettier --check clean
- [ ] eslint ≤ 277 warnings
- [ ] react-router typegen run

For ~/.copilot skills:
- [ ] SKILL.md ≤ 80 lines
- [ ] Shell scripts chmod +x
- [ ] References/ file exists with full detail

## Files to review
<List every changed file with full paths>

## What the implementer did
<Summary from implementer agent response>

## Your job
1. Read ALL changed files
2. Run validation commands
3. Report: ✅ pass / ❌ fail with file+line for each criterion

## Tool budget
~20 tools: ~12 reading, ~5 running checks, 2 reporting, 1 todo.

## When done
UPDATE todos SET status = 'done' WHERE id = '<review-todo-id>';
Return: pass/fail per criterion, exact issues found.
```

---

## Agent-to-Agent Communication

```
# Launch
agent_id = task(name="impl", prompt="...", mode="background")

# Wait for notification — do NOT poll
# When notified:
result = read_agent(agent_id, wait=true)

# Refine (agent retains full context)
write_agent(agent_id, "The null check on line 42 is wrong — fix it.")
# Wait for notification again
result = read_agent(agent_id, since_turn=1, wait=true)
```

**Max 2 refinement rounds** before escalating: stop the loop, assess, decompose differently.

---

## Explore Agent for Context Gathering

Use `explore` (Haiku model, fast) for the read phase when you need many files:

```
# Inside implementer prompt:
"If you need to understand the codebase before implementing,
 launch one sync explore agent with specific questions.
 Do NOT read files yourself — delegate to explore."
```

Explore prompt pattern:
```
Find the following in <repo>:
1. Where is <X> defined? (file + line)
2. What does <Y> accept as parameters?
3. List all files in <dir> that import <Z>
Return file paths and relevant snippets only.
```

---

## Parallel Dispatch Pattern

```sql
-- Find todos with no pending dependencies
SELECT t.id, t.title FROM todos t
WHERE t.status = 'pending'
AND NOT EXISTS (
  SELECT 1 FROM todo_deps td
  JOIN todos dep ON td.depends_on = dep.id
  WHERE td.todo_id = t.id AND dep.status != 'done'
);
```

Dispatch ALL ready todos simultaneously. Only block on true dependencies (verified via `todo_deps`).

---

## Repo-Specific Success Criteria

### digitalekanaler-main-frontend
```bash
SITE=norway ./node_modules/.bin/react-router typegen
./node_modules/.bin/tsc --noEmit
./node_modules/.bin/prettier --check <files>
./node_modules/.bin/eslint <files>  # ≤ 277 warnings
```

### ~/.copilot (skills/extensions)
```bash
wc -l SKILL.md | awk '{if($1>80){print "FAIL: SKILL.md is "$1" lines (max 80)"; exit 1}}'
ls -la scripts/*.sh | grep -v "^-rwx" && echo "WARN: scripts not executable"
```
