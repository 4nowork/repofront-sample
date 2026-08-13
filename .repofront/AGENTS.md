# Repofront agent guide (.repofront)

This repository can be viewed on [Repofront](https://repofront.com), a web application that displays GitHub repositories in a readable form.

Repofront renders each file with a *viewer*. Without configuration it uses the built-in viewers. Adding a `.repofront/` directory replaces them with viewers written for this repository:

- `.repofront/config.json` — defines which viewer displays which files
- custom viewer HTML files — self-contained HTML that renders a file or the file list, runs in a sandboxed iframe, and communicates through `window.postMessage`

## Read the specification before writing a viewer

The specification changes with the product, so **retrieve it rather than relying on memory**. These URLs return raw Markdown.

| Document | URL |
| --- | --- |
| System overview | https://repofront.com/docs/references/overview.en.md |
| config.json | https://repofront.com/docs/references/config.en.md |
| FileViewer | https://repofront.com/docs/references/file-viewer.en.md |
| TreeViewer | https://repofront.com/docs/references/tree-viewer.en.md |

Start with the system overview, then read config.json and the page for the viewer you are building.
