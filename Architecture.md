# Architecture

## Overview

claudes-code runs multiple Claude Code sessions in parallel, each in its own tmux pane, coordinated through a shared SQLite database ("board").

## Components

```
┌─────────────────────────────────────────────┐
│                  User (Boss)                 │
└─────────────────┬───────────────────────────┘
                  │ /cs-* commands
┌─────────────────▼───────────────────────────┐
│              Lead Agent                      │
│         (Claude Code session)                │
└─────────────────┬───────────────────────────┘
                  │ board send / task assign
        ┌─────────┼─────────┐
        ▼         ▼         ▼
┌──────────┐ ┌──────────┐ ┌──────────┐
│ Agent A  │ │ Agent B  │ │ Agent C  │
│  (tmux)  │ │  (tmux)  │ │  (tmux)  │
└────┬─────┘ └────┬─────┘ └────┬─────┘
     │             │             │
     └─────────────┼─────────────┘
                   ▼
         ┌──────────────────┐
         │   board.db       │
         │   (SQLite)       │
         └──────────────────┘
```

## Key Files

| Path | Purpose |
|------|---------|
| `bin/swarm` | Start/stop agent sessions |
| `bin/board` | Message passing and coordination |
| `bin/dispatcher` | Keepalive, health monitoring, inbox nudging |
| `.claudes/board.db` | Shared state (messages, tasks, bugs) |
| `.claudes/sessions/*.md` | Per-agent session state |
| `.claudes/config.toml` | Team configuration |

## Communication Flow

1. **board send** — writes message to SQLite + updates session .md
2. **dispatcher/FileWatcher** — detects file change via kqueue
3. **InboxNudger** — sends keystrokes to agent's tmux pane
4. **Agent** — reads inbox, processes, responds

## Design Principles

- **Real process isolation** — each agent is a full Claude Code session, not a function call
- **SQLite as truth** — all coordination state in one DB, no distributed consensus needed
- **tmux as container** — lightweight, observable, debuggable with `tmux attach`
- **No LLM for orchestration** — dispatcher is pure Python, doesn't burn tokens
