# vidflare

A YouTube-style video platform: creators upload videos; viewers watch, like, comment, subscribe and search. Today one Cloudflare Worker serves the React app and the Hono API, and Cloudflare Stream handles every video byte. It is moving to a hybrid architecture: Cloudflare at the edge (SPA, Hono gateway, rate limits, cache, CDN, R2) and a Rust + Postgres core on AWS with its own ffmpeg media pipeline, which replaces Stream before the public beta. See the [Roadmap](docs/Roadmap.md).

## Docs

- [Local development](docs/LocalDevelopment.md): run it on your machine, run the tests (Vitest and the Playwright journey)
- [Cloudflare setup](docs/CloudflareSetup.md): stage and production resources, secrets, deploys
- [Sentry setup](docs/SentrySetup.md): errors, traces, metrics, alerts and dashboards
- [Moderation](docs/Moderation.md): reports and the manual takedown runbook
- [Roadmap](docs/Roadmap.md) (the plan of record), [ADRs](docs/adr/) (architecture decisions) and [TODO](docs/TODO.md) (progress)

## Quick start

```sh
pnpm install
cp apps/web/.dev.vars.example apps/web/.dev.vars   # then fill it in, see Local development
pnpm --filter web db:setup:local
pnpm dev
```
