# 0006 AWS region sa-east-1; Terraform for AWS, existing tools for Cloudflare

Status: accepted · Dec 8, 2026

## Context

The core moves to AWS ([ADR 0001](0001-hybrid-edge-core.md)). We need a region and a way to manage infrastructure. Cloudflare is already managed with `wrangler.jsonc`, `scripts/setup-cloudflare.sh` and documented dashboard steps, and that works.

## Decision

- **Region:** `sa-east-1` (São Paulo) for every AWS resource in stage and production. It is close to the main audience and to Cloudflare's São Paulo location, so the edge → core hop and uploads to S3 stay short, and the data stays in Brazil.
- **Terraform for AWS only,** in `infra/`:
  - `infra/bootstrap` (applied once): the state bucket (S3 backend with native lock file, versioned, encrypted), the ECR repositories shared by both environments (images promoted by git sha), and the GitHub OIDC deploy role.
  - `infra/modules/`: network, database, core-service, storage, media-worker.
  - `infra/envs/stage` and `infra/envs/production`: one root module and state per environment.
- **Terraform in CI:** PRs that touch `infra/` run `fmt -check`, `validate` and `plan`. `apply` runs from a manual workflow per environment, gated by GitHub environment approval.
- **App deploys don't run Terraform.** They register a new task definition revision with the new image and roll the ECS service. Terraform ignores the image field so the two don't fight.
- **Cloudflare keeps its current tools:** `wrangler.jsonc` (Worker bindings), `scripts/setup-cloudflare.sh` (D1, KV, R2, queues), and dashboard steps documented in CloudflareSetup.md (Stream, Turnstile, tunnels, the R2 custom domain). It is not moved to Terraform.
- **Secrets from Cloudflare** (tunnel tokens, R2 S3 credentials) are created with Cloudflare's tools and written to AWS Secrets Manager outside Terraform state. Terraform creates only the empty secret entries.

## Consequences

- `sa-east-1` costs more than US regions (egress, Fargate, RDS). The cost model in the roadmap is checked against `sa-east-1` prices, which matters most for the media-worker's uploads to R2 in Phase 7.
- Every service we use is available in `sa-east-1` (ECS Fargate, RDS for PostgreSQL 16, S3, ECR, Secrets Manager, CloudWatch).
- Infrastructure lives in two places (Terraform for AWS, wrangler and the setup script for Cloudflare). The handoff points (tunnel token, R2 credentials, `CORE_URL`) are listed in AwsSetup.md when it's written in Phase 5.
- No long-lived AWS keys exist in GitHub: CI assumes the deploy role through OIDC.
