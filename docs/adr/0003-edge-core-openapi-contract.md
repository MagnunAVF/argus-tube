# 0003 OpenAPI contract between the Worker and the core

Status: accepted · Dec 8, 2026

## Context

Until now, types flowed from the Hono app to the SPA through `hc<AppType>`, with no codegen. With a Rust core, types can't flow from Rust to TypeScript the same way.

## Decision

- The browser → Worker contract is unchanged: the SPA calls the API only through `hc<AppType>`.
- The core describes its API with `utoipa`, which produces `apps/core/openapi.json`. `openapi-typescript` generates `packages/core-client`, and the Worker calls the core with `openapi-fetch`. Hono handlers return the generated response types, so `AppType` still carries them to the SPA.
- This boundary is the only place codegen is allowed. The spec and generated types are committed, and CI regenerates them and fails if they differ.
- Input rules are enforced on both sides: Zod at the edge (shared with the React forms) and domain types in the core. `packages/shared/fixtures/*.json` holds shared valid and invalid test vectors that both test suites run.
- Changes must be additive within a release, because the core deploys before the Worker.

## Consequences

- One generation step (`pnpm gen:core-client`) when a core route changes.
- Validation is duplicated by design. The shared vectors catch drift.
