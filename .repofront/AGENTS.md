# Repofront agent guide (.repofront)

This file tells AI coding agents (and humans) how to customize the way this repository is displayed on [Repofront](https://repofront.4nowork.com), a web app that makes GitHub repositories — especially Markdown — easy to read on desktop and mobile.

Everything lives under `.repofront/` in the repository root:

- `.repofront/config.json` — chooses which viewer renders which files
- custom viewer HTML files — single, self-contained HTML files that render a file or the file tree

Without any of these, Repofront falls back to its built-in viewers (formatted Markdown, plain text, built-in file tree). Customization is optional.

## config.json

```json
{
  "fileViewers": [
    { "match": "^dashboards/.*\\.json$", "viewer": ".repofront/dashboard.html" }
  ],
  "treeViewer": ".repofront/tree.html"
}
```

- `fileViewers[].match`: a regular expression tested against the file path relative to the repository root. Rules are evaluated top to bottom; the first match wins.
- `fileViewers[].viewer`: root-relative path of a custom file viewer HTML.
- `treeViewer`: root-relative path of a custom tree viewer HTML (replaces the sidebar tree).
- If no rule matches, if the config is missing or invalid, or if the viewer HTML cannot be fetched, the built-in viewer is used.
- Config changes take effect when the repository is re-selected (or the page is reloaded).

## Custom viewers (protocol v1)

A custom viewer is one HTML file executed in a sandboxed iframe (`allow-scripts`). JavaScript runs freely, but the viewer can never touch the Repofront session or stored tokens; all communication with Repofront happens via `postMessage`.

Constraints inherited from the page CSP:

- Inline scripts, inline CSS, `data:` fonts, `fetch` to external hosts, and external images are allowed.
- **Loading external files (`<script src>` / `<link rel="stylesheet">`) and `eval` are blocked.** Bundle any library or stylesheet into the HTML itself.

The iframe fills its whole pane (main area for file viewers, sidebar for tree viewers). Padding, scrolling, and showing the file path are the viewer's responsibility. Render at 100% width/height; Repofront handles resizing.

If you use a transparent background to inherit Repofront's background color, set `color-scheme` according to `userConfig.theme`; otherwise the iframe stays opaque white.

### Messages

viewer → Repofront:

- `{ type: "ready" }` — send when ready to receive messages.
- `{ type: "open", path }` — ask Repofront to display the file at `path` (root-relative).
- `{ type: "read", id, path }` — read a file in the same repository (other repositories are not accessible). `id` is any value and is echoed back.

Repofront → viewer:

- `{ type: "init", context }` — sent after `ready`. The same message is re-sent on theme changes and content updates, so re-render every time you receive it.
- `{ type: "readResult", id, content }` — successful read. `content` is the raw file content.
- `{ type: "readResult", id, error }` — failed read (e.g. missing path). `error` is a message string.

### context

File viewer:

| field | value |
| --- | --- |
| `file.path` | file path relative to the repository root |
| `file.content` | file content (GitHub raw response as-is) |
| `userConfig.theme` | `"light"` or `"dark"` |

Tree viewer: `{ entries, selected, userConfig }`

- `entries`: all files as `[{ path, type }]` where `type` is `"blob"` or `"tree"`.
- `selected`: root-relative path of the file being shown (or `null`). `init` is re-sent whenever the selection changes.
- Use `open` to open a file. `read` is also available.

### Minimal example

```html
<script>
  addEventListener("message", (e) => {
    if (e.data?.type !== "init") return;
    document.body.textContent = e.data.context.file.content;
  });
  parent.postMessage({ type: "ready" }, "*");
</script>
```

Read helper:

```html
<script>
  const read = (path, id = crypto.randomUUID()) => new Promise((resolve, reject) => {
    const onMsg = (e) => {
      if (e.data?.type !== "readResult" || e.data.id !== id) return;
      removeEventListener("message", onMsg);
      e.data.error ? reject(new Error(e.data.error)) : resolve(e.data.content);
    };
    addEventListener("message", onMsg);
    parent.postMessage({ type: "read", id, path }, "*");
  });
</script>
```

### Notes

- Viewers are recreated when the user switches files; state does not carry over.
- Keep each viewer a single self-contained `.html` under `.repofront/`.
- To verify changes, re-select the repository (or reload) in Repofront.
