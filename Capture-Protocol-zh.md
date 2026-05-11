# 捕获协议

[English](Capture-Protocol)

cnb 通过一个小型 JSON 协议接收用户授权的浏览器和应用捕获。浏览器采集器位于 cnb 之外。cnb 负责接收载荷、写入本地产物、脱敏常见秘密信息，并可通知项目看板。

## 边界

cnb 负责：

- `cnb capture ingest/list/show`
- `.cnb/captures/<capture-id>/`
- `~/.cnb/captures/<capture-id>/`（全局捕获）
- 脱敏、索引和看板通知

伴生采集器负责：

- Safari、Chrome、Arc 或特定应用的权限
- 扩展 UI 和用户交互手势
- 原生消息传递或本地传输
- 浏览器签名和安装

## 模式

| 模式 | 用途 |
|------|------|
| `selection` | 仅用户选中的文本 |
| `article` | 提取的文章或主要内容 |
| `page` | 可见页面文本和有用链接 |
| `snapshot` | 文本加净化后的 HTML 和可选图片 |
| `visual-only` | DOM 文本无用时以图片为主的捕获 |
| `redacted` | 采集器已执行显式脱敏 |

保持 `selection` 和 `page` 语义精确。遇到新的边界情况时添加新模式，而不是修改现有模式。

## 最小载荷

```json
{
  "source": "safari-web-extension",
  "mode": "selection",
  "title": "Example",
  "url": "https://example.com",
  "selection_text": "selected text",
  "captured_at": "2026-05-10T06:30:00Z",
  "metadata": {
    "browser": "Safari"
  }
}
```

可选字段包括 `article_text`、`page_text`、`visible_text`、`html`、`sanitized_html`、`links`、`screenshot_base64`、`visible_png_base64` 和 `notes`。

采集器默认不得发送 cookies、localStorage、sessionStorage、密码字段或原始认证令牌。

## CLI

```bash
cnb capture ingest --project /path/to/project --mode selection --source safari-web-extension < payload.json
cnb capture ingest --global --mode page --source safari-web-extension < payload.json
cnb capture list --project /path/to/project
cnb capture list --global
cnb capture show --project /path/to/project <capture-id>
```

当目标项目有看板时，`ingest` 默认通知 `lead`。测试、归档导入或隐私敏感的本地保存请使用 `--no-notify`。

当浏览器采集器没有项目上下文时使用 `--global`。全局捕获存储在 `~/.cnb/captures` 下，除非其他工具后续处理，否则不会路由到项目看板。

## 产物

每个捕获的写入结构如下：

```text
.cnb/captures/<capture-id>/
  manifest.json
  payload.redacted.json
  content.md
  page.sanitized.html
  visible.png
```

只有 `manifest.json`、`payload.redacted.json` 和 `content.md` 始终存在。HTML 和图片产物为可选。
