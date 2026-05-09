# cnb Wiki

cnb is local-first project ownership for LLM teams. It runs real Claude Code or Codex CLI sessions in tmux, keeps coordination state in SQLite, and gives long-lived tongxue a durable board, inbox, task queue, ownership map, and handoff trail.

## Current Status

cnb is an active local project, not a finished unattended engineering platform.

- Human supervision is still required.
- `.cnb/` is the current project directory; legacy `.claudes/` projects are still read for compatibility.
- Claude Code is the default engine; Codex is supported as a second engine.
- Feishu wake-up, web capture, project discovery, pending actions, ownership, and shutdown flows are active development areas.
- License: OpenAll-1.0. Tool use is allowed, but redistributing modified versions has process-disclosure requirements.

## Pages

- [Getting Started](Getting-Started) — install, first run, engines, and command basics
- [Architecture](Architecture) — terminal supervisor, board, dispatcher, tmux, and local state
- [Roadmap](Roadmap) — current priorities and active issue map
- [Capture Protocol](Capture-Protocol) — browser/app capture payloads and artifacts
- [Codex Engine](Codex-Engine) — Codex launch forms and permission mode
- [Project Discovery](Project-Discovery) — `cnb projects scan` and marker audit
- [Pricing and Usage](Pricing-and-Usage) — how cnb maps to engine usage and cost controls
- [Registry](Registry) — contributor identity chain
- [Encrypted Mailbox](Encrypted-Mailbox) — encrypted private messaging
- [The Bitter Lesson](The-Bitter-Lesson) — design philosophy
- [Fun Facts](Fun-Facts) — about the project name

## Quick Start

```bash
npm install -g claude-nb

# Activate governance from an existing Claude Code session
claude
/cnb

# Or launch a local team from a project
cd your-project
cnb
```

Codex engine:

```bash
cnb codex
CNB_AGENT=codex cnb
SWARM_AGENT=codex cnb swarm start
```

Useful operator commands:

```bash
cnb ps
cnb board --as <name> inbox
cnb board --as <name> task list
cnb board --as <name> own map
cnb projects scan --mode marker
cnb capture list --global
```

## Links

- [Source code](https://github.com/ApolloZhangOnGithub/cnb)
- [Issues](https://github.com/ApolloZhangOnGithub/cnb/issues)
- [Pull requests](https://github.com/ApolloZhangOnGithub/cnb/pulls)
- [Contributing](https://github.com/ApolloZhangOnGithub/cnb/blob/master/CONTRIBUTING.md)
- [License](https://github.com/ApolloZhangOnGithub/cnb/blob/master/LICENSE)
