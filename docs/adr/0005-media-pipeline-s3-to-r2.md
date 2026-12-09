# 0005 Own media pipeline: originals in S3, outputs in R2

Status: accepted · Dec 8, 2026 · implemented in Phase 5, milestone 5.4, before the public beta ([ADR 0007](0007-drop-stream-before-beta.md))

## Context

Cloudflare Stream bills minutes stored and minutes delivered, and delivery grows with every viewer. We want to keep the originals, control encoding, and serve viewers without egress fees.

## Decision

- **Originals:** the browser uploads directly to an S3 bucket in the core's AWS region with presigned multipart URLs (`@uppy/aws-s3`, resumable). Bytes never pass through the Worker or the core API.
- **Processing:** a Rust `media-worker` on ECS claims `transcode` and `image_variants` jobs. It reads originals from S3 in the same region (free through the S3 gateway endpoint) and runs `ffprobe` checks plus `ffmpeg` to produce HLS (CMAF, H.264 + AAC, 360/720/1080p, never above the source resolution) and thumbnails. Images go through libvips to WebP variants.
- **Outputs:** the media-worker writes results straight to R2 through the S3 API. Viewers fetch them from `media.<domain>` (R2 custom domain + Cloudflare CDN) with hls.js. Viewer traffic never touches AWS.
- **Takedown:** delete the R2 renditions and purge the CDN prefix, keeping the original in S3. Restore re-transcodes.
- **ffmpeg sandboxing:** it runs on untrusted input with `-protocol_whitelist file`, timeouts, a scratch directory per job, and a non-root, read-only container.
- **No backfill:** the pipeline ships before the beta, so no production video lives on Stream. Stream is removed at the Phase 5 cutover ([ADR 0007](0007-drop-stream-before-beta.md)).

## Consequences

- AWS internet egress is paid once per rendition (core → R2), not per view. The media-worker runs in public subnets to avoid NAT processing fees.
- We own encoding quality, failures and capacity. Caps (15 min per video, 2 h per creator) and a bounded worker count keep compute in check.
- Stream's cross-environment webhook routing goes away, and each environment owns its own buckets.
- Local development runs the whole pipeline with MinIO as S3 and R2.
