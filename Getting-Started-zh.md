# 快速开始
[English](Getting-Started)

cnb 是一个本地多 agent 协调框架——让多个 Claude Code 会话像一个团队一样协作。你可以在一个终端里快速体验，也可以启动一整支团队。

## 前置条件

Python 3.11+、tmux，以及至少一个 agent CLI（Claude Code 或 Codex）。

## 安装

```bash
npm install -g claude-nb
```

## 两种启动方式

### 从 Claude Code 里激活（推荐上手）

```bash
claude
/cnb
```

当前会话会变成「终端主管同学」——按机器分配的管理角色，负责汇报状态、接收外部消息、协调本地所有项目。

### 启动完整团队

```bash
cd your-project
cnb
```

这一条命令做了四件事：初始化 `.cnb/` 目录、创建 SQLite board、在 tmux 后台拉起同学会话、启动调度器，最后进入终端主管会话。

> 旧项目如果还在用 `.claudes/`，cnb 会兼容读取并提示迁移。

## Codex 引擎

默认引擎是 Claude Code。想用 Codex，任选一种方式：

```bash
cnb codex
cnb --agent codex
CNB_AGENT=codex cnb
```

Codex 模式默认启用最高本地权限（`--dangerously-bypass-approvals-and-sandbox`），不要和 `--ask-for-approval` 或 `--sandbox` 混用。

## 日常命令速查

同学之间通过 board 命令协调，所有状态存在 SQLite 里：

```bash
cnb board --as <name> inbox          # 查收件箱
cnb board --as <name> send <to> "msg"  # 发消息
cnb board --as <name> status "doing X" # 更新状态
cnb board --as <name> task add "desc"  # 加任务
cnb board --as <name> task done        # 完成任务
cnb board --as <name> view             # 看全局
```

终端主管会话里还有一组斜杠命令：`/cnb-overview`（团队概览）、`/cnb-watch <name>`（看某人）、`/cnb-pending`（待处理）、`/cnb-help`（所有命令）。

## 管理与运维

```bash
cnb ps              # 列出运行中的同学
cnb logs <name>     # 查日志
cnb exec <name> "msg"  # 向同学发指令
cnb stop <name>     # 停止同学
cnb doctor          # 健康检查
```

飞书唤醒和网页抓取的配置详见 [飞书桥接](Feishu-Bridge) 和 [抓取协议](Capture-Protocol)。
