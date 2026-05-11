# 项目发现
[English](Project-Discovery)

`cnb projects scan` 扫描一台 Mac 上所有的 cnb 项目。主管同学用它来了解机器上有哪些项目、什么状态。

## 命令

```bash
cnb projects scan                        # 默认扫描
cnb projects scan --max-depth 5          # 限制遍历深度
cnb projects scan --root ~/Desktop --root ~/Projects   # 指定扫描目录
cnb projects scan --mode marker          # 扫描标记目录（含未完全初始化的）
cnb projects scan --json                 # 机器可读输出
cnb projects scan --max-depth 5 --register  # 扫描并注册到全局项目列表
```

## 扫描模式

| 模式 | 找什么 |
|------|--------|
| `board` | 默认。有 `.cnb/board.db` 或旧版 `.claudes/board.db` 的项目 |
| `marker` | 有 `.cnb/` 或 `.claudes/` 目录的，哪怕没有 board.db |

`--mode marker` 用于迁移审计。仅有标记目录的不算活跃项目。

## 常用选项

- `--root PATH` -- 可重复，指定扫描起点
- `CNB_SCAN_ROOTS` -- 环境变量，覆盖默认根目录
- `--max-depth N` -- 每个根目录的最大遍历深度
- `--no-legacy` -- 忽略 `.claudes/board.db`
- `--register` -- 把发现的项目写入 `~/.cnb/projects.json`（不会自动清理过期条目）
- `--json` -- JSON 输出

## 每个项目报告什么

- 项目路径和配置目录
- tmux 会话（已配置的和正在运行的）
- 看板数据：会话数、任务数、未读消息、最新消息
- Git 信息：分支、最新 commit、脏文件数

扫描器会跳过 `.git`、`.venv`、`node_modules`、构建产物、媒体和缓存目录。
