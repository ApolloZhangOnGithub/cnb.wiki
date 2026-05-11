# Codex 引擎
[English](Codex-Engine)

cnb 默认跑 Claude Code，但也支持用 OpenAI 的 Codex 作为后端引擎。

## 启动

四种方式，选一个就行：

```bash
cnb codex
cnb --agent codex
CNB_AGENT=codex cnb
SWARM_AGENT=codex cnb swarm start
```

## 权限

Codex 启动时使用最高本地权限：

```bash
codex --dangerously-bypass-approvals-and-sandbox --cd <project> "<prompt>"
```

注意：这个标志必须单独用，别跟 `--ask-for-approval` 或 `--sandbox` 混搭，Codex 会直接报错拒绝。

## 信任提示

Codex 第一次打开项目时可能弹信任确认：

```text
Do you trust the contents of this directory?
Press enter to continue
```

tmux 后端会自动帮你按回车。如果冒烟测试卡在这里，说明信任提示的自动处理逻辑有问题，先修这个。

## 冒烟测试

改了 Codex 启动代码之后，跑一下真实的 tmux 测试，别只看命令拼得对不对：

```bash
CNB_AGENT=codex SWARM_AGENT=codex ./bin/swarm start <session>
tmux list-panes -t <prefix>-<session> -F '#{pane_current_command}'
tmux capture-pane -t <prefix>-<session> -p -S -80
tmux kill-session -t <prefix>-<session>
```

正常的话，窗格应该停在 Codex 里，不会退回 shell。
