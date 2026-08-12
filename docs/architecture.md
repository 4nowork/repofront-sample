# Architecture

Aurora is a pipeline of three stages. Each stage is a pure function over the repository contents, so the whole build is reproducible from a checkout.

## Stages

| Stage | Input | Output |
| --- | --- | --- |
| collect | `services/*.yml` | normalized service list |
| probe | service list | check results (HTTP, TCP, DNS) |
| render | check results + templates | static HTML under `dist/` |

## Design notes

- **No runtime.** The output is static HTML; scheduling is left to CI. A cron-triggered workflow rebuilds the page every five minutes.
- **Checks are declarative.** A service declares its checks; probe strategies are resolved by type at build time.
- **History is Git.** Past results are committed back to the repository, so the status history is browsable as plain files.

## Failure handling

A probe failure marks the service as degraded and keeps the last successful result next to the failure, so the page always shows both the current and the last-known-good state.
