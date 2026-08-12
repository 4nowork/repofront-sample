# Aurora

Aurora is a lightweight status page generator for small teams. It reads service definitions from a Git repository and publishes a static status page — no server to run, no dashboard to babysit.

## Project layout

| Path | Contents |
| --- | --- |
| [docs/architecture.md](docs/architecture.md) | How the generator works |
| [docs/spec.md](docs/spec.md) | CLI specification |
| [docs/release-plan.md](docs/release-plan.md) | Milestones and scope |
| [Tasklist.md](Tasklist.md) | Task list (open it on Repofront to see the dashboard) |

## Status

Aurora is under active development, targeting a first release at the end of M2. Progress is tracked in [Tasklist.md](Tasklist.md).

## Development

```sh
npm install
npm test
npm run build
```

Generated pages land in `dist/`.
