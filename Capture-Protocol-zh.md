# 捕获协议
[English](Capture-Protocol)

捕获就是把浏览器或应用里看到的内容保存到 cnb 里，让 AI 同学可以引用。比如你在 Safari 看到一篇技术文章，选中关键段落，一键发给项目看板，同学就能直接读到。

## 边界划分

cnb 只管接收和存储：

- `cnb capture ingest/list/show` 命令
- 项目级存储 `.cnb/captures/<capture-id>/`
- 全局存储 `~/.cnb/captures/<capture-id>/`
- 脱敏、索引、看板通知

浏览器采集器（扩展等）负责另一半：

- 浏览器权限获取（Safari / Chrome / Arc）
- 扩展 UI 和用户交互
- 原生消息传递和本地传输
- 签名和安装

## 捕获模式

| 模式 | 用途 |
|------|------|
| `selection` | 用户选中的文本 |
| `article` | 提取的文章正文 |
| `page` | 整个页面的可见文本和链接 |
| `snapshot` | 文本 + 净化 HTML + 可选图片 |
| `visual-only` | DOM 文本没用的情况下，以截图为主 |
| `redacted` | 采集器已预先脱敏 |

`selection` 和 `page` 的语义要严格保持。碰到新场景就加新模式，别改老的。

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

可选字段：`article_text`、`page_text`、`visible_text`、`html`、`sanitized_html`、`links`、`screenshot_base64`、`visible_png_base64`、`notes`。

采集器默认**禁止**发送 cookies、localStorage、sessionStorage、密码字段和原始认证令牌。

## CLI 命令

```bash
# 摄入捕获
cnb capture ingest --project /path/to/project --mode selection --source safari-web-extension < payload.json
cnb capture ingest --global --mode page --source safari-web-extension < payload.json

# 查看捕获
cnb capture list --project /path/to/project
cnb capture list --global
cnb capture show --project /path/to/project <capture-id>
```

`ingest` 默认会通知项目看板的 `lead`。测试或隐私敏感场景加 `--no-notify` 跳过。

没有项目上下文时用 `--global`，捕获存到 `~/.cnb/captures`，不会自动路由到任何项目。

## 产物结构

```text
.cnb/captures/<capture-id>/
  manifest.json
  payload.redacted.json
  content.md
  page.sanitized.html    # 可选
  visible.png            # 可选
```

必有的三个文件：`manifest.json`、`payload.redacted.json`、`content.md`。HTML 和图片看模式决定。
