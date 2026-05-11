# 快速开始
[English](Getting-Started)

## 前置条件

- Python 3.11+
- tmux
- 至少一个 agent CLI：
  - Claude Code CLI（默认）
  - Codex CLI（可选引擎）

## 安装

```bash
npm install -g claude-nb
```

## 方式 A：从 Claude Code 中激活

```bash
claude
/cnb
```

这会将当前 Claude Code 会话注册为终端主管同学，激活治理钩子，并显示项目状态。终端主管是按机器分配的，可以管理所有本地 cnb 项目。

## 方式 B：启动本地团队

```bash
cd your-project
cnb
```

这会初始化 `.cnb/`，创建 SQLite board，启动 tmux 后台同学会话，启动调度器，然后进入终端主管会话。

如果旧项目仍然使用 `.claudes/`，cnb 会继续读取以保持兼容，并打印迁移提示。

## Codex 引擎

Claude Code 是默认引擎。Codex 可通过以下方式使用：

```bash
cnb codex
cnb --agent codex
CNB_AGENT=codex cnb
SWARM_AGENT=codex cnb swarm start
```

选择 Codex 时，cnb 默认使用 Codex 的最高本地权限模式：

```bash
codex --dangerously-bypass-approvals-and-sandbox --cd <project> "<prompt>"
```

不要将该标志与 `--ask-for-approval` 或 `--sandbox` 组合使用；Codex 会拒绝这种组合。

## Board 命令

同学们通过 SQLite 支撑的 shell 命令进行协调：

```bash
cnb board --as <name> inbox
cnb board --as <name> send <to> "msg"
cnb board --as <name> ack
cnb board --as <name> status "working on tests"
cnb board --as <name> task add "desc"
cnb board --as <name> task done
cnb board --as <name> own claim <path>
cnb board --as <name> own map
cnb board --as <name> scan
cnb board --as <name> pending list
cnb board --as <name> pending verify --retry
cnb board --as <name> view
```

## 斜杠命令

在终端主管会话中：

| 命令 | 说明 |
|------|------|
| `/cnb-overview` | 团队概览 |
| `/cnb-watch <name>` | 查看某个同学的当前工作 |
| `/cnb-progress` | 近期进展摘要 |
| `/cnb-history` | 消息历史 |
| `/cnb-pending` | 待处理的用户操作 |
| `/cnb-update` | 更新 cnb |
| `/cnb-help` | 列出命令 |

## 管理命令

```bash
cnb ps
cnb logs <name>
cnb exec <name> "msg"
cnb stop <name>
cnb doctor
cnb projects scan
cnb capture list --global
```

## 飞书唤醒

在 `~/.cnb/config.toml` 中配置飞书应用和白名单群聊，然后运行：

```bash
cnb feishu setup
cnb feishu status
cnb feishu start
```

飞书消息会被路由到终端主管的 tmux 会话中。这是一个异步消息桥，不是实时终端镜像。

## 网页抓取

抓取载荷可以保存到 `.cnb/captures/` 或 `~/.cnb/captures/`：

```bash
cnb capture ingest --project /path/to/project --mode selection --source safari-web-extension < payload.json
cnb capture list --project /path/to/project
cnb capture show --project /path/to/project <capture-id>
```

参见[抓取协议](Capture-Protocol)。
