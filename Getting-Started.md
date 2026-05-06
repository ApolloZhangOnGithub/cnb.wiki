# Getting Started

## Installation

```bash
pip install claudes-code
```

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

## Commands

| Command | Description |
|---------|-------------|
| `/cs-team` | Team status + recent messages |
| `/cs-inbox` | Check messages to lead |
| `/cs-history` | Full message history |
| `/cs-assign <name> <task>` | Assign a task |
| `/cs-broadcast <msg>` | Message everyone |
| `/cs-add <name>` | Bring agent online |
| `/cs-kick <name>` | Take agent offline |
| `/cs-stop` | Stop all agents |
| `/cs-bugs` | View bug list |

## Observing Agents

```bash
tmux attach -t cc-xxxx-alice   # Watch alice's session live
# Ctrl-B D to detach
```
