# OpenClaw

Personal AI orchestration daemon for VerbaFlow LLC.

## Status

**Installed but not primary.** Hermes Agent handles orchestration until OpenClaw stabilizes.

- **Primary orchestration:** Hermes Agent (DeepSeek V3 default, Ollama local fallback)
- **OpenClaw role:** Standby — will activate when stability improves
- **Migration path:** `hermes claw migrate`

## Stack

| Tool | Role | Model |
|---|---|---|
| Hermes | Knowledge & cron automation (primary) | DeepSeek V3, Ollama local, GLM 5.1 |
| OpenClaw | Orchestration, scheduling, messaging (standby) | Qwen 3.6 Plus, GLM 5.1 |
| OpenCode | Daily driver | Kimi K2.5 Go |
| Claude Code | Architecture escalation | Opus 4.6 |

## Setup

```bash
npm install -g openclaw@latest
openclaw setup --wizard
```

## Config

OpenClaw config lives at `~/.openclaw/`. Shared context at `~/.claude/CLAUDE.md` and `~/.config/opencode/skills/`.