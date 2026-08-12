# CLI specification

## Commands

| Command | Description |
| --- | --- |
| `aurora build` | Run collect → probe → render and write `dist/` |
| `aurora probe <service>` | Run checks for one service and print the results |
| `aurora validate` | Validate `services/*.yml` against the schema |

## `aurora build`

| Flag | Default | Description |
| --- | --- | --- |
| `--out <dir>` | `dist` | Output directory |
| `--concurrency <n>` | `8` | Max concurrent probes |
| `--timeout <ms>` | `5000` | Per-check timeout |

Exit code is `0` when all services are healthy, `1` when any service is degraded, and `2` on configuration errors.

## Service definition

```yaml
name: api
url: https://api.example.com
checks:
  - type: http
    path: /healthz
    expect: 200
  - type: dns
    record: A
```
