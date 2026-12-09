# 0001 Hybrid edge (Cloudflare) + core (AWS)

Status: accepted · Dec 8, 2026

## Context

The MVP runs 100% on Cloudflare (Workers, D1, KV, R2, Queues, Durable Objects, Stream). Before the public beta we want lower costs (mainly Stream) and a core that isn't tied to one provider's runtime, without giving up Cloudflare's edge: CDN, rate limiting, Turnstile, caching and zero-egress R2.

## Decision

- Cloudflare keeps the edge: the React SPA and the Hono Worker (as an edge gateway: validation, rate limits, Turnstile, KV cache, routing to the core), DNS, and the CDN for media on R2.
- The application core moves to AWS: a Rust API, Postgres (RDS), background jobs, scheduled tasks, and video and image processing, all running as containers on ECS Fargate.
- The core has no public ingress. The Worker reaches it through Cloudflare Tunnel, and every request carries an HMAC edge signature.
- The core uses only commodity building blocks (containers, Postgres, the S3 API, env vars). Application code never calls an AWS-only service, so moving to another provider is an infrastructure change.
- Production is not launched yet, so we migrate before the public beta (no production data to move).

## Consequences

- Every non-cached API call gets one extra hop (edge → core). We measure it (`edge.core_latency`) and keep public reads in KV.
- Two deploy targets (wrangler and ECS) and two sets of secrets (wrangler and AWS Secrets Manager).
- D1, Queues, the `VideoStats` Durable Object and (per [ADR 0007](0007-drop-stream-before-beta.md)) Stream are removed. Postgres gives us real transactions in place of `db.batch()`.
- The rule "one Worker, no second deployable" becomes "one edge Worker plus a core with no public ingress".
