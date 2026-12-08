# 0004 Postgres as the job queue

Status: accepted · Dec 8, 2026

## Context

Cloudflare Queues carried Stream webhook events, and a Durable Object buffered view counts. The core needs async work (Stream events, cache purges, transcodes, image variants, media deletion) without tying itself to a provider's queue (for example SQS).

## Decision

- A `jobs` table in the core's Postgres: `kind`, `payload jsonb`, `status`, `attempts`, `max_attempts`, `run_after`, `locked_until`, `last_error`. This follows the `issue_delivery_queue` pattern from *Zero To Production*.
- Workers claim one job at a time with `FOR UPDATE SKIP LOCKED` and hold a lease (`locked_until`) that is renewed by a heartbeat. Expired leases are re-claimed. Failures back off and retry up to `max_attempts`, then the job is `failed`.
- A job is enqueued in the same transaction as the state change that causes it (transactional outbox), so a job can't be lost or exist without its cause.
- Every handler is idempotent.
- Singleton periodic tasks (reconcile, view flush) run in every core task under `pg_try_advisory_lock`.
- Views: `video_views (video_id, viewer_key)` with `ON CONFLICT DO NOTHING`, plus a 60 s flush into `videos.view_count`.

## Consequences

- No extra infrastructure. Jobs are queryable and testable with plain SQL.
- Throughput is bounded by Postgres, which is ample at our scale. Revisit if `job.lag` grows.
