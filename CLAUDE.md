# argus-tube

YouTube-style video platform. Creators upload videos; viewers watch, like, comment and subscribe. It was imported from a base project with another name; Phase 0 renames what's left of it, and new code, resources and docs always use `argus-tube`.

The architecture is a **hybrid**: Cloudflare runs the edge (React SPA, the Hono Worker as an edge gateway, rate limiting, Turnstile, KV cache, CDN, R2 for processed media), and the application core runs on AWS in `sa-east-1`, São Paulo (Rust API, Postgres, jobs, the ffmpeg / libvips media-worker, S3 originals). Our own media pipeline replaces Cloudflare Stream in Phase 5, before the beta; Stream is never ported to the core ([ADR 0007](docs/adr/0007-drop-stream-before-beta.md)).

The plan of record is [docs/Roadmap.md](docs/Roadmap.md), with its decisions in [docs/adr/](docs/adr/). Read it before designing anything new; if a change conflicts with it, update the roadmap in the same change or ask first.

Task progress is tracked in [docs/TODO.md](docs/TODO.md). Before starting work, pick the next open item there; when an item is done, tick it in the same change.

## Status

Phases 1–4 (MVP on Cloudflare) are done on stage. **Phase 0 (rename to argus-tube) is next**, then Phase 5 (core extraction to Rust + Postgres on AWS, plus our own media pipeline replacing Stream; the old Phase 7 is folded into it); the public beta (Phase 6) waits for it. Until the Phase 5 cutover, the current Worker (D1, Queues, Durable Object, Stream) keeps running and its guide ([apps/web/src/worker/CLAUDE.md](apps/web/src/worker/CLAUDE.md)) still describes that code. [docs/TODO.md](docs/TODO.md) has the live state. Keep to the layout below; don't invent an alternative structure.

## Layout (pnpm workspace + Cargo workspace)

```
apps/web/            # Cloudflare: one Worker serving the React SPA + Hono API under /api
  src/client/        # React + Vite SPA          → see apps/web/src/client/CLAUDE.md
  src/worker/        # Hono (today: full API, queue consumer, DO; after Phase 5: edge gateway) → see apps/web/src/worker/CLAUDE.md
  migrations/        # D1 migrations, removed at the Phase 5 cutover
  e2e/               # Playwright E2E of the core journey (pnpm test:e2e)
apps/core/           # Phase 5: Rust core (actix-web + sqlx), API + jobs + scheduled tasks, sqlx migrations
apps/media-worker/   # Phase 5.4: Rust ffmpeg / libvips worker (ECS Fargate)
crates/common/       # Phase 5.4: code shared by core and media-worker
packages/shared/     # Zod schemas + DTO types + shared test vectors → see packages/shared/CLAUDE.md
packages/core-client/ # Phase 5: types generated from the core's OpenAPI spec, used by the Worker
infra/               # Phase 5: Terraform for AWS only (bootstrap, modules, envs/{stage,production})
compose.yaml         # Phase 5: local core, media-worker, Postgres, MinIO
.github/workflows/   # CI/CD
```

## Stack at a glance

