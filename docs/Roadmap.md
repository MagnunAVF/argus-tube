# argus-tube roadmap: Cloudflare edge + AWS core

Oct 28, 2026 (MVP plan) · revised Dec 8, 2026 (hybrid edge + core, own media pipeline, rename)

argus-tube was imported from a base project named **vidflare**. Phase 0 renames everything that still carries the old name (packages, Workers, Cloudflare resources, Sentry, docs). This line is the only place the old name should remain.

## Goal and scope

A video platform where creators upload videos and viewers watch, like, comment and subscribe.

The MVP (Phases 1–4) shipped to stage running 100% on Cloudflare, with Stream handling all video. Phase 0 gives the project its own name. Then, before the public beta, the platform moves to a **hybrid architecture**: Cloudflare keeps everything at the edge, and the application core moves to AWS. After the beta, our own media pipeline replaces Stream, because Stream's storage and delivery billing is the main cost driver.

- **Cloudflare (edge):** React SPA, the Hono Worker as an edge gateway, rate limiting, Turnstile, the edge cache (KV), DNS, and the CDN for all media (R2).
- **AWS (core), region `sa-east-1` (São Paulo):** the Rust API, Postgres, background jobs, scheduled tasks, video and image processing, and storage for the originals.
- **Cloud-agnostic core:** the core uses only commodity building blocks: OCI containers, Postgres, the S3 API, and config through env vars. Application code never calls an AWS-only service (no SQS, Lambda or DynamoDB), so the core can move to another provider by changing infrastructure, not code.

**In scope (MVP, unchanged)**

- Sign up, log in, log out (email + password, session cookie)
- Channel per user: name, handle, avatar
- Video upload with title, description and visibility (public, unlisted)
- Video page with player, view count, likes, comments
- Home feed (latest videos), channel page, basic title search
- Subscribe to channels and a subscriptions feed
- Creator studio: list own videos, edit metadata, delete
- Report button and token-protected takedown API ([Moderation.md](Moderation.md))

**Out of scope** (see post-MVP backlog)

- Live streaming, playlists, notifications, recommendations, monetization, private videos with signed URLs, moderation tooling beyond reports and takedown, comment replies, mobile apps

## Architecture

```mermaid
flowchart LR
    B[Browser<br/>React SPA] -->|/api/* hc AppType| W[Hono Worker<br/>Cloudflare edge]
    W -->|Cloudflare Tunnel<br/>+ X-Edge-Signature| C[core<br/>Rust / actix-web<br/>AWS ECS Fargate]
    C --> PG[(RDS Postgres)]
    C --> J[jobs table<br/>FOR UPDATE SKIP LOCKED]
    J --> M[media-worker<br/>ffmpeg / libvips<br/>Phase 7]
    B -->|presigned multipart PUT<br/>original bytes, Phase 7| S3[(S3 originals<br/>AWS)]
    M -->|same-region read| S3
    M -->|HLS, thumbnails, image variants<br/>S3 API| R2[(R2 outputs)]
    B -->|hls.js, img| CDN[media.&lt;domain&gt;<br/>Cloudflare CDN] --> R2
    C -->|cache purge, signed| W
```

**Who does what**

