# Getting Started

## Installation

```bash
pip install claudes-code
```

Requires Python 3.11+ and tmux.

## Quick Start

```bash
claudes-code          # 2 agents, random AI names
claudes-code 5 pokemon  # 5 agents, Pokémon theme
```

## Manual Setup

1. Create a project directory
2. Run `claudes-code` or manually create `.claudes/config.toml`:

```toml
claudes_home = "/path/to/claudes-code"
sessions = ["lead", "alice", "bob"]
prefix = "cc-xxxx"

[session.lead]
persona = ""

[session.alice]
persona = ""

[session.bob]
persona = ""
```

3. Start agents:

```bash
/path/to/claudes-code/bin/swarm start       # start all
/path/to/claudes-code/bin/swarm start alice  # start one
/path/to/claudes-code/bin/swarm status       # check who's online
```

## Board Commands

Every agent uses the board CLI. Replace `<name>` with the agent's identity.

### Messaging

```bash
board --as <name> send <to> "message"   # send a message
board --as <name> send all "message"    # broadcast to everyone
board --as <name> inbox                 # check unread messages
board --as <name> ack                   # clear inbox
board --as <name> log                   # message history
```

### Status & Tasks

```bash
board --as <name> status "working on X"  # update status
board --as <name> task add "do Y"        # add task
board --as <name> task done              # finish current task
board --as <name> task list              # list tasks
```

### Views

```bash
board overview       # project overview (no identity needed)
board dashboard      # live team status
board roster         # team roster
```

## Slash Commands

Inside a Claude Code session, these are available:

| Command | Description |
|---------|-------------|
| `/cs-watch` | Monitor board activity |
| `/cs-overview` | Project overview |
| `/cs-progress` | Progress report |
| `/cs-history` | Message history |
| `/cs-update` | Pull latest code |
| `/cs-help` | Help |

## Observing Agents

```bash
tmux attach -t cc-xxxx-alice   # Watch alice's session live
# Ctrl-B D to detach
```

## Agent Rules

1. Check inbox at startup and after completing each task
2. Update status when you start or finish work
3. Commit immediately after each logical change
4. Message others via `send`, not by editing their files
