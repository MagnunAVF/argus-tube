# 0007 Drop Stream before the beta: own pipeline in Phase 5, no Rust port

Status: accepted · Dec 8, 2026 · amends [0005](0005-media-pipeline-s3-to-r2.md) (timing) and the Phase 5 plan

## Context

The first hybrid plan ported the Stream integration to the Rust core in Phase 5 (direct uploads, webhook forwarding, a `stream_event` job, cross-environment webhook relay), launched the beta on Stream, and only then replaced Stream with our own pipeline in Phase 7, including a backfill of the beta's videos.

That meant building Stream support twice (once in the Worker, once in the core) just to throw it away, plus a backfill and a second migration of the upload and playback paths after launch. No production video exists yet, and stage's Stream videos are test data.

## Decision

- The core never talks to Stream. The media pipeline from [ADR 0005](0005-media-pipeline-s3-to-r2.md) (presigned multipart to S3, a Rust media-worker on ECS Fargate in `sa-east-1` running ffmpeg and libvips, renditions written to R2 and served from `media.<domain>`) is built in Phase 5, milestone 5.4, before the public beta.
- Phase 7 is folded into Phase 5. The public beta (Phase 6) launches on our own pipeline.
- No more work goes into Stream. Phase 0 creates, renames and repoints nothing on Stream; it only copies the existing `STREAM_*` secret values to the renamed Workers, because `wrangler deploy` requires them. Stage uploads are out of scope from Phase 0 until 5.4 replaces them.
- At the cutover (5.6), Stream is removed completely: the Worker's Stream code and webhook route, the `STREAM_*` secrets, the account webhook, the API tokens, and every video in the library. Nothing is backfilled.

## Consequences

- Phase 5 grows (estimated 10 weeks instead of 7), but the total to a beta on our own pipeline shrinks: no Stream port, no cross-environment relay, no backfill, no second switch of the upload and player code after launch.
- The beta waits for the media pipeline. 5.4 ships the minimal version first (one ladder, thumbnails, the duration cap); improvements come after launch.
- Local development needs no remote media service: MinIO stands in for S3 and R2, and the media-worker runs ffmpeg locally.
- Encoding failures, capacity and costs are ours from day one of the beta, covered by the caps, the bounded media-worker count, and the `job.lag` and `upload.failed` alerts.
