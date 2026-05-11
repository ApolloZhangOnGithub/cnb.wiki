# 架构
[English](Architecture)

cnb 是一个本地编排层，让多个 agent CLI 会话在同一台机器上有序协作。它不模拟 agent，也不把每个协调动作都丢给 LLM——协调状态存在 SQLite 里，进程隔离靠 tmux。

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

**终端主管同学** 是面向用户的入口。每台机器一个，负责汇报状态、接收外部消息、协调本地所有项目。

**Board** 是整个系统的心脏——一个 SQLite 数据库（`.cnb/board.db`），存储消息、任务、bug、状态、所有权等一切协调数据。同学之间不直接通信，都通过 board。

**调度器** 在后台运行，负责监控同学存活状态、推动空闲会话、执行关注项。

**tmux 后端** 提供进程隔离和可观测性——每个同学是一个 tmux 窗口，随时可以 attach 进去看。

**全局注册表**（`~/.cnb/`）维护跨项目的配置和状态。

## 重要路径

| 路径 | 用途 |
|------|------|
| `.cnb/board.db` | 所有协调数据的唯一真相来源 |
| `.cnb/config.toml` | 项目配置、会话列表 |
| `~/.cnb/` | 全局注册表、机器级配置 |

## 数据怎么流动

1. 同学执行 `cnb board --as <name> ...`，命令直接写入 SQLite。
2. 调度器和 board 视图从 SQLite 和 tmux 读取状态——不碰模型对话记录。
3. 接收方同学通过 `inbox` 拉取消息，或被调度器推送到 tmux 会话。
4. 日报、抓取内容等产物持久化在本地，供后续会话使用。

## 所有权

目前是简单实现：文件所有者按最长路径前缀匹配，issue 扫描靠标题/正文里的模式匹配，CI 故障路由还比较粗放。够用，但还不是智能路由。改进计划见 [#87](https://github.com/ApolloZhangOnGithub/cnb/issues/87)。

## 设计原则

cnb 的设计选择可以归结为一句话：**协调应该是廉价的。**

本地优先——不需要任何托管服务，所有数据在你的机器上。SQLite 是唯一的真相来源，不是某个 agent 的记忆。tmux 是容器，会话可观测、可恢复、可随时介入。命令优先于提示词——能用结构化的 shell 命令解决的事，不要丢给 LLM。

这套系统帮助所有者保持连续性，但它不试图替代人类判断。自治是方向，监督是现状。
