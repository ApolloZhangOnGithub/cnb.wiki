# Project Discovery

[中文版](Project-Discovery-zh)

`cnb projects scan` audits a Mac for real cnb projects. It is the machine-level view used by the terminal supervisor tongxue before reporting project status.

## Commands

```bash
cnb projects scan
cnb projects scan --max-depth 5
cnb projects scan --root "$HOME/Desktop/Toolbase_Skills" --root "$HOME/Desktop"
cnb projects scan --mode marker
cnb projects scan --json
cnb projects scan --max-depth 5 --register
```

## Scan Modes

| Mode | Meaning |
|------|---------|
| `board` | default; reports projects with `.cnb/board.db` or legacy `.claudes/board.db` |
| `marker` | audits `.cnb/` and `.claudes/` marker directories even when `board.db` is missing |

Use `--mode marker` for migration or partial-initialization audits. Do not treat marker-only entries as active projects.

## Options

- `--root PATH` can be repeated.
- `CNB_SCAN_ROOTS` can override default roots.
- `--max-depth N` limits traversal from each root.
- `--no-legacy` ignores `.claudes/board.db`.
- `--register` refreshes discovered board-backed projects in `~/.cnb/projects.json`.
- `--json` emits machine-readable output.

`--register` does not remove stale entries. Review scan output before any cleanup.

## Output

Each discovered project includes:

- project path and config directory
- configured and running tmux sessions for the project prefix
- board counts for sessions, tasks, unread inbox items, and latest message
- Git branch, latest commit summary, and dirty file count when available

The scanner is intentionally bounded and prunes heavy directories such as `.git`, `.venv`, `node_modules`, build outputs, media folders, and caches.
