# 0002 Rust core: actix-web + sqlx, following Zero To Production

Status: accepted · Dec 8, 2026

## Context

The core needs a fast, memory-safe language that also suits the media worker (process control, streaming I/O). We want a proven project structure rather than inventing one.

## Decision

Rust, structured after *Zero To Production in Rust* (LukeMathWalker/zero-to-production):

- `actix-web`. `startup.rs` builds an `Application` from a `TcpListener`, so tests can bind random ports.
- `sqlx` against Postgres: compile-time checked queries, migrations in `apps/core/migrations`, and offline metadata (`.sqlx/`) committed and checked in CI.
- The `config` crate: `base.yaml` plus an environment file plus `APP__*` env vars. Secrets are `secrecy::SecretString`.
- Parse-don't-validate domain types for every input.
- `tracing` with JSON logs, request ids from `TracingLogger`, and Sentry through `sentry-actix` and `sentry-tracing`.
- Argon2id for passwords.
- Integration tests in `tests/api/` via `spawn_app()`: random port, a fresh database per test, and `wiremock` for external HTTP.
- A multi-stage Docker build with `cargo-chef`.

## Consequences

- Two languages in the repo (TypeScript at the edge, Rust in the core). CI runs both toolchains.
- Business rules from the Worker are ported to Rust. The Vitest cases are ported as Rust integration tests so behavior carries over.
- axum was considered. actix-web was chosen to match the reference project.