| Concern | Lives in | Notes |
| --- | --- | --- |
| SPA static assets | Worker (assets) | Same origin as `/api`: no CORS, cookie auth |
| `/api/*` for the browser | Worker (Hono) | Validates input with the shared Zod schemas, applies rate limits and Turnstile, serves cached public reads, forwards everything else to the core. No business logic and no database bindings. |
| Rate limiting | Worker (Workers Rate Limiting) | Per IP, and per user keyed on a hash of the session cookie (the edge doesn't need to resolve the user) |
| Bot protection | Worker (Turnstile) | Verified at the edge before the core is called; the core trusts the signed edge request |
| Edge cache | Worker (KV, 60 s) | Same keys and rules as before; the core asks the Worker to purge after async changes |
| Business logic, auth, sessions | core | Owns all data and all invariants |
| Data | RDS for PostgreSQL | One database per environment |
| Async work | core (`jobs` table + worker loop) | Replaces Cloudflare Queues |
| View counting | core (`video_views` + 60 s flush) | Replaces the `VideoStats` Durable Object |
| Scheduled tasks | core (tokio interval + Postgres advisory lock) | Nightly reconcile, view flush, job lease recovery |
| Originals (video, images) | S3 (AWS) | Phase 7; written by the browser through presigned URLs |
| Processed media | R2, served by the Cloudflare CDN on `media.<domain>` | Phase 7; written by the media-worker. Viewer traffic never leaves Cloudflare, and R2 charges no egress. Avatars stay on R2 via the Worker until then. |
| Video encoding and delivery | Cloudflare Stream until Phase 7, then our own pipeline | |

**Edge ↔ core contract and security**

- **Browser → Worker:** unchanged. The SPA calls the API only through `hc<AppType>`.
- **Worker → core:** the core describes its API with OpenAPI (`utoipa`). `packages/core-client` holds types generated from it (`openapi-typescript`), and the Worker calls the core with `openapi-fetch`. Hono handlers return those types, so `AppType` carries them to the SPA. This boundary is the only place codegen is allowed. The generated spec and types are committed, and CI fails if they are stale. See [ADR 0003](adr/0003-edge-core-openapi-contract.md).
- **No public ingress to the core:** the core runs in private subnets. `cloudflared` (Cloudflare Tunnel) runs next to it on ECS and connects outbound; the Worker reaches the core only through the tunnel hostname.
- **Signed edge requests:** every Worker → core call carries `X-Edge-Signature: t=<unix>,v1=<hex>`, an HMAC-SHA256 with `EDGE_SHARED_SECRET` over `t`, method, path and query, and the body hash. The tolerance is 5 minutes. The core rejects unsigned or stale requests with 401. It trusts the forwarded headers (`X-Client-IP`, `X-Request-Id`, `sentry-trace`, `baggage`) only on signed requests.
- **Core → Worker:** the core calls `POST /api/internal/cache/purge` on its environment's Worker, signed the same way with `CORE_SHARED_SECRET`. That route lives on a separate Hono sub-app outside the `AppType` chain, so it never shows up in the SPA's client.
- **Auth:** the core owns users and sessions (Argon2id passwords, a `sessions` table, an HttpOnly + Secure + SameSite=Lax cookie). The Worker passes the cookie through. It reads the cookie only to check that it exists (signed-out cache vs per-viewer path) and to key per-user rate limits on its hash.

## Tech stack

| Layer | Choice | Notes |
| --- | --- | --- |
| Frontend | React + Vite + TanStack Router + Query, Tailwind + shadcn/ui | Unchanged |
| Edge gateway | Hono on Cloudflare Workers | `@cloudflare/vite-plugin` keeps local parity |
| Edge validation | Zod + `@hono/zod-validator` (`packages/shared`) | Same schemas drive the React forms |
| Edge cache, limits, bot protection | KV, Workers Rate Limiting, Turnstile | Stay on Cloudflare |
| Core language and framework | Rust (stable), actix-web | Structure follows *Zero To Production in Rust* ([ADR 0002](adr/0002-rust-actix-sqlx-core.md)) |
| Database | PostgreSQL 16 on RDS, `sqlx` | Compile-time checked queries, offline mode in CI (`cargo sqlx prepare --check`), migrations in `apps/core/migrations` |
| Config | `config` crate: `base.yaml` + `local.yaml` / `stage.yaml` / `production.yaml` + `APP__*` env vars | Secrets wrapped in `secrecy::SecretString` |
| Domain validation | Parse-don't-validate domain types (`VideoTitle::parse`, `ChannelHandle::parse`, …) | Kept in sync with Zod through shared test vectors |
| API contract | `utoipa` → OpenAPI → `openapi-typescript` + `openapi-fetch` | Worker ↔ core only |
| Async jobs | Postgres `jobs` table, `FOR UPDATE SKIP LOCKED` | [ADR 0004](adr/0004-postgres-job-queue.md) |
| Passwords | Argon2id (`argon2` crate) | Replaces PBKDF2; no production users exist yet |
| Object storage | S3 (originals), R2 (outputs), both through `aws-sdk-s3` with a configurable endpoint | MinIO locally |
| Video processing | ffmpeg / ffprobe (Phase 7) | HLS (CMAF), H.264 + AAC |
| Image processing | libvips (Phase 7) | WebP variants |
| Player | Stream iframe until Phase 7, then hls.js | |
| Upload (browser) | tus-js-client to Stream until Phase 7, then `@uppy/aws-s3` multipart to S3 | Bytes never pass through the Worker or the core |
| Observability | Sentry: `@sentry/cloudflare`, `@sentry/react`, `sentry` + `sentry-actix` + `sentry-tracing` (Rust); `tracing` JSON logs | One trace browser → Worker → core → Postgres |
| Testing | Vitest (`@cloudflare/vitest-plugin`) for the Worker, `cargo test` with `spawn_app` + a DB per test + `wiremock` for the core, Playwright E2E | |
| Containers | Multi-stage Dockerfile with `cargo-chef`, images in ECR | |
| AWS runtime | ECS Fargate (core, cloudflared, media-worker), RDS for PostgreSQL, S3, Secrets Manager, CloudWatch Logs | Region `sa-east-1` (São Paulo) ([ADR 0006](adr/0006-aws-region-and-iac.md)) |
| Infrastructure as code | AWS: Terraform (`infra/`). Cloudflare: the existing tools (`wrangler.jsonc`, `scripts/setup-cloudflare.sh`, dashboard steps in CloudflareSetup.md) | Terraform owns only AWS resources; nothing on Cloudflare is managed by Terraform ([ADR 0006](adr/0006-aws-region-and-iac.md)) |
| CI/CD | GitHub Actions: wrangler for the Worker, image build + ECS deploy for the core | `dev` → stage, `main` → production |

## Repository structure

```
argus-tube/
├─ Cargo.toml                    # Rust workspace
├─ apps/
│  ├─ web/                       # Cloudflare: SPA + Hono edge gateway
│  │  ├─ src/client/             # React app
│  │  ├─ src/worker/             # Hono: routes (thin), middleware, cache, rate limit, Turnstile, core client
│  │  ├─ e2e/                    # Playwright journey
│  │  └─ wrangler.jsonc          # assets, KV, R2, rate limits, vars, secrets (no D1/Queues/DO after Phase 5)
│  ├─ core/                      # AWS: actix-web API + jobs + scheduled tasks (one binary)
│  │  ├─ src/{routes,domain,jobs,stream,telemetry,configuration,startup}.rs …
│  │  ├─ migrations/             # sqlx
│  │  ├─ configuration/          # base.yaml, local.yaml, stage.yaml, production.yaml
│  │  ├─ openapi.json            # generated, committed
│  │  └─ tests/api/              # spawn_app integration tests
│  └─ media-worker/              # AWS, Phase 7: ffmpeg / libvips worker
├─ crates/common/                # Phase 7: config, telemetry, db, storage, jobs shared by core and media-worker
├─ packages/
│  ├─ shared/                    # Zod schemas, limits, sentry-scrub, fixtures/ (shared test vectors)
│  └─ core-client/               # generated OpenAPI types for the Worker
├─ infra/                        # Terraform, AWS only
│  ├─ bootstrap/                 # state bucket, ECR, GitHub OIDC deploy role (once per account)
│  ├─ modules/                   # network, database, core-service, storage, media-worker
│  └─ envs/{stage,production}/   # one root module per environment
├─ compose.yaml                  # local: core, Postgres, MinIO
└─ .github/workflows/
```

`crates/common` is created only when the media-worker needs it. Until then, everything lives in `apps/core`.

## Data model (Postgres)

The tables carry over from D1 with Postgres types. The API keeps its current shapes: timestamps go over the wire as epoch milliseconds, so the client doesn't change.

| Table | Key columns | Notes |
| --- | --- | --- |
| `users` | id uuid, email citext unique, password_hash, created_at timestamptz | |
| `sessions` | id, user_id, expires_at | Cookie holds the session id |
| `channels` | id, user_id unique, handle citext unique, name, avatar_key, subscriber_count | One channel per user |
| `videos` | id, channel_id, stream_uid unique (until Phase 7), source_key, playback_path, title, description, status, visibility, duration_s, thumbnail_url, view_count, like_count, comment_count, size_bytes, created_at, published_at, taken_down_at, search tsvector (generated) | `CHECK` on status `uploading → processing → ready / error` and visibility |
| `likes` | (user_id, video_id) PK, created_at | |
| `comments` | id, video_id, user_id, body, created_at, deleted_at | Flat |
| `subscriptions` | (subscriber_id, channel_id) PK, created_at | |
| `reports` | id, video_id, reporter_id, reason, details, status, created_at, resolved_at | Unique (video_id, reporter_id) |
| `video_views` | (video_id, viewer_key) PK, created_at, flushed bool | Dedupe; `viewer_key` is the session id or a hash of the IP for signed-out viewers |
| `jobs` | id, kind, payload jsonb, status, attempts, max_attempts, run_after, locked_until, last_error, created_at, updated_at | `queued → running → done / failed` |

**Indexes**

- `videos (published_at DESC, id DESC) WHERE status = 'ready' AND visibility = 'public' AND taken_down_at IS NULL` (home feed)
- `videos (channel_id, published_at DESC, id DESC)` (channel pages, subscriptions feed), `videos (channel_id, created_at DESC)` (studio)
- `comments (video_id, created_at DESC)`, `subscriptions (channel_id)`
- `GIN (search)` where `search = to_tsvector('simple', title || ' ' || description)`, queried with `websearch_to_tsquery('simple', $1)` (the `simple` config works across languages)
- `jobs (run_after) WHERE status = 'queued'`, `video_views (flushed) WHERE NOT flushed`

**Rules for Postgres**

- Multi-statement writes run in one `sqlx` transaction. Invariants stay in SQL: `INSERT … ON CONFLICT DO NOTHING` for likes, subscriptions and views, and conditional `WHERE` for status changes (`uploading → processing` only `WHERE status = 'uploading'`, never `ready → error`).
- Owner-only writes check ownership in the `WHERE` clause. A non-owner gets 404 and nothing changes.
- IDs are UUIDv7 generated in the core.
- Cursor pagination on `(published_at, id)`; never `OFFSET`.
- Public listings always filter `visibility = 'public' AND status = 'ready' AND taken_down_at IS NULL`, and search applies the same filter.
- Feeds read the denormalized counters; never `COUNT(*)` in feeds. Subscribe and unsubscribe recompute `subscriber_count` inside their transaction.
- Singleton tasks (reconcile, view flush) take a `pg_try_advisory_lock`, so any number of core tasks can run.

## API design

The routes the browser sees are unchanged. Each Hono route validates, applies edge concerns, and calls the matching core route (same path under `/v1`, e.g. `GET /api/videos/:id` → `GET /v1/videos/:id`).

| Method | Route | Auth | Edge (Worker) | Core |
| --- | --- | --- | --- | --- |
| POST | `/api/auth/signup` | Turnstile | `AUTH_LIMITER` per IP, Turnstile | Create user + channel + session (one transaction) |
| POST | `/api/auth/login` | — | `AUTH_LIMITER` per IP and per hashed email | Verify, start session |
| POST | `/api/auth/logout` | User | — | End session |
| GET / PATCH | `/api/me` | User | — | Current user and channel / change name or handle (409 if the handle is taken) |
| GET | `/api/videos?cursor=` | — | KV cache (first page) | Home feed |
| GET | `/api/videos/:id` | — | KV cache (signed-out) | Video detail + channel + counts |
| POST | `/api/videos/uploads` | User | `UPLOAD_LIMITER`, Turnstile | Storage budget, create the upload (Stream until Phase 7, presigned S3 multipart after), insert row |
| POST | `/api/videos/:id/uploaded` | Owner | — | `uploading → processing` (Phase 7: complete multipart + enqueue `transcode`) |
| GET | `/api/videos/:id/status` | Owner | — | Status, polled by the upload page |
| PATCH / DELETE | `/api/videos/:id` | Owner | Purge cache | Edit / delete (media deletion runs as a job) |
| POST | `/api/videos/:id/view` | — | `VIEW_LIMITER` per IP | Insert into `video_views` |
| POST | `/api/videos/:id/report` | User | — | One report per user and video |
| PUT / DELETE | `/api/videos/:id/like` | User | — | Like / unlike + `like_count` in one transaction |
| GET / POST | `/api/videos/:id/comments` | — / User | POST: `COMMENT_LIMITER`, Turnstile | List / add + `comment_count` |
| DELETE | `/api/comments/:id` | Owner | — | Soft delete |
| GET | `/api/channels/:handle`, `/api/channels/:handle/videos?cursor=` | — | KV cache | Channel, channel videos |
| PUT / DELETE | `/api/channels/:id/subscribe` | User | — | Subscribe / unsubscribe |
| GET | `/api/feed/subscriptions?cursor=` | User | — | Subscriptions feed |
| GET | `/api/search?q=` | — | — | Full-text search |
| GET | `/api/studio/videos`, `/api/studio/storage` | User | — | Own videos (all statuses), storage used and limits |
| POST | `/api/studio/videos/:id/recheck` | Owner | — | Re-check a stuck video (Stream until Phase 7; job state after) |
| POST / DELETE | `/api/me/avatar` | User | Until Phase 7: validate and write to R2, then tell the core the key. Phase 7: presigned S3 PUT | Store `avatar_key` (Phase 7: enqueue `image_variants`) |
| GET | `/api/media/avatars/:channelId/:file` | — | Serve from R2 (until Phase 7; then `media.<domain>`) | — |
| POST | `/api/webhooks/stream` | Signature | Verify HMAC, route by `meta.env` (until Phase 7) | `POST /internal/stream-events` → `stream_event` job |
| GET / POST | `/api/moderation/…` | Moderation token | Pass through | Check `MODERATION_TOKEN`, report queue, takedown, restore, dismiss |
| POST | `/api/internal/cache/purge` | Core signature | Delete the given KV keys | (caller) |

**Edge middleware order:** Sentry → request id + logger → error handler → rate limit → Turnstile → Zod validator → core call. The edge maps core errors through unchanged as `{ error: '<code>', requestId }`.

**Core middleware order:** `TracingLogger` (request id from `X-Request-Id`) → Sentry → edge signature check → session loader → `require_user` → handler. Errors are JSON `{ error: '<code>', requestId }` and are reported to Sentry before the response is sent.

## Key flows

### Upload, Phase 5–6 (Stream, ported to the core)

```mermaid
sequenceDiagram
    participant B as Browser
    participant W as Worker (edge)
    participant C as core (AWS)
    participant S as Cloudflare Stream
    B->>W: POST /api/videos/uploads
    W->>W: rate limit, Turnstile, Zod
    W->>C: POST /v1/videos/uploads (signed)
    C->>S: Create direct creator upload (meta env, videoId)
    C->>C: Insert video (uploading)
    C-->>B: tus URL (via W)
    B->>S: tus upload (direct)
    S->>W: Webhook (production Worker)
    W->>C: POST /internal/stream-events (env's core)
    C->>C: stream_event job → ready / error, purge job
    C->>W: POST /api/internal/cache/purge
```

The core's `stream` module ports `services/stream.ts` (direct upload, delete, status, `requireSignedURLs`), `lib/stream-sync.ts` and the queue consumer's rules. The consumer becomes the `stream_event` job handler, and its rules carry over unchanged: idempotent, never downgrades `ready`, and unknown uids or a mismatched `meta.videoId` are logged and completed.

**Stream across environments (until Phase 7).** The account still has a single Stream webhook, pointed at the production Worker. Each Worker forwards events tagged with its own `ENVIRONMENT` to its own core. Production also relays `stage`-tagged events to the stage Worker's `/api/webhooks/stream`, re-signed with `STAGE_STREAM_WEBHOOK_SECRET`, which replaces the old `STAGE_EVENTS` queue producer. `local` or untagged events get a `warn` log and a 200. If the core is unreachable, the Worker returns 502. The studio re-check and the nightly reconcile in the core cover missed events. The rest of the earlier design still holds: tag every upload, each environment owns only its own videos, and local dev replays recorded payloads.

### Upload, Phase 7 (own pipeline)

```mermaid
sequenceDiagram
    participant B as Browser
    participant W as Worker
    participant C as core
    participant S3 as S3 originals
    participant M as media-worker
    participant R2 as R2 outputs
    B->>W: POST /api/videos/uploads (size, metadata)
    W->>C: signed
    C->>S3: CreateMultipartUpload
    C-->>B: upload id + presigned part URLs
    B->>S3: PUT parts (direct, resumable)
    B->>W: POST /api/videos/:id/uploaded (part ETags)
    W->>C: signed
    C->>S3: CompleteMultipartUpload
    C->>C: processing + transcode job (one transaction)
    M->>C: claim job (SKIP LOCKED, lease)
    M->>S3: read original (same region)
    M->>M: ffprobe checks, ffmpeg HLS ladder + thumbnails
    M->>R2: upload renditions (S3 API)
    M->>C: ready (+ purge job)
```

- **Checks:** the core enforces the size and storage budget before presigning. The media-worker enforces the 15-minute cap and a valid video stream with `ffprobe`. A failing check sets `error` and keeps the original for 7 days.
- **Encoding:** HLS (CMAF/fMP4), H.264 + AAC, ~4 s segments, 360p/720p/1080p, never above the source resolution, plus a poster thumbnail. Outputs go to `r2://argus-tube-media-<env>/hls/<video_id>/…`. Segments are cached `immutable`, and playlists get a short TTL.
- **Jobs:** each job has a lease (`locked_until`) with a heartbeat. Expired leases are re-claimed. After 3 attempts with backoff, the job is `failed` and the video is `error`. Every handler is idempotent.
- **Sandboxing ffmpeg:** it runs on untrusted input, so it gets `-protocol_whitelist file`, a wall-clock and CPU timeout, `kill_on_drop`, a scratch directory per job, and a non-root, read-only container. The task's network access is limited to S3, R2 and the core.
- **Images:** avatars and custom thumbnails go to S3 as originals. An `image_variants` job uses libvips to write WebP variants to R2.
- **Cleanup:** an S3 lifecycle rule aborts multipart uploads left incomplete for more than 24 h. Reconcile re-queues expired leases.
- **Backfill:** videos uploaded during the beta are copied from Stream (downloads API) into S3, transcoded, and switched over one by one. Then Stream is removed.

### Playback

- Until Phase 7, the watch page embeds the Stream iframe by `stream_uid`, as today.
- From Phase 7, `hls.js` plays `https://media.<domain>/hls/<video_id>/master.m3u8`. The R2 bucket is bound to that custom domain, and Cloudflare cache rules apply. Viewer bytes never touch AWS.
- Video metadata comes from `/api/videos/:id`: KV for signed-out viewers; signed-in viewers go through to the core.

### Reports and takedown

- A takedown sets `taken_down_at`, which hides the video everywhere (404 for everyone, the owner included), and purges the edge cache.
- Until Phase 7 it also turns on Stream `requireSignedURLs`. From Phase 7, a `delete_renditions` job removes the R2 objects and purges `media.<domain>/hls/<video_id>/` through the Cloudflare cache purge API. The original stays in S3.
- Restore clears `taken_down_at` and, from Phase 7, enqueues a fresh `transcode`.

### Views, likes, subscriptions, auth

- **Views:** the player posts `/api/videos/:id/view` after ~10 s. The Worker rate-limits it, and the core inserts `(video_id, viewer_key)` with `ON CONFLICT DO NOTHING`. Every 60 s, a flush task (under an advisory lock, in a `stats.flush` span) adds the unflushed rows to `videos.view_count` and marks them flushed. Requests never update `view_count` directly.
- **Likes and comments:** the row plus its counter in one transaction.
- **Subscriptions:** the row plus a recomputed `subscriber_count` in one transaction. No self-subscribe.
- **Auth:** sign-up creates user + channel + session in one transaction, after the Worker has verified Turnstile.

## Frontend

The routes and components are unchanged ([apps/web/src/client/CLAUDE.md](../apps/web/src/client/CLAUDE.md)). The SPA still talks only to the Worker through `hc<AppType>`. In Phase 7 the upload page switches from tus-js-client to `@uppy/aws-s3` multipart, and the watch page switches from `StreamPlayer` (iframe) to an `HlsPlayer` (hls.js, code-split).

## Environments and deployment

| | local | stage | production |
| --- | --- | --- | --- |
| Edge | `pnpm dev` (Miniflare: KV, R2, rate limits) | Worker `argus-tube-stage` | Worker `argus-tube-production` |
| Core | `docker compose up` (core, Postgres, MinIO), `CORE_URL=http://localhost:8000` | ECS service `argus-tube-core-stage` behind tunnel `core-stage` | ECS service `argus-tube-core-production` behind tunnel `core-production` |
| Postgres | Docker | RDS, single-AZ | RDS, Multi-AZ, PITR |
| Originals (Phase 7) | MinIO bucket `originals` | S3 `argus-tube-originals-stage` | S3 `argus-tube-originals-production` |
| Outputs | Miniflare R2 / MinIO bucket `media` | R2 `argus-tube-media-stage` | R2 `argus-tube-media-production` |

- **AWS:** one account, region `sa-east-1` (São Paulo), close to the main audience and to Cloudflare's São Paulo location, so the edge → core hop stays short.
- **Terraform (AWS only):**
  - `infra/bootstrap` creates, once per account: the state bucket (S3 backend with native lock file, versioned and encrypted), the shared ECR repositories, and the GitHub OIDC deploy role (no long-lived AWS keys in CI).
  - `infra/envs/<env>` builds each environment: VPC with public and private subnets in 2 AZs, NAT, S3 gateway endpoint, ECS cluster and services, RDS, S3, Secrets Manager entries, and CloudWatch log groups.
  - CI runs `terraform fmt -check`, `validate` and `plan` on PRs that touch `infra/`. `apply` runs from a manual workflow per environment, with GitHub environment approval.
  - App deploys never run Terraform. They register a new task definition revision with the new image (Terraform ignores the image field) and roll the service.
- **Cloudflare stays on its current tools:** `wrangler.jsonc` for Worker bindings, `scripts/setup-cloudflare.sh` for resources, and documented dashboard steps for Stream, Turnstile, the tunnels and the R2 custom domain. Values that AWS needs from Cloudflare (tunnel tokens, R2 credentials) are written into AWS Secrets Manager by hand or from CI, never committed.
- Core secrets (`DATABASE_URL`, `EDGE_SHARED_SECRET`, `CORE_SHARED_SECRET`, `STREAM_*`, `MODERATION_TOKEN`, `SENTRY_DSN`, R2 credentials) live in AWS Secrets Manager and are injected into ECS tasks as env vars. Worker secrets stay in `wrangler secret put`. Nothing is committed.
- **CI:** every PR runs typecheck, lint and Vitest, plus `cargo fmt --check`, `clippy -D warnings`, `cargo test` (Postgres service container), `cargo sqlx prepare --check`, `cargo deny`, and the OpenAPI/`core-client` freshness check.
- **On push** (`dev` → stage, `main` → production), in order:
  1. Build the core image and push it to ECR.
  2. Run `core migrate` as a one-off ECS task.
  3. Roll the core ECS service.
  4. `wrangler deploy` the Worker.
  5. Create the Sentry release and upload source maps.
- **Ordering rule:** the core must stay backward compatible with the previous Worker, because the core deploys first. Add fields; never remove them in the same release.

## Milestones

| Phase | Weeks | Deliverables | Status |
| --- | --- | --- | --- |
| 0. Rename to argus-tube | 9 (est.) | Package, UI, config, scripts, CI and docs renamed; Cloudflare resources recreated under the new name; Sentry renamed | Next |
| 1. Foundation | 1–2 | Monorepo, D1, auth, CI, Sentry | Done |
| 2. Upload and watch | 3–4 | Stream upload, webhook + queue, watch, feeds, studio | Done |
| 3. Social | 5–6 | Likes, comments, views (DO), channels, subscriptions | Done |
| 4. Launch prep | 7–8 | Search, KV cache, Turnstile, rate limits, reconcile, moderation, observability | Done except launch items, which move to Phase 6 |
| 5. Core extraction | 10–16 (est.) | Rust core on AWS, Postgres, jobs, Stream ported to Rust, edge gateway, tunnel, cutover | After Phase 0 |
| 6. Public beta | 17–18 (est.) | Alerts, dashboards, budgets, E2E on stage, production deploy | |
| 7. Own media pipeline | 19–24 (est.) | S3 originals, media-worker (ffmpeg, libvips) → R2, hls.js, backfill from Stream, remove Stream | |

Phase 0 is numbered 0 because it fixes the project's identity, but it runs now, between Phase 4 and Phase 5: it is cheap while nothing is public, and everything Phase 5 creates is born with the right name.

**Phase 5 milestones**

1. **5.1 Core foundation:** workspace, config, telemetry, `/health_check`, sqlx schema + seed, `spawn_app`, Dockerfile, `compose.yaml`, CI.
2. **5.2 AWS + link:** Terraform bootstrap and `sa-east-1` stacks, RDS, ECS, ECR, Secrets Manager, tunnel, edge signature both ways, `core-client` generation, header and trace propagation.
3. **5.3 Auth and profile:** sign-up, login, logout, `/me`; the matching Hono routes become proxies.
4. **5.4 Videos:** Stream module in Rust, uploads, webhook forwarding, `stream_event` jobs, watch, feeds, studio, re-check, nightly reconcile, storage caps.
5. **5.5 Social:** likes, comments, views + flush, channels, subscriptions, search, avatars, reports, moderation.
6. **5.6 Cutover:** remove D1, Queues and the Durable Object from the Worker, rewrite the docs for the new code, E2E on stage.

```mermaid
gantt
    title Roadmap (weeks, estimates from Phase 5)
    dateFormat  X
    axisFormat  Week %s
    section MVP on Cloudflare
    Foundation          :done, p1, 0, 2
    Upload and watch    :done, p2, after p1, 2
    Social              :done, p3, after p2, 2
    Launch prep         :done, p4, after p3, 2
    section Hybrid
    Rename (Phase 0)    :p0, after p4, 1
    Core extraction     :p5, after p0, 7
    Public beta         :p6, after p5, 2
    Beta launch         :milestone, after p6, 0
    Own media pipeline  :p7, after p6, 6
```

**Exit criteria per phase**

- [ ] Rename (Phase 0): a case-insensitive `git grep` for the old name finds only the history note at the top of this roadmap; typecheck, lint, tests and the local E2E journey pass; stage runs as `argus-tube-stage` on the new D1 and R2 resources with the Stream webhook repointed; the old Workers and resources are deleted.
- [x] Foundation: a user can sign up and log in on a stage URL; CI deploys stage on merge to `dev`; a test error and its trace show up in Sentry for stage.
- [x] Upload and watch: a 5-minute video uploads, turns `ready` via webhook, and plays on the watch page.
- [x] Social: likes, comments, views and subscriptions work and counters stay correct after a DO flush.
- [ ] Launch prep: superseded. Search, cache, abuse protection, reliability and observability are done; the launch items moved to Phase 6.
- [ ] Core extraction: the Playwright journey passes on stage with the core on AWS behind the tunnel; the Worker has no D1, Queue or Durable Object bindings; every API route has a Rust integration test covering status transitions, idempotency and ownership; one trace spans browser → Worker → core → Postgres in Sentry.
- [ ] Public beta: E2E green on stage, Sentry alerts and dashboards in place, source maps resolving for the client, Worker and core, AWS and Cloudflare budget alerts set, production deployed behind the domain.
- [ ] Own media pipeline: a 5-minute upload goes browser → S3 → media-worker → R2 and plays as adaptive HLS from `media.<domain>`; every beta video is backfilled; Stream code, secrets and webhook are removed.

## Observability with Sentry

Sentry stays the single place for errors, traces, logs and metrics. One trace follows a click through the Worker into the core and down to Postgres and the media-worker job.

| Signal | Edge (Worker, React) | Core and media-worker (Rust) |
| --- | --- | --- |
| Errors | `@sentry/cloudflare`, `@sentry/react`, as today | `sentry` + `sentry-actix`; reported before JSON 500s |
| Tracing | `withSentry`; `sentry-trace` and `baggage` forwarded to the core | `sentry-tracing` turns `tracing` spans into Sentry spans; continues the incoming trace; sqlx queries instrumented |
| Logs | `Sentry.logger.*` + Workers Logs | `tracing` JSON to stdout (CloudWatch Logs); `sentry-tracing` sends `warn`/`error` as logs |
| Metrics | `Sentry.metrics.*` | Emitted as span attributes / structured logs until the Rust SDK supports the metrics we need (checked in 5.1) |
| Crons | — | Sentry cron monitor `reconcile-videos` around the nightly task |
| Replays | On error only | — |

**Privacy:** no PII anywhere: user id only, never email or free text. The JS SDKs keep `dataCollection` off and run `packages/shared/src/sentry-scrub.ts`. The Rust SDK runs with `send_default_pii: false`, and its `before_send` drops cookies, `Authorization`, `X-Edge-Signature` and query strings. Its scrubber is tested against the same vectors (`packages/shared/fixtures/sentry-scrub.json`).

**Custom spans:** `stream.create_upload`, `job.<kind>` (attribute `video.id`), `stats.flush`, `media.transcode`, `media.upload_r2`, `edge.core_call`.

| Metric | Emitted in | Answers |
| --- | --- | --- |
| `upload.started` | core | How many uploads begin |
| `upload.ready` / `upload.failed` | core (job) / media-worker | Upload success rate |
| `video.processing_time` | core / media-worker | Time from upload to ready |
| `webhook.signature_invalid` | Worker | Spoofed webhooks (until Phase 7) |
| `edge.signature_invalid` | core | Calls that didn't come from our Worker |
| `edge.core_latency` | Worker | Cost of the edge → core hop |
| `video.view_recorded`, `stats.flush_rows` | core | Views accepted, flush size |
| `job.lag` | core | Time from enqueue to claim |
| `auth.login_failed` | core | Brute-force attempts |
| `upload.client_duration`, `player.start_time` | React | What creators and viewers feel |

**Alerts** (Phase 6, [SentrySetup.md](SentrySetup.md)): new production issue; `/api` error rate > 2% for 5 min; p95 `GET /api/videos/:id` > 500 ms; `upload.failed` spike; `webhook.signature_invalid` > 0 or `edge.signature_invalid` > 0; missed `reconcile-videos` check-in; `job.lag` p95 > 5 min.

**Dashboards:** upload funnel, API p95 per route (edge and core), job lag and processing time, views per hour, edge → core latency.

## Testing

- **Worker (Vitest, Workers runtime):** routes validate, rate-limit, verify Turnstile, use the cache, and call a mocked core client with the right signed request. Purge endpoint signature checks.
- **Core (`cargo test`):** `spawn_app()` starts the app on a random port with a fresh Postgres database per test (named by UUID, migrations applied). `wiremock` mocks Stream and the Worker purge endpoint. The current Vitest cases are ported to cover status transitions, idempotency (repeat likes, redelivered stream events, re-run jobs) and ownership (a second user gets 404 and nothing changes). Recorded Stream webhook payloads stay as fixtures.
- **Shared vectors:** `packages/shared/fixtures/*.json` lists valid and invalid inputs for each schema (handles, titles, comments, …). Zod tests and the Rust domain-type tests both read them, so edge and core validation can't drift.
- **Media-worker (Phase 7):** a test clip generated with `ffmpeg -f lavfi testsrc` and MinIO as both S3 and R2. Covers the ladder, the duration cap, a corrupt input, and a lease expiring mid-job.
- **E2E (Playwright):** the same journey against local (Worker + compose) or stage.

## Costs and risks

**Cost drivers** (check current pricing before launch)

- **Cloudflare:** Workers Paid (base fee), KV, R2 storage (no egress), Stream until Phase 7 (minutes stored + delivered, the reason for Phase 7).
- **AWS:**
  - ECS Fargate tasks: core ×2, cloudflared ×2, media-worker on demand.
  - RDS (Multi-AZ in production).
  - S3 storage for originals.
  - NAT gateway: an hourly fee plus a per-GB processing fee.
  - Internet egress, paid **once per rendition** when the media-worker uploads to R2. `sa-east-1` prices egress, Fargate and RDS higher than US regions, so these numbers are checked against `sa-east-1` pricing before Phase 7.
- **Egress levers:**
  - The media-worker runs in public subnets with public IPs, so its R2 uploads skip the NAT processing fee.
  - S3 reads go through a free S3 gateway VPC endpoint.
  - The ladder stays at three renditions.
- **Sentry:** billed by volume; sample rates are tuned per environment.

**Risks and mitigations**

| Risk | Mitigation |
| --- | --- |
| Extra latency on the edge → core hop | KV cache for public reads; core region near the main audience; `edge.core_latency` metric and alert; Smart Placement not needed since the Worker holds no data |
| Core unreachable (tunnel or AWS outage) | Two cloudflared replicas and two core tasks in two AZs; cached public pages keep serving; health checks; the Worker returns a clear 503 |
| Edge and core validation drift | Shared test vectors in both test suites; core validates everything again |
| Contract drift between the Worker and the core | Generated `core-client` committed and checked in CI; additive-only changes per release |
| Spoofed requests to the core | No public ingress (tunnel only) plus HMAC edge signature with timestamp |
| AWS egress for renditions | Paid once per rendition; public-subnet media-worker; ladder capped; review at 1 TB/month |
| Cost of ffmpeg compute spikes | Upload caps (15 min per video, 2 h per creator); bounded media-worker task count; jobs queue instead of failing |
| Malicious media files | ffprobe checks, sandboxed ffmpeg, read-only container, timeouts |
| Job loss or double processing | Leases + `SKIP LOCKED`, idempotent handlers, max attempts, reconcile |
| Lock-in drifting back in | Core uses only containers, Postgres, the S3 API and env vars; no AWS-only APIs in application code |
| Copyright or illegal uploads | Report button + takedown ([Moderation.md](Moderation.md)); takedown contact published before the beta |

## Decisions

Architecture decisions are recorded in [docs/adr](adr/):

- [0001 Hybrid edge (Cloudflare) + core (AWS)](adr/0001-hybrid-edge-core.md)
- [0002 Rust core: actix-web + sqlx, following Zero To Production](adr/0002-rust-actix-sqlx-core.md)
- [0003 OpenAPI contract between the Worker and the core](adr/0003-edge-core-openapi-contract.md)
- [0004 Postgres as the job queue](adr/0004-postgres-job-queue.md)
- [0005 Own media pipeline: originals in S3, outputs in R2](adr/0005-media-pipeline-s3-to-r2.md)
- [0006 AWS region sa-east-1; Terraform for AWS, existing tools for Cloudflare](adr/0006-aws-region-and-iac.md)

## Post-MVP backlog

- Live streaming and chat (WebSockets at the edge, core-backed)
- Private videos with signed playback URLs (signed tokens checked by a Worker in front of `media.<domain>`)
- Auto-captions and tags; semantic search and related videos (pgvector in the core)
- Notifications for new uploads (a `notify` job + email provider)
- Playlists, comment replies, watch history, creator analytics
- Monetization with an external payment provider
