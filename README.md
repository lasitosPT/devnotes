# devnotes

> Practical how-to guides and notes for developers — distilled from building real projects.

[![CI](https://github.com/lasitosPT/devnotes/actions/workflows/ci.yml/badge.svg)](https://github.com/lasitosPT/devnotes/actions/workflows/ci.yml)
![License: MIT](https://img.shields.io/badge/license-MIT-green)

These are field notes from shipping production-grade projects — the non-obvious bits that are hard to
find when you need them. Each guide is a focused, copy-pasteable how-to, not a wall of theory.

## Guides

### Web & full-stack

- [Real-time updates with SSE + Postgres LISTEN/NOTIFY](guides/realtime-sse-postgres-listen-notify.md) — push updates to the browser without Redis or a WebSocket server.
- [Prisma 7: the new client generator and driver adapters](guides/prisma-7-driver-adapters.md) — what changed, the client singleton, and the migration gotchas.

### TypeScript

- [A type-safe state machine (invalid events are compile errors)](guides/typescript-inferred-state-machine.md) — inferring state and event unions from a plain config.
- [Publishing a dual ESM + CJS + types library with tsup](guides/publishing-ts-library-tsup.md) — config, the exports map, and the TypeScript-6 `dts` gotcha.

### AI

- [Schema-validated JSON from the Claude API](guides/claude-api-structured-outputs.md) — structured outputs with `messages.parse` + Zod, done right.

### Go

- [Concurrent HTTP load testing: the worker-pool pattern](guides/go-load-testing-worker-pool.md) — goroutine pools, context cancellation, and latency percentiles.

## Where these come from

Distilled from real projects: [Pulse](https://github.com/lasitosPT/pulse) (monitoring SaaS),
[statelet](https://github.com/lasitosPT/statelet) (TypeScript library),
[critique](https://github.com/lasitosPT/critique) (AI code-review tool), and
[volley](https://github.com/lasitosPT/volley) (Go load tester).

## License

[MIT](LICENSE) — use, adapt, and share freely.
