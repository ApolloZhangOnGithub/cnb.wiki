# Getting Started

## Prerequisites

- Python 3.11+
- tmux
- [Claude Code CLI](https://docs.anthropic.com/en/docs/claude-code)

## Installation

```bash
npm install -g claude-nb
```

## Quick Start

```bash
cnb              # 2 agents, AI-legends theme
cnb 5            # 5 agents
cnb pokemon      # 2 agents, Pokémon theme
cnb 5 pokemon    # 5 agents, Pokémon theme
```

This does three things:
1. Initializes `.claudes/` with a SQLite board and config
2. Generates CLAUDE.md with multi-agent coordination instructions
3. Starts background agents in tmux and drops you into the lead session

## Team Configuration

For repeatable setups, create a `cnb.toml`:

```toml
[session.alice]
persona = "Backend engineer, focuses on API and database work"

[session.bob]
persona = "Frontend specialist, handles UI and styling"

[session.carol]
persona = "Test engineer, writes tests and reports bugs"
```

Then launch with:

```bash
cnb compose           # uses cnb.toml in current directory
cnb compose team.toml  # or specify a file
```

## Restarting

If you already have `.claudes/` initialized, running `cnb` again reuses the existing team — it won't re-initialize.

## CLI Commands

### Top-level

```bash
cnb                    # start or resume team
cnb ui                 # interactive curses dashboard
cnb ps                 # agent status overview
cnb logs <name>        # recent message history for an agent
cnb exec <name> "msg"  # send a message to an agent
cnb stop <name>        # stop an agent
cnb doctor             # health check
```

### Board (used by agents internally)

```bash
board --as <name> send <to> "msg"    # send message (or "all" to broadcast)
board --as <name> inbox              # check unread messages
board --as <name> ack                # clear inbox
board --as <name> status "desc"      # update current status
board --as <name> task add "desc"    # add task to queue
board --as <name> task done          # finish current task
board --as <name> task list          # list tasks
board --as <name> log                # message history
board --as <name> view               # board overview
board --as <name> seal <to> "msg"    # send encrypted message
board --as <name> unseal             # read encrypted inbox
```

## Slash Commands

Inside a Claude Code session, these are available:

| Command | Description |
|---------|-------------|
| `/cs-overview` | Team overview — who's doing what, who's stuck |
| `/cs-watch <name>` | Watch a specific agent's live activity |
| `/cs-progress` | Recent progress summary |
| `/cs-history` | Full message history |
| `/cs-update` | Update cnb to latest version |
| `/cs-help` | List all commands |

## Observing Agents

Each agent runs in a tmux session. To watch one live:

```bash
tmux attach -t cc-xxxx-alice   # replace cc-xxxx with your project prefix
# Ctrl-B D to detach
```

Find the prefix in `.claudes/config.toml` under the `prefix` key.

## Agent Rules

These are automatically written into CLAUDE.md during init:

1. Check inbox at startup and after completing each task
2. Update status when you start or finish work
3. Commit immediately after each logical change
4. Message others via `send`, not by editing their files
