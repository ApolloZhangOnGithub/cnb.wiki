# 架构
[English](Architecture)

## 概述

cnb 是面向真实 agent CLI 会话的本地编排层。它不模拟 agent，也不将每个协调事件都路由到 LLM。它将协调状态存储在 SQLite 中，并使用 tmux 进行进程隔离。

```text
User / Feishu / local terminal
          |
          v
Terminal supervisor tongxue
          |
          | board commands / task assignment / status summary
          v
.cnb/board.db  <---- dispatcher health checks and nudges
          |
          v
Background tongxue in tmux sessions
```

## 核心组件

| 组件 | 用途 |
|------|------|
| 终端主管同学 | 面向用户的机器会话。它汇报状态、接收唤醒消息并协调本地项目。 |
| 项目同学 | 分配到项目的 Claude Code 或 Codex 会话。 |
| Board | `.cnb/board.db` 下的 SQLite 数据库，用于消息、收件箱、任务、bug、待办操作、所有权和状态。 |
| 调度器 | 后台进程，监控存活状态、推动空闲会话并运行关注项。 |
| tmux 后端 | 本地进程隔离和可观测性。 |
| 全局注册表 | `~/.cnb/` 项目列表和共享凭证状态。 |
| 网页抓取存储 | `.cnb/captures/` 或 `~/.cnb/captures/` 产物，用于用户授权的页面/应用抓取。 |

## 重要路径

| 路径 | 用途 |
|------|------|
| `.cnb/config.toml` | 项目配置和会话列表 |
| `.cnb/board.db` | SQLite 数据源 |
| `.cnb/sessions/*.md` | 会话笔记和状态产物 |
| `.cnb/dailies/` | 班次和日报 |
| `.cnb/captures/<id>/` | 抓取产物 |
| `~/.cnb/projects.json` | 全局项目注册表 |
| `~/.cnb/config.toml` | 机器级配置，如飞书桥接设置 |

旧的 `.claudes/` 目录仍然支持以保持兼容性，但新项目初始化时使用 `.cnb/`。

## 数据流

1. 同学通过 `cnb board --as <name> ...` 发送消息或更新状态。
2. 命令直接写入 SQLite。
3. 调度器和 board 视图从 SQLite 和 tmux 读取，而非模型对话记录。
4. 接收方同学检查 `inbox` 或在其 tmux 会话中被推送。
5. 日报、下班报告和抓取内容将本地产物持久化，供后续会话使用。

## 所有权

所有权目前采用简单实现：

- 文件所有者查找使用最长路径前缀匹配；
- issue 扫描通过 issue 标题/正文中的所有权模式进行匹配；
- CI 失败路由仍然比较粗放。

这对于本地问责已经足够，但尚未成为成熟的智能路由系统。改进路由证据、置信度和兜底策略在 issue #87 中跟踪。

## 设计原则

- **本地优先**：不需要托管的 cnb 服务。
- **SQLite 即真相**：持久化的协调状态存储在本地数据库中。
- **tmux 即容器**：会话可观测且可恢复。
- **命令优先于提示词**：协调操作应尽可能使用结构化的 shell 命令。
- **人类监督的自治**：cnb 帮助所有者保持连续性，但尚未实现无人值守。
