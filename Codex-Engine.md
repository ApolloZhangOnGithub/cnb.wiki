# Codex Engine

[中文版](Codex-Engine-zh)

cnb can run Claude Code by default or Codex as a second engine.

## Launch Forms

```bash
cnb codex
cnb --agent codex
CNB_AGENT=codex cnb
SWARM_AGENT=codex cnb swarm start
```

## Permission Mode

When Codex is selected, cnb uses Codex's top local permission mode:

```bash
codex --dangerously-bypass-approvals-and-sandbox --cd <project> "<prompt>"
```

Use that flag by itself. Do not combine it with `--ask-for-approval` or `--sandbox`; Codex rejects that combination.

## Trust Prompt

Codex may show a workspace trust prompt:

```text
Do you trust the contents of this directory?
Press enter to continue
```

The tmux backend auto-confirms this prompt for managed sessions. If a smoke test stalls there, update the trust prompt handling before treating the engine launch as done.

## Smoke Test

When changing Codex launch code, run a real tmux-backed smoke test instead of stopping at command construction:

```bash
CNB_AGENT=codex SWARM_AGENT=codex ./bin/swarm start <session>
tmux list-panes -t <prefix>-<session> -F '#{pane_current_command}'
tmux capture-pane -t <prefix>-<session> -p -S -80
tmux kill-session -t <prefix>-<session>
```

The expected result is that the pane remains in Codex instead of returning to the shell.
