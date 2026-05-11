# Codex 引擎

[English](Codex-Engine)

cnb 默认运行 Claude Code，也可以选择 Codex 作为第二引擎。

## 启动方式

```bash
cnb codex
cnb --agent codex
CNB_AGENT=codex cnb
SWARM_AGENT=codex cnb swarm start
```

## 权限模式

选择 Codex 时，cnb 使用 Codex 最高的本地权限模式：

```bash
codex --dangerously-bypass-approvals-and-sandbox --cd <project> "<prompt>"
```

请单独使用该标志。不要将其与 `--ask-for-approval` 或 `--sandbox` 组合使用；Codex 会拒绝该组合。

## 信任提示

Codex 可能会显示工作区信任提示：

```text
Do you trust the contents of this directory?
Press enter to continue
```

tmux 后端会为受管会话自动确认此提示。如果冒烟测试卡在此处，请先更新信任提示处理逻辑，再将引擎启动视为完成。

## 冒烟测试

修改 Codex 启动代码时，请运行真正的 tmux 后端冒烟测试，而不是仅停留在命令构造阶段：

```bash
CNB_AGENT=codex SWARM_AGENT=codex ./bin/swarm start <session>
tmux list-panes -t <prefix>-<session> -F '#{pane_current_command}'
tmux capture-pane -t <prefix>-<session> -p -S -80
tmux kill-session -t <prefix>-<session>
```

预期结果是窗格保持在 Codex 中，而不是返回到 shell。
