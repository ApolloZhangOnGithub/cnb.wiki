# 定价与用量
[English](Pricing-and-Usage)

cnb 是本地编排软件。它不按消息、按同学或按项目计费。成本来自 cnb 下层的 agent 引擎，以及 agent 调用的任何外部服务。

## 你为什么付费

| 层级 | 谁计费 | 备注 |
|------|--------|------|
| cnb 包 | cnb | 无托管计量。状态是本地 SQLite 和文件。 |
| Claude Code 引擎 | Anthropic | 取决于 Claude Code 套餐、API 设置或组织账单。 |
| Codex 引擎 | OpenAI | 取决于 ChatGPT 套餐、Codex 包含的用量、额外积分或 API key 账单。 |
| 本地基础设施 | 你自己 | tmux、SQLite、本地磁盘、CPU 和网络。 |
| 外部服务 | 各自的提供商 | GitHub、CI、云运行器、SaaS API 或 agent 调用的任何工具。 |

cnb 的核心主张是：协调是廉价的，因为消息、任务、状态和所有权都存在于 shell 命令、SQLite、tmux 和文件中。底层的模型调用仍然是真实的用量。

## 成本模型

```text
total usage =
  sum(model usage from active tongxue)
  + model usage from the terminal supervisor tongxue
  + optional cloud/code-review/automation usage
  + small LLM-visible coordination overhead
```

团队规模很重要。六个活跃的同学在同时编码时，大约会消耗六倍的模型容量。cnb 通过避免每个 agent 阅读其他所有 agent 完整对话记录的模式来减少浪费。

## 哪些操作不消耗模型

以下操作是本地的，本身不会产生模型调用：

- `cnb board --as <name> inbox`
- `send`、`ack`、`status`、`task`、`pending`、`own` 和 `view`
- 调度器健康检查
- SQLite 读写
- tmux 进程检查
- issue 文件和存储在磁盘上的本地报告

如果同学后续读取或总结这些内容，它们仍可能成为模型输入。

## 成本控制

- 在所有权边界清晰之前，保持团队规模较小。
- 优先使用 board 命令，而不是让一个同学转发所有消息。
- 避免向每个同学广播长上下文。
- 使用任务文件、issue 文件和所有权地图作为持久上下文。
- 对低风险维护工作使用成本较低的模型。
- 停止空闲的同学，而不是让他们在循环中运行。
- 在大规模运行前后检查提供商的用量仪表板。

## 来源链接

提供商的定价和套餐限制会变动。请以这些页面为准：

- OpenAI Codex 定价: <https://developers.openai.com/codex/pricing>
- OpenAI Codex 速度: <https://developers.openai.com/codex/speed>
- OpenAI Codex 积分帮助: <https://help.openai.com/en/articles/12642688-using-credits-for-flexible-usage-in-chatgpt-freegopluspro>
- Anthropic Claude Code 成本: <https://docs.anthropic.com/en/docs/claude-code/costs>