- **Edge:** TypeScript (strict) · React + Vite + `@cloudflare/vite-plugin` · TanStack Router + Query · Tailwind + shadcn/ui · Hono on Workers · Zod · KV, R2, Workers Rate Limiting, Turnstile · Stream (until the Phase 5 cutover only; don't build on it).
- **Core:** Rust · actix-web · sqlx (PostgreSQL 16 on RDS) · `config` + `secrecy` · `tracing` · utoipa (OpenAPI) · Argon2id · Postgres job queue · S3 API (`aws-sdk-s3`) · ffmpeg / libvips (media-worker) · ECS Fargate in `sa-east-1`, Cloudflare Tunnel.
- **Infrastructure:** AWS through Terraform (`infra/`). Cloudflare through its current tools (`wrangler.jsonc`, `apps/web/scripts/setup-cloudflare.sh`, documented dashboard steps), never through Terraform.
- **Across both:** Sentry · Vitest (`@cloudflare/vitest-plugin`), `cargo test` (`spawn_app`, `wiremock`), Playwright · GitHub Actions + Wrangler + ECR/ECS.

## Project-wide rules

- **One edge, one domain, no CORS.** The SPA and `/api` are served by one Worker. The core has no public ingress: only the Worker reaches it, through Cloudflare Tunnel, with a signed `X-Edge-Signature`. Don't add another public origin.
- **Edge vs core.** The Worker handles validation, rate limits, Turnstile, KV cache and routing only. Business logic, data and invariants live in the core. After the cutover, the Worker has no D1, Queue or Durable Object bindings.
- **Cloud-agnostic core.** Application code uses only containers, Postgres, the S3 API and env vars. No AWS-only services (SQS, Lambda, DynamoDB, …) in application code; AWS specifics stay in `infra/`.
- **Video bytes never pass through the Worker or the core API.** Uploads go browser → S3 (presigned multipart), and playback comes from R2 via `media.<domain>` (hls.js). The current Worker still uses Stream (tus upload, iframe player) until 5.4 replaces it. Processed media is written by the media-worker straight to R2.
- **Typed contracts.**
  - The SPA calls the API only through the typed Hono RPC client (`hc<AppType>`): no hand-written fetch calls and no codegen on that side.
  - The Worker calls the core only through `packages/core-client`, generated from the core's OpenAPI spec. This is the one place codegen is allowed, and the generated files are committed and checked in CI ([ADR 0003](docs/adr/0003-edge-core-openapi-contract.md)).
- **Validation in two places.** Zod schemas live once in `packages/shared`; the Hono validators and the React forms both use them. The core enforces the same rules with domain types, and both sides run `packages/shared/fixtures/` test vectors.
- **Public listings filter.** Home, channel, subscriptions feed and search always filter `visibility = 'public' AND status = 'ready'` (and not taken down).
- **No PII in logs, metrics or Sentry:** user id only, never email or free text.
  - The JS SDKs set `dataCollection` with user info, cookies, bodies and query strings off, and scrub what's left in `beforeSend` / `beforeSendSpan` (`packages/shared/src/sentry-scrub.ts`).
  - The Rust SDK runs with `send_default_pii: false` and a `before_send` scrubber tested against the same vectors.
- **Secrets.**
  - Edge: `wrangler secret put`.
  - Core: AWS Secrets Manager, injected as env vars.
  - CI: `SENTRY_AUTH_TOKEN`, AWS deploy role.
  - Never commit secrets or put them in `wrangler.jsonc` `vars` or the `configuration/*.yaml` files.
- **MVP scope.** Live streaming, playlists, notifications, recommendations, private/signed videos, monetization and comment replies are post-MVP; don't build them unless asked.

## Commands

```sh
pnpm install
pnpm dev                 # vite dev (runs the Worker inside Vite)
pnpm typecheck && pnpm lint && pnpm test                  # Vitest, Worker tests in the Workers runtime
pnpm test:e2e            # Playwright journey; local dev by default, E2E_BASE_URL=<stage> for stage
pnpm --filter web exec wrangler types                     # regenerate Env after binding changes
pnpm --filter web db:setup:local                          # local D1: apply migrations + seed (until the cutover)
```

The core's commands (`docker compose up`, `cargo test`, `cargo sqlx prepare`, `pnpm gen:core-client`) are added here as Phase 5.1 lands them.

## Environments and deploy

- **Local first.** Develop and test on the developer's machine: the Worker through `vite dev` / Miniflare (KV, R2, rate limits), and from Phase 5 the core, Postgres and MinIO through `docker compose`, seeded with local data. Every new feature must run and pass its tests locally.
- **Remote services in local dev.**
  - Only services that can't run locally point at their `stage` resource: Turnstile when testing a real challenge, and Stream for the current Worker until 5.4. The media pipeline runs fully locally (MinIO as S3 and R2, ffmpeg in the media-worker container). Never point local dev at `production`.
  - Stream webhooks never reach local dev; replay recorded payloads instead (current Worker only).
  - [docs/LocalDevelopment.md](docs/LocalDevelopment.md) lists these remote services and how to set them up. Update it when that changes.
- **Stage and production** are separate environments: each has its own Worker env (KV, R2, rate limits) and its own AWS stack (RDS, S3, ECS, tunnel). Until 5.4 the current Worker's envs share one Stream library and its single webhook, routed by `meta.env`; Stream is removed at the cutover.
- **CI:**
  - Every PR runs typecheck, lint and tests for TypeScript and Rust. There are no per-PR previews: `stage` is where changes are tried before production.
  - Push to `dev` deploys `stage`, and push to `main` deploys `production`.
  - Today the deploy is `wrangler d1 migrations apply --remote` then `wrangler deploy`.
  - From Phase 5 the order is: core and media-worker images → ECR, `core migrate` task, ECS rollouts, then `wrangler deploy`, plus a Sentry release and source map upload. The core must stay compatible with the previous Worker.

## Done means

Typecheck, lint and tests pass (Rust: `cargo fmt --check`, `clippy -D warnings`, `cargo test`, `cargo sqlx prepare --check`). Any binding change has been followed by `wrangler types`, and any core API change by `pnpm gen:core-client`. When a phase exit criterion in the roadmap is met, tick it there.
