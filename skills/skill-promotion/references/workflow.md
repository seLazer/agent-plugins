# Skill Promotion Workflow

Read this file fully before acting.

---

## Setup: Initialize Personal Plugin Repo (one-time)

`seLazer/agent-plugins` doesn't exist yet. Create it before any promotion:

```bash
gh repo create seLazer/agent-plugins --public --description "Personal Copilot CLI agent skills"
cd /tmp && mkdir agent-plugins-init && cd agent-plugins-init && git init
```

Create `plugin.json`:
```json
{
  "name": "skills",
  "description": "Jon's personal agent skills",
  "version": "0.1.0",
  "author": { "name": "Jon Lauser" },
  "repository": "https://github.com/seLazer/agent-plugins",
  "skills": "./"
}
```

```bash
git add plugin.json && git commit -m "init: personal agent plugin"
gh repo set-default seLazer/agent-plugins
git push -u origin main
```

After repo exists, install it:
```
/plugin install personal/skills
```

---

## Auto-Promotion Check (run before any manual promotion)

```bash
bash ~/.copilot/scripts/update-skill-stats.sh  # refresh usage data
bash ~/.copilot/scripts/check-promotions.sh    # see what's ready
```

Thresholds:
- WIP → Personal: `use_count_30d >= 3` AND `change_count_90d <= 5`
- Personal → Job PR: `use_count_30d >= 5` AND `change_count_90d <= 2`

---

## Path A: WIP → Personal Plugin

**When:** Skill is working, tested in real sessions, ready for reuse.

### Preflight

```bash
SKILL=<skill-name>
# Must be ≤ 80 lines
wc -l ~/.copilot/skills/$SKILL/SKILL.md | awk '{if($1>80){print "FAIL: "$1" lines (max 80)"; exit 1}else{print "OK: "$1" lines"}}'
# Check promotion thresholds
bash ~/.copilot/scripts/check-promotions.sh | grep "$SKILL" || echo "(not yet at threshold — ok to promote manually)"
```

### Steps

1. **Identify the skill** to promote:
   ```bash
   ls /Users/jonl/.copilot/skills/
   ```

2. **Clone personal repo** (or use existing clone):
   ```bash
   # Find or clone
   ls /Users/jonl/personal-repos/ | grep agent-plugins || \
     git clone https://github.com/seLazer/agent-plugins /Users/jonl/personal-repos/agent-plugins
   ```

3. **Copy the skill folder**:
   ```bash
   SKILL=<skill-name>
   cp -r /Users/jonl/.copilot/skills/$SKILL /Users/jonl/personal-repos/agent-plugins/
   ```

4. **Update `plugin.json`** if needed (the `skills: "./"` glob picks up all skill dirs automatically)

5. **Commit and push**:
   ```bash
   cd /Users/jonl/personal-repos/agent-plugins
   git add .
   git commit -m "skill: add $SKILL"
   git push
   ```

6. **Reload the plugin**:
   ```
   /plugin update personal/skills
   ```

7. **Optionally remove from WIP** once confirmed working from personal:
   ```bash
   rm -rf /Users/jonl/.copilot/skills/<skill-name>
   ```

---

## Path B: Personal Plugin → Job Plugin (PR)

**When:** Skill has proven value in your own work and could help the whole team.

### Preflight

```bash
SKILL=<skill-name>
# Must be ≤ 80 lines
wc -l ~/.copilot/skills/$SKILL/SKILL.md | awk '{if($1>80){print "FAIL: "$1" lines (max 80)"; exit 1}else{print "OK: "$1" lines"}}'
# Check stable enough for team use
bash ~/.copilot/scripts/check-promotions.sh | grep "JOB PR.*$SKILL" || echo "(below threshold — consider waiting)"
```

### Steps

1. **Check the skill exists in personal repo**:
   ```bash
   gh api repos/seLazer/agent-plugins/contents/<skill-name>/SKILL.md --jq '.name'
   ```

2. **Fork or check fork exists**:
   ```bash
   gh repo fork nsbno/agent-plugins --clone=false 2>/dev/null || echo "already forked"
   ```

3. **Clone nsbno/agent-plugins fork locally**:
   ```bash
   NSBNO_CLONE=/tmp/nsbno-agent-plugins-pr
   rm -rf $NSBNO_CLONE
   gh repo clone seLazer/nsbno-agent-plugins $NSBNO_CLONE 2>/dev/null || \
     git clone https://github.com/seLazer/agent-plugins $NSBNO_CLONE
   ```

   > Note: If forking nsbno/agent-plugins as seLazer, it'll be at `seLazer/agent-plugins` — same name. Be careful not to confuse with personal plugin. Consider using `seLazer/nsbno-agent-plugins-fork` as fork name.

   **Simpler approach using gh:**
   ```bash
   SKILL=<skill-name>
   BRANCH="add-${SKILL}"
   
   # Clone upstream directly (no fork needed for PR if you have access)
   cd /tmp && git clone https://github.com/nsbno/agent-plugins nsbno-pr && cd nsbno-pr
   git checkout -b $BRANCH
   ```

4. **Copy skill from personal plugin**:
   ```bash
   # Get skill files from personal repo via gh
   SKILL=<skill-name>
   gh api repos/seLazer/agent-plugins/git/trees/main?recursive=1 \
     --jq ".tree[] | select(.path | startswith(\"$SKILL/\")) | .path" | \
   while read path; do
     mkdir -p "/tmp/nsbno-pr/$(dirname $path)"
     gh api "repos/seLazer/agent-plugins/contents/$path" --jq '.content' | \
       base64 -d > "/tmp/nsbno-pr/$path"
   done
   ```

5. **Commit and open PR**:
   ```bash
   cd /tmp/nsbno-pr
   git add $SKILL/
   git commit -m "skill: add $SKILL from personal plugin"
   git push -u origin $BRANCH
   gh pr create \
     --repo nsbno/agent-plugins \
     --title "skill: add $SKILL" \
     --body "Promoting personal skill to team plugin.

   ## What it does
   $(head -5 $SKILL/SKILL.md | tail -1)

   ## Tested in
   - Personal sessions for [N] weeks
   " \
     --head "seLazer:$BRANCH"
   ```

6. **Verify PR was created**:
   ```bash
   gh pr list --repo nsbno/agent-plugins
   ```

---

## Precedence Rules

Skills are loaded in this order (first match wins):
1. `skillDirectories` entries in `settings.json` — your WIP skills
2. Installed plugin skills (personal, then vy)

This means a WIP skill with the same name as a plugin skill **shadows** the plugin version — useful for testing overrides.

---

## Troubleshooting

- **Plugin not updating after push**: Run `/plugin update personal/skills` in CLI
- **Skill not appearing**: Check `skillDirectories` in `~/.copilot/settings.json`
- **PR blocked**: Ensure your fork of `nsbno/agent-plugins` is up to date with main
