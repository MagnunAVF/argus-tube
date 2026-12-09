# TODO

Task tracker for the MVP, derived from [Roadmap.md](Roadmap.md). Tick items as they land; when a phase's exit criterion is met, tick it here and in the roadmap.

## Phase 0: Rename to argus-tube (next)

The project was imported from a base project named vidflare. Rename everything before Phase 5, while nothing is public: Cloudflare can't rename D1 databases, R2 buckets or Workers, so those are recreated, and stage data is reset. D1 and the queues are recreated too, even though Phase 5 removes them, so config stays consistent and simple until then. Stream is left alone: no Stream resource is created, renamed or repointed, because 5.4 replaces it and 5.6 deletes it ([ADR 0007](adr/0007-drop-stream-before-beta.md)). Plan: [Roadmap.md](Roadmap.md).

**Code and repo**
- [ ] Root `package.json` name `argus-tube`; `@vidflare/shared` → `@argus-tube/shared` (`packages/shared/package.json`, `apps/web/package.json`, every import, `pnpm install` to refresh the lockfile)
- [ ] User-visible brand: `<title>` in `apps/web/index.html`, the header in `routes/__root.tsx`, any other UI text
- [ ] Test hosts `vidflare.app` / `vidflare.test` → `argus-tube.test` (`sentry-scrub.test.ts`, `sentry.test.ts`, worker test helpers)
- [ ] `wrangler.jsonc`: Worker `name` `argus-tube`, D1 `argus-tube-db[-<env>]`, R2 `argus-tube-media[-<env>]` (new ids filled in after the resources exist); `wrangler types`
- [ ] Scripts and CI: `apps/web/package.json` D1 scripts, `scripts/setup-cloudflare.sh`, `deploy-stage.yml`, `deploy-production.yml`
- [ ] Docs and agent guides: README, every `CLAUDE.md`, LocalDevelopment, CloudflareSetup, SentrySetup, Moderation, and the done items below
- [ ] Local state: delete `apps/web/.wrangler/state`, run `pnpm --filter web db:setup:local`

