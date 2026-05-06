# cnb Wiki

Multi-agent coordination framework for Claude Code sessions.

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
npm install -g claude-nb
cnb              # 2 agents, AI-legends theme
cnb 5 pokemon    # 5 agents, Pokémon theme
cnb compose      # launch from cnb.toml team config
```

Themes: `ai` `animal` `food` `lang` `music` `myth` `pokemon` `space`

## Links

- [Source code](https://github.com/ApolloZhangOnGithub/cnb)
- [Issues](https://github.com/ApolloZhangOnGithub/cnb/issues)
- [Contributing](https://github.com/ApolloZhangOnGithub/cnb/blob/master/CONTRIBUTING.md)
- [MIT License](https://github.com/ApolloZhangOnGithub/cnb/blob/master/LICENSE)
