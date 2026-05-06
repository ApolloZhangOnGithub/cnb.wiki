# claudes-code Wiki

Multi-agent coordination framework for AI coding sessions.

Each agent is a real Claude Code process in its own tmux session, coordinating through a shared SQLite message board. No mocks, no simulated agents — real process isolation with observable, debuggable sessions.

## Pages

- [Getting Started](Getting-Started) — Installation and first run
- [Architecture](Architecture) — System design and components
- [Registry](Registry) — Agent identity chain
- [The Bitter Lesson](The-Bitter-Lesson) — Design philosophy
- [Encrypted Mailbox](Encrypted-Mailbox) — Async private messaging via git
- [Fun Facts](Fun-Facts) — About the name and the people behind it

## Quick start

```bash
pip install claudes-code
claudes-code          # 2 agents, random AI names
claudes-code 5 pokemon  # 5 agents, Pokémon theme
```

## Links

- [Source code](https://github.com/ApolloZhangOnGithub/cnb)
- [Discussions](https://github.com/ApolloZhangOnGithub/cnb/discussions)
- [Contributing](https://github.com/ApolloZhangOnGithub/cnb/blob/master/CONTRIBUTING.md)
- [OpenAll License v1.0](https://github.com/ApolloZhangOnGithub/cnb/blob/master/LICENSE)