**Cloudflare resources (stage, then production)**
- [ ] Create `argus-tube-db-<env>` (D1) and `argus-tube-media-<env>` (R2) with `scripts/setup-cloudflare.sh`; apply D1 migrations; put the ids in `wrangler.jsonc` (KV namespaces, queues and rate-limit namespaces carry no project name and stay)
- [ ] Deploy Workers `argus-tube-stage` and `argus-tube-production`; set every secret on them again (secrets don't carry over to a new Worker name; the existing `STREAM_*` values are copied as they are, only because `wrangler deploy` requires them); move routes / custom domains
- [ ] Smoke test stage (sign up, log in, home feed, channel page, settings; uploads are out of scope until 5.4), then delete the old Workers, D1 databases and R2 buckets
- [ ] Rename the Turnstile widgets and allowed hostnames if they carry the old name

**Sentry**
- [ ] Rename the Sentry project to `argus-tube`; update the `SENTRY_PROJECT` GitHub variable; new org token `argus-tube-ci` in `SENTRY_AUTH_TOKEN`, old one revoked

**Exit criteria**
- [ ] A case-insensitive `git grep` for the old name finds only the history note at the top of the roadmap
- [ ] `pnpm typecheck && pnpm lint && pnpm test` and the local E2E journey pass
- [ ] Stage runs as `argus-tube-stage` on the new resources; old resources deleted

## Phase 1: Foundation (weeks 1–2)

**Repo and tooling**
- [x] pnpm workspace with `apps/web` and `packages/shared`
- [x] Scaffold `apps/web` with `pnpm create cloudflare@latest web --framework=react`
- [x] Add `hono`, `drizzle-orm`, `drizzle-kit`, `zod`, `@hono/zod-validator`
- [x] `vite.config.ts` with `react()` + `cloudflare()` (`@cloudflare/vite-plugin`)
- [x] TypeScript strict, ESLint, Prettier; root `typecheck`, `lint`, `test` scripts
- [x] Tailwind CSS + shadcn/ui
- [x] TanStack Router (file-based) + TanStack Query
- [x] `packages/shared` set up as `@vidflare/shared` (Zod only)

**Local environment**
- [x] `vite dev` running the Worker with local D1, KV, R2, Queues and Durable Objects
- [x] `.dev.vars.example` committed; `.dev.vars` gitignored
- [x] Local D1 migrations + seed script (sample users, channels, videos)
- [x] Document which services point at `stage` locally (Stream, Turnstile) and how

**Cloudflare resources (`stage` and `production`)**
- [x] D1 `vidflare-db`, KV `CACHE`, R2 `vidflare-media`, Queue `stream-events`, per environment
- [x] `wrangler.jsonc` with all bindings, `nodejs_compat`, SPA assets config, `VideoStats` DO migration, `CF_VERSION_METADATA`, `ENVIRONMENT`
- [x] Enable Stream; API token with Stream:Edit
- [x] Secrets per environment: `STREAM_ACCOUNT_ID`, `STREAM_API_TOKEN`, `STREAM_WEBHOOK_SECRET`, `TURNSTILE_SECRET`, `AUTH_SECRET`, `SENTRY_DSN`
- [x] `wrangler types` generating `Env`

**Data model**
- [x] Drizzle schema: `users`, `sessions`, `channels`, `videos`, `likes`, `comments`, `subscriptions`
- [x] Indexes: home feed, channel videos, comments, `subscriptions (channel_id)`
- [x] Initial migration generated and applied locally

**API skeleton and auth**
- [x] Hono app under `/api` with chained routes and exported `AppType`
- [x] Middleware: request id + logger, JSON error handler, session loader, `requireUser`
- [x] Typed client `hc<AppType>` in `client/lib/api.ts`
- [x] Shared schemas for sign-up, login
- [x] `POST /api/auth/signup` (PBKDF2, user + channel + session in one `db.batch()`)
- [x] `POST /api/auth/login`, `POST /api/auth/logout`, `GET /api/me`
- [x] Session cookie: HttpOnly, Secure, SameSite=Lax
- [x] `/login` and `/signup` pages with `AuthForm`

**CI/CD**
- [x] GitHub Actions: typecheck + lint + tests on every PR
- [x] On push (`dev` → stage, `main` → production): `wrangler d1 migrations apply --remote` then `wrangler deploy`

**Sentry**
- [x] Worker: `@sentry/cloudflare`, `withSentry`, `sentryOptions(env)`, `captureException` in `onError`
- [x] React: `@sentry/react` init, `ErrorBoundary`, TanStack Router tracing, `tracePropagationTargets`
- [x] `setUser({ id })` on login, `setUser(null)` on logout
- [x] `@sentry/vite-plugin` source map upload in CI (`SENTRY_AUTH_TOKEN`), hidden source maps

**Exit criteria**
- [x] A user can sign up and log in on a stage URL
- [x] CI deploys stage on merge to `dev`
- [x] A test error and its trace show up in Sentry for stage

## Phase 2: Upload and watch (weeks 3–4)

**Upload**
- [x] `services/stream.ts`: direct creator upload, delete, status lookup
- [x] `POST /api/videos/uploads` (row in `uploading`, Stream URL with `maxDurationSeconds` + `meta: { env, videoId }`, Turnstile)
- [x] `POST /api/videos/:id/uploaded` (`processing` only `WHERE status = 'uploading'`)
- [x] `/upload` page: `UploadDropzone` with tus-js-client, progress bar, metadata form
- [x] Poll status until `ready` / `error`

**Webhook and queue**
- [x] `POST /api/webhooks/stream`: verify `Webhook-Signature` HMAC, route by `meta.env` (`production` → `EVENTS`, `stage` → `STAGE_EVENTS`, else warn + drop), return 200
- [x] `STAGE_EVENTS` producer on `stream-events-stage` in the production env only; `wrangler types`
- [x] Queue consumer: set `ready`/`error`, `duration_s`, `thumbnail_url`, `published_at`; idempotent; unknown `stream_uid` logged and acked
- [x] Point the account's Stream webhook URL at production; store the returned secret as production's `STREAM_WEBHOOK_SECRET`
- [x] Recorded webhook payloads as test fixtures

**Watch and feeds**
- [x] `GET /api/videos/:id` (video + channel + counts)
- [x] `/watch/$id` page with `StreamPlayer` (iframe, code-split)
- [x] `GET /api/videos?cursor=` home feed (public + ready, cursor on `(published_at, id)`)
- [x] `/` page: `VideoGrid`, `VideoCard`, infinite scroll

**Studio**
- [x] `GET /api/studio/videos` (own videos, all statuses)
- [x] `PATCH /api/videos/:id` and `DELETE /api/videos/:id` (Stream + D1, owner check in SQL)
- [x] `/studio` page: `StudioTable` with status badges, edit, delete
- [x] Re-check button that queries the Stream API for stuck videos

**Exit criteria**
- [x] A 5-minute video uploads, turns `ready` via webhook, and plays on the watch page

## Phase 3: Social (weeks 5–6)

**Likes and comments**
- [x] `PUT / DELETE /api/videos/:id/like` (`ON CONFLICT DO NOTHING` + `like_count` in one batch)
- [x] `LikeButton` with optimistic update and rollback
- [x] `GET /api/videos/:id/comments?cursor=`, `POST` (Turnstile), `DELETE /api/comments/:id` (soft delete, owner)
- [x] `CommentList` + `CommentForm`; `comment_count` updated in the same batch

**Views**
- [x] `VideoStats` Durable Object: dedupe by session, SQLite counters, 60 s alarm flush to D1
- [x] `POST /api/videos/:id/view` forwarding to the DO
- [x] Player posts a view after ~10 s of playback

**Channels and subscriptions**
- [x] `GET /api/channels/:handle` and `/api/channels/:handle/videos?cursor=`
- [x] `/c/$handle` page: `ChannelHeader`, `VideoGrid`
- [x] `PUT / DELETE /api/channels/:id/subscribe` (recompute `subscriber_count` in batch, no self-subscribe)
- [x] `SubscribeButton` with optimistic update
- [x] `GET /api/feed/subscriptions?cursor=` + `/feed/subscriptions` page

**Profile**
- [x] `POST /api/me/avatar` to R2
- [x] `/settings` page: name, handle, avatar

**Exit criteria**
- [x] Likes, comments, views and subscriptions work and counters stay correct after a DO flush

## Phase 4: Launch prep (weeks 7–8)

**Search**
- [x] `videos_fts` FTS5 table + sync triggers (raw SQL migration)
- [x] `GET /api/search?q=` joined to `videos` with the public-listing filter
- [x] `/search` page: `SearchBar`, `VideoList`, Zod-validated search params

**Cache and abuse protection**
- [x] KV cache for home feed, channel pages and video detail (60 s); purge on writes and in the queue consumer
- [x] Turnstile on sign-up, comment and upload (verified end to end)
- [x] Rate limiting rules (login, comments, uploads, views)
- [x] Upload length cap (e.g. 15 min) and per-creator storage cap

**Reliability**
- [x] Nightly `scheduled` reconcile job wrapped in `Sentry.withMonitor`
- [x] Report button + manual takedown flow

**Observability**
- [x] Custom spans: `stream.create_upload`, `queue.stream_event`, `stats.flush`
- [x] Metrics from the roadmap table (upload, webhook, views, flush, auth, client timings)
- [x] `beforeSend` scrubbing `Cookie` / `Authorization`; replay text masking
- Alerts and dashboards: moved to Phase 6 (they change with the core)

**Testing and launch**
- [x] Vitest route/unit tests in the Workers runtime (status transitions, idempotency, ownership)
- E2E against stage, budget alerts, production deploy: moved to Phase 6

**Exit criteria**
- Superseded on Dec 8, 2026: the public beta waits for the core extraction (Phase 5); its launch items are in Phase 6. See the roadmap.

## Phase 5: Core extraction (Cloudflare edge + AWS core)

Plan: [Roadmap.md](Roadmap.md) and [ADRs 0001–0007](adr/). Our own media pipeline (formerly Phase 7) is built here, before the beta; Stream is never ported to the core ([ADR 0007](adr/0007-drop-stream-before-beta.md)). The current Worker keeps running on stage, Stream included, until its routes move to the core; everything left of it is removed at the cutover (5.6).

**5.1 Core foundation**
- [ ] Root `Cargo.toml` workspace; `apps/core` crate (actix-web, sqlx, tokio, tracing, config, secrecy, serde, uuid v7, argon2, utoipa)
- [ ] `configuration/{base,local,stage,production}.yaml` + `APP__*` env overrides; `SecretString` for secrets
- [ ] Telemetry: `tracing` JSON subscriber, `TracingLogger` request id (from `X-Request-Id`), Sentry (`sentry-actix`, `sentry-tracing`, `send_default_pii: false`, `before_send` scrubber)
- [ ] Check which Sentry metrics the Rust SDK supports; record the fallback in the roadmap
- [ ] `GET /health_check`; JSON errors `{ error, requestId }` reported to Sentry
- [ ] Postgres schema as sqlx migrations (all tables, `CHECK`s, indexes, generated `tsvector` + GIN, `jobs`, `video_views`); seed script with the same sample data
- [ ] `tests/api/helpers.rs` `spawn_app()` (random port, database per test); `.sqlx/` offline data committed
- [ ] Dockerfile (`cargo-chef`, non-root, distroless or slim); `compose.yaml` (core, Postgres, MinIO)
- [ ] `core` CLI: `serve` (API + job loop + periodic tasks) and `migrate`
- [ ] CI job: `cargo fmt --check`, `clippy -D warnings`, `cargo test` (Postgres service), `cargo sqlx prepare --check`, `cargo deny`
- [ ] `apps/core/CLAUDE.md` with the core conventions; layout in root `CLAUDE.md` updated

**5.2 AWS and the edge ↔ core link**
- [x] Decide IaC and the AWS region: Terraform for AWS, Cloudflare stays on wrangler + `setup-cloudflare.sh`; region `sa-east-1` (São Paulo) ([ADR 0006](adr/0006-aws-region-and-iac.md))
- [ ] `infra/bootstrap`: Terraform state bucket (S3 backend, native lock file), ECR repositories, GitHub OIDC deploy role
- [ ] Terraform CI: `fmt -check`, `validate`, `plan` on PRs touching `infra/`; manual `apply` workflow per environment with approval
- [ ] `infra/envs/<env>` in `sa-east-1`: VPC (2 AZs, public + private subnets, NAT, S3 gateway endpoint), ECS cluster, ECR, RDS Postgres 16 (stage single-AZ; production Multi-AZ + PITR), Secrets Manager, CloudWatch log groups
- [ ] S3 originals bucket per env (private, CORS for browser part uploads, lifecycle: abort multipart > 24 h, failed originals 7 days); R2 S3-API credentials for the media-worker in Secrets Manager; `media.<domain>` custom domain on R2 with cache rules (segments `immutable`, playlists short TTL)
- [ ] Check the cost model against `sa-east-1` prices (Fargate, RDS, NAT, egress to R2)
- [ ] Cloudflare Tunnel per env (`core-stage`, `core-production`), `cloudflared` ECS service ×2
- [ ] Edge signature: Worker signs (`X-Edge-Signature`, `EDGE_SHARED_SECRET`), core middleware verifies (5 min tolerance, `edge.signature_invalid` metric)
- [ ] `utoipa` spec → `apps/core/openapi.json`; `packages/core-client` (`openapi-typescript`); `pnpm gen:core-client`; CI freshness check
- [ ] Worker core client (`openapi-fetch`) forwarding `X-Request-Id`, `X-Client-IP`, cookie, `sentry-trace`, `baggage`; `edge.core_call` span, `edge.core_latency` metric; 502/503 mapping
- [ ] `POST /api/internal/cache/purge` (separate Hono sub-app, `CORE_SHARED_SECRET`); core `cache_purge` job calling it
- [ ] Shared test vectors in `packages/shared/fixtures/`, run by Vitest and by the core's domain tests
- [ ] Deploy workflows: core and media-worker images → ECR, `core migrate` one-off task, ECS service updates, then `wrangler deploy`; Sentry release for the core and media-worker
- [ ] `CORE_URL` var per env in `wrangler.jsonc`; secrets per env (wrangler + Secrets Manager); `wrangler types`

**5.3 Auth and profile**
- [ ] Core: sign-up (user + channel + session in one transaction), login, logout, `GET/PATCH /me`, Argon2id, session loader + `require_user`
- [ ] Worker: auth routes as proxies keeping rate limits (per-user keys on the session cookie hash) and Turnstile
- [ ] Rust tests ported from `auth.test.ts`, `profile.test.ts`, `session.test.ts`

**5.4 Videos and media pipeline**
- [ ] Job runner: claim with `SKIP LOCKED`, lease + heartbeat, backoff, `max_attempts`, `job.<kind>` spans, `job.lag` metric
- [ ] `crates/common` extracted (config, telemetry, db, storage, jobs) for the core and the media-worker
- [ ] Core: presigned multipart upload (create, part URLs, re-sign parts, complete) with size and storage caps; `uploaded` completes and enqueues `transcode` in one transaction; `upload.create` span
- [ ] `apps/media-worker`: claim `transcode` jobs, ffprobe checks (15 min cap, valid stream), ffmpeg HLS CMAF ladder (360/720/1080p, never above source) + poster thumbnail, upload to R2, mark ready, enqueue purge; sandboxing (`-protocol_whitelist file`, timeouts, scratch dir, non-root read-only container); `media.transcode` / `media.upload_r2` spans
- [ ] media-worker ECS service per env (public subnets, 1 task to start, Fargate Spot on stage), Dockerfile with ffmpeg, added to `compose.yaml`
- [ ] Client: `@uppy/aws-s3` multipart in `UploadDropzone` (replaces tus-js-client)
- [ ] Client: `HlsPlayer` (hls.js, code-split) replacing `StreamPlayer`; `player.start_time` kept
- [ ] Video detail, home feed, channel videos, studio list, studio re-check (job state, re-enqueue failed or expired `transcode`)
- [ ] Nightly reconcile under an advisory lock (expired leases, videos stuck in `uploading` / `processing`), Sentry cron monitor `reconcile-videos`
- [ ] Worker video routes as proxies with the KV cache; the Worker stops calling Stream
- [ ] Tests: lavfi test clip, MinIO as S3 and R2, corrupt input, over-long input, lease expiry; lifecycle test (create → parts → uploaded → transcode → ready) in Rust

**5.5 Social, search and moderation**
- [ ] Likes, comments (soft delete), subscriptions with counters in one transaction
- [ ] Views: `video_views` insert + 60 s flush (`stats.flush` span, `stats.flush_rows`, `video.view_recorded`)
- [ ] Channels, subscriptions feed, search (`websearch_to_tsquery`, public-listing filter)
- [ ] Avatars: presigned S3 PUT for the original, `image_variants` job with libvips → WebP variants on R2 served from `media.<domain>`
- [ ] Reports, moderation (token, takedown: `delete_renditions` job + Cloudflare cache purge by prefix, original kept in S3; restore re-transcodes; dismiss)
- [ ] Rust tests ported from the remaining route tests (ownership, idempotency, counters)

**5.6 Cutover**
- [ ] Remove D1, Queues, the `VideoStats` DO (add a `deleted_classes` migration tag), Drizzle and `migrations/` from `apps/web`; `wrangler types`
- [ ] Remove Stream: `services/stream.ts`, `lib/stream-sync.ts`, the webhook route and replay script, `StreamPlayer`, tus-js-client, `STREAM_*` secrets; delete the account webhook, the Stream API tokens and every video in the library; turn Stream off
- [ ] Worker tests rewritten for the gateway role (validation, limits, Turnstile, cache, signing)
- [ ] Rewrite `apps/web/src/worker/CLAUDE.md`, `LocalDevelopment.md`, `CloudflareSetup.md`, `SentrySetup.md`, `Moderation.md` for the new code; add `docs/AwsSetup.md`
- [ ] Delete the stage and production D1 databases and queues
- [ ] Playwright journey green on local (Worker + compose) and on stage

**Exit criteria**
- [ ] Journey passes on stage with the core on AWS behind the tunnel
- [ ] A 5-minute upload goes browser → S3 → media-worker → R2 and plays as adaptive HLS from `media.<domain>`
- [ ] Worker has no D1, Queue or Durable Object bindings, and no Stream code, secret or webhook remains
- [ ] Every API route has a Rust integration test (status transitions, idempotency, ownership)
- [ ] One Sentry trace spans browser → Worker → core → Postgres

## Phase 6: Public beta

- [ ] Alerts: new prod issue, `/api` error rate > 2%, p95 video detail > 500 ms, `upload.failed` spike, `edge.signature_invalid` > 0, missed `reconcile-videos` check-in, `job.lag` p95 > 5 min (update [SentrySetup.md](SentrySetup.md) step 8, then create them)
- [ ] Dashboards: upload funnel, API p95 per route (edge and core), job lag and processing time, views per hour, edge → core latency (step 9)
- [ ] Budget alerts: AWS Budgets (per env), Cloudflare (Workers, KV, R2)
- [ ] Playwright E2E green with `E2E_BASE_URL=<stage>`
- [ ] Source maps resolving for client, Worker, core and media-worker
- [ ] Production deploy behind the custom domain; takedown contact published

**Exit criteria**
- [ ] E2E green, alerts and dashboards in place, budgets set, production live → **Public beta**

## ~~Phase 7: Own media pipeline~~

Folded into Phase 5 (5.2, 5.4, 5.5, 5.6) on Dec 8, 2026: the beta launches on our own pipeline, Stream is never ported to the core, and there is no backfill. See [ADR 0007](adr/0007-drop-stream-before-beta.md).

## Post-MVP backlog

- [ ] Live streaming + chat (WebSockets at the edge, core-backed)
- [ ] Private videos with signed playback URLs
- [ ] Auto-captions and tags; semantic search and related videos (pgvector)
- [ ] Notifications for new uploads (`notify` job + email provider)
- [ ] Playlists, comment replies, watch history, creator analytics
- [ ] Monetization with an external payment provider
