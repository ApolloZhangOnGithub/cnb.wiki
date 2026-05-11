# Architecture
[中文版](Architecture-zh)

## Overview

cnb is a local orchestration layer for real agent CLI sessions. It does not simulate agents and does not route every coordination event through an LLM. It stores coordination state in SQLite and uses tmux for process isolation.

```text
User / Feishu / local terminal
          |
          v
Terminal supervisor tongxue
          |
          | board commands / task assignment / status summary
          v
.cnb/board.db  <---- dispatcher health checks and nudges
          |
          v
Background tongxue in tmux sessions
```

## Core Components

| Component | Purpose |
|-----------|---------|
| Terminal supervisor tongxue | User-facing session for a machine. It reports status, receives wake-up messages, and coordinates local projects. |
| Project tongxue | Claude Code or Codex sessions assigned to a project. |
| Board | SQLite database under `.cnb/board.db` for messages, inbox, tasks, bugs, pending actions, ownership, and status. |
| Dispatcher | Background process that monitors liveness, nudges idle sessions, and runs concerns. |
| tmux backend | Local process isolation and observability. |
| Global registry | `~/.cnb/` project list and shared credential status. |
| Web capture store | `.cnb/captures/` or `~/.cnb/captures/` artifacts for user-authorized page/app captures. |

## Important Paths

| Path | Purpose |
|------|---------|
| `.cnb/config.toml` | Project config and session list |
| `.cnb/board.db` | SQLite source of truth |
| `.cnb/sessions/*.md` | Session notes and status artifacts |
| `.cnb/dailies/` | Shift and daily reports |
| `.cnb/captures/<id>/` | Capture artifacts |
| `~/.cnb/projects.json` | Global project registry |
| `~/.cnb/config.toml` | Machine-level config such as Feishu bridge settings |

Legacy `.claudes/` directories are still supported for compatibility, but new projects initialize to `.cnb/`.

## Data Flow

1. A tongxue sends a message or updates state with `cnb board --as <name> ...`.
2. The command writes to SQLite directly.
3. Dispatcher and board views read from SQLite and tmux, not from model transcripts.
4. A recipient tongxue checks `inbox` or is nudged in its tmux session.
5. Daily reports, shutdown reports, and captures persist local artifacts for future sessions.

## Ownership

Ownership currently has a simple implementation:

- file owner lookup uses longest path-prefix matching;
- issue scan matches ownership patterns in issue title/body;
- CI failure routing is still broad.

This is enough for local accountability but not yet a mature intelligent routing system. Improving routing evidence, confidence, and fallback is tracked in issue #87.

## Design Principles

- **Local-first**: no hosted cnb service is required.
- **SQLite as truth**: durable coordination lives in a local database.
- **tmux as container**: sessions are observable and recoverable.
- **Commands before prompts**: coordination operations should be structured shell commands whenever possible.
- **Human-supervised autonomy**: cnb helps owners keep continuity, but it is not yet unattended.
