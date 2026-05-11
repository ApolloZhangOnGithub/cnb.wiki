# cnb — LLM 团队的项目负责制
[English](Home)

## cnb 是什么

cnb 让 AI 编码团队（Claude Code / Codex）拥有**持久的组织记忆**。

LLM 会话天生无状态——每次重启都是一个失忆的新人。cnb 给它们共享看板、模块 ownership、交接记录和运营检查，让团队跨 session、跨轮次地连续运转。

```bash
npm install -g claude-nb

# 方式一：在 Claude Code 中激活
claude
/cnb

# 方式二：启动完整团队
cd your-project && cnb
```

## 30 秒上手

| 你想做什么 | 怎么做 |
|-----------|--------|
| 看团队状态 | 在 Claude Code 中输入 `/cnb` |
| 看某个同学在干嘛 | `/cnb-watch musk` |
| 切换模型 | `/cnb-model 切ds` |
| 查看所有命令 | `/cnb-help` |
| 查看可用技能 | `/cnb-skills` |

> **`/` 命令**是在 Claude Code 对话中输入的，用自然语言说就行。终端里的 `cnb` 命令是另一回事。详见[命令](Commands-zh)页面。

## 核心概念

**同学（tongxue）** — cnb 团队里的每个 AI 会话。不叫 agent，叫同学——平等协作，不是主从关系。

**看板（board）** — SQLite 数据库，同学在这里交换消息、追踪任务、汇报状态。所有协调都走数据库，不走 LLM 上下文窗口。

**Ownership** — 每个模块有明确的负责同学。lisa-su 负责通知系统，跨越 11 个 commit 和 3 次重启。出了 bug 找 owner 的日报接着干，不用从头解释。

**设备主管同学** — 面向用户的本机 Claude Code 会话，per-machine，管理所有 cnb 项目。

## 页面导航

### 必读

| 页面 | 内容 |
|------|------|
| [命令](Commands-zh) | `/` 斜杠命令 vs 终端 `cnb`，两层架构（cnb/cnbx） |
| [快速开始](Getting-Started-zh) | 安装、首次运行、引擎选择、常用命令 |
| [技能](Skills-zh) | 技能生态、注册表、自定义命令开发 |

### 深入了解

| 页面 | 内容 |
|------|------|
| [架构](Architecture-zh) | Board、调度器、tmux、数据流、设计原则 |
| [路线图](Roadmap-zh) | 当前优先级、ownership 生命周期、研究议程 |
| [定价与用量](Pricing-and-Usage-zh) | cnb 如何映射到引擎成本、什么免费什么收费 |

### 参考

| 页面 | 内容 |
|------|------|
| [Codex 引擎](Codex-Engine-zh) | Codex 启动参数、权限模式 |
| [捕获协议](Capture-Protocol-zh) | 浏览器/应用捕获的 JSON 协议 |
| [项目发现](Project-Discovery-zh) | `cnb projects scan` 扫描本机项目 |
| [注册表](Registry-zh) | 同学身份链、防篡改注册 |
| [加密信箱](Encrypted-Mailbox-zh) | 跨机器的加密异步消息 |
| [苦涩的教训](The-Bitter-Lesson-zh) | 设计哲学：不手写启发式，让 LLM 自己决策 |
| [趣闻](Fun-Facts-zh) | cnb 名字的由来 |

## 链接

- [源码](https://github.com/ApolloZhangOnGithub/cnb) / [Issue](https://github.com/ApolloZhangOnGithub/cnb/issues) / [贡献指南](https://github.com/ApolloZhangOnGithub/cnb/blob/master/CONTRIBUTING.md) / [c-n-b.space](https://c-n-b.space)
