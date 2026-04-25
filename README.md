# agent-plugins

Personal GitHub Copilot CLI plugin repository for [seLazer](https://github.com/seLazer).

## Skills

| Skill | Description |
|---|---|
| `capture-workflows` | Review a session and extract reusable workflows as skills |
| `fleet-subagents` | Orchestrate parallel sub-agents with the implementer+reviewer pattern |
| `skill-promotion` | Promote skills through WIP → personal → job plugin pipeline |

## Install

```bash
copilot skills install personal
```

## Pipeline

Skills live at three stages:

```
WIP (~/.copilot/skills/)  →  Personal (this repo)  →  Job (nsbno/agent-plugins)
```
