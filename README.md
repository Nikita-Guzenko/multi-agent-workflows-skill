# Multi-Agent Workflows Skill for Claude Code

A skill that teaches Claude Code to orchestrate complex tasks using a kitchen brigade model: one orchestrator plans and delegates, sub-agents execute scoped tickets with fresh context windows.

## Installation

```bash
# Clone to your Claude Code skills directory
git clone https://github.com/anthropics/multi-agent-workflows-skill.git ~/.claude/skills/multi-agent-workflows
```

Or manually copy `SKILL.md` to `~/.claude/skills/multi-agent-workflows/SKILL.md`

## Usage

The skill triggers automatically when you say things like:
- "Use subagents to refactor this codebase"
- "Orchestrate parallel agents to build this feature"
- "Spawn agents to generate 10 design variations"
- "Delegate the frontend to one agent and backend to another"

Or invoke directly: `/multi-agent-workflows`

## The Five Patterns

| Pattern | Name | Use Case |
|---------|------|----------|
| 1 | Prep Line | N parallel variations, curate best |
| 2 | Dinner Rush | Parallel swarm, no file overlap |
| 3 | Courses | Phased waves (explore → build → test) |
| 4 | Assembly | Sequential pipeline, state in files |
| 5 | Gordon Ramsay | Build/verify separation (always layer this) |

## Core Principles

1. **Orchestrator never reads files or runs commands** — only spawns sub-agents
2. **Sub-agents get scoped tickets**, not full history
3. **State lives in files**, not conversation
4. **No two sub-agents edit the same file in parallel**
5. **Cap retry loops at 3**, then escalate to human

## License

MIT
