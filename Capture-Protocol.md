# Capture Protocol

[中文版](Capture-Protocol-zh)

cnb accepts user-authorized browser and app captures through a small JSON protocol. Browser collectors live outside cnb. cnb receives payloads, writes local artifacts, redacts common secrets, and can notify a project board.

## Boundary

cnb owns:

- `cnb capture ingest/list/show`
- `.cnb/captures/<capture-id>/`
- `~/.cnb/captures/<capture-id>/` for global captures
- redaction, indexing, and board notification

Sidecar collectors own:

- Safari, Chrome, Arc, or app-specific permissions
- extension UI and user gestures
- native messaging or local transport
- browser signing and installation

## Modes

| Mode | Use |
|------|-----|
| `selection` | user-selected text only |
| `article` | extracted article or main content |
| `page` | visible page text and useful links |
| `snapshot` | text plus sanitized HTML and optional image |
| `visual-only` | image-first capture when DOM text is not useful |
| `redacted` | collector already performed explicit redaction |

Keep `selection` and `page` semantics narrow. Add a new mode for a new boundary case instead of changing an existing mode.

## Minimal Payload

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

Optional fields include `article_text`, `page_text`, `visible_text`, `html`, `sanitized_html`, `links`, `screenshot_base64`, `visible_png_base64`, and `notes`.

Collectors must not send cookies, localStorage, sessionStorage, password fields, or raw authentication tokens by default.

## CLI

```bash
cnb capture ingest --project /path/to/project --mode selection --source safari-web-extension < payload.json
cnb capture ingest --global --mode page --source safari-web-extension < payload.json
cnb capture list --project /path/to/project
cnb capture list --global
cnb capture show --project /path/to/project <capture-id>
```

`ingest` notifies `lead` by default when the target project has a board. Use `--no-notify` for tests, archival imports, or privacy-sensitive local saves.

Use `--global` when a browser collector has no project context. Global captures are stored under `~/.cnb/captures` and are not routed to a project board unless another tool does that later.

## Artifacts

Each capture is written as:

```text
.cnb/captures/<capture-id>/
  manifest.json
  payload.redacted.json
  content.md
  page.sanitized.html
  visible.png
```

Only `manifest.json`, `payload.redacted.json`, and `content.md` are always present. HTML and image artifacts are optional.
