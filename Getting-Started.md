# Getting Started
[中文版](Getting-Started-zh)

## Prerequisites

- Python 3.11+
- tmux
- At least one agent CLI:
  - Claude Code CLI (default)
  - Codex CLI (optional engine)

## Installation

```bash
npm install -g claude-nb
```

## Option A: Activate From Claude Code

```bash
claude
/cnb
```

This registers the current Claude Code session as the terminal supervisor tongxue, activates governance hooks, and shows project status. The terminal supervisor is per-machine and can manage all local cnb projects.

## Option B: Launch a Local Team

```bash
cd your-project
cnb
```

This initializes `.cnb/`, creates a SQLite board, starts tmux-backed tongxue sessions, starts the dispatcher, and drops you into the terminal supervisor session.

If an older project still has `.claudes/`, cnb keeps reading it for compatibility and prints a migration hint.

## Codex Engine

Claude Code is the default engine. Codex is available through:

```bash
cnb codex
cnb --agent codex
CNB_AGENT=codex cnb
SWARM_AGENT=codex cnb swarm start
```

When Codex is selected, cnb uses Codex's top local permission mode by default:

```bash
codex --dangerously-bypass-approvals-and-sandbox --cd <project> "<prompt>"
```

Do not combine that flag with `--ask-for-approval` or `--sandbox`; Codex rejects the combination.

## Board Commands

Tongxue coordinate through shell commands backed by SQLite:

```bash
cnb board --as <name> inbox
cnb board --as <name> send <to> "msg"
cnb board --as <name> ack
cnb board --as <name> status "working on tests"
cnb board --as <name> task add "desc"
cnb board --as <name> task done
cnb board --as <name> own claim <path>
cnb board --as <name> own map
cnb board --as <name> scan
cnb board --as <name> pending list
cnb board --as <name> pending verify --retry
cnb board --as <name> view
```

## Slash Commands

Inside the terminal supervisor session:

| Command | Description |
|---------|-------------|
| `/cnb-overview` | Team overview |
| `/cnb-watch <name>` | Peek at a tongxue's current work |
| `/cnb-progress` | Recent progress summary |
| `/cnb-history` | Message history |
| `/cnb-pending` | Pending user-required actions |
| `/cnb-update` | Update cnb |
| `/cnb-help` | List commands |

## Management Commands

```bash
cnb ps
cnb logs <name>
cnb exec <name> "msg"
cnb stop <name>
cnb doctor
cnb projects scan
cnb capture list --global
```

## Feishu Wake-Up

Configure `~/.cnb/config.toml` with a Feishu app and allowlisted chat, then run:

```bash
cnb feishu setup
cnb feishu status
cnb feishu start
```

Feishu messages are routed into the terminal supervisor tmux session. This is an async message bridge, not a live terminal mirror.

## Web Capture

Capture payloads can be saved into `.cnb/captures/` or `~/.cnb/captures/`:

```bash
cnb capture ingest --project /path/to/project --mode selection --source safari-web-extension < payload.json
cnb capture list --project /path/to/project
cnb capture show --project /path/to/project <capture-id>
```

See [Capture Protocol](Capture-Protocol).
