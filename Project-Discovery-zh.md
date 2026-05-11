# 项目发现

[English](Project-Discovery)

`cnb projects scan` 审计一台 Mac 上的真实 cnb 项目。这是终端主管同学在报告项目状态前使用的机器级视图。

## 命令

```bash
cnb projects scan
cnb projects scan --max-depth 5
cnb projects scan --root "$HOME/Desktop/Toolbase_Skills" --root "$HOME/Desktop"
cnb projects scan --mode marker
cnb projects scan --json
cnb projects scan --max-depth 5 --register
```

## 扫描模式

| 模式 | 含义 |
|------|------|
| `board` | 默认模式；报告含有 `.cnb/board.db` 或旧版 `.claudes/board.db` 的项目 |
| `marker` | 审计 `.cnb/` 和 `.claudes/` 标记目录，即使 `board.db` 不存在 |

使用 `--mode marker` 进行迁移或部分初始化审计。不要将仅有标记目录的条目视为活跃项目。

## 选项

- `--root PATH` 可重复使用。
- `CNB_SCAN_ROOTS` 可覆盖默认根目录。
- `--max-depth N` 限制从每个根目录的遍历深度。
- `--no-legacy` 忽略 `.claudes/board.db`。
- `--register` 刷新 `~/.cnb/projects.json` 中已发现的有看板支持的项目。
- `--json` 输出机器可读格式。

`--register` 不会删除过期条目。清理前请先检查扫描输出。

## 输出

每个发现的项目包含：

- 项目路径和配置目录
- 该项目前缀下已配置和正在运行的 tmux 会话
- 会话、任务、未读收件箱条目和最新消息的看板计数
- Git 分支、最新提交摘要和脏文件数（如可用）

扫描器有意设定边界，会跳过 `.git`、`.venv`、`node_modules`、构建产物、媒体文件夹和缓存等重型目录。
