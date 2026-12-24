# claw-file-service

Rendered from `.ai/manifests/` on every publish. Rules for this service: [CLAUDE.md](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/CLAUDE.md) · guide: [service guide](https://github.com/ihabkhaled/ClawAI/blob/main/docs/04-backend/service-guide-file.md).

| Property | Value |
| --- | --- |
| Directory | [apps/claw-file-service](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service) |
| Port | 4006 |
| Database | postgresql |
| Test files | 211 (vitest) |
| Internal packages | @claw/shared-auth, @claw/shared-constants, @claw/shared-convert, @claw/shared-entitlements, @claw/shared-output-verify, @claw/shared-rabbitmq, @claw/shared-settings, @claw/shared-settings-nest, @claw/shared-types, @claw/shared-utilities |

## Persistence models

- `DeletedAccount`
- `File`
- `FileChunk`
- `PaygPendingFinalize`
- `PublishedArtifact`
- `TranscriptionPlatformCost`
- `TunableSetting`
- `TunableSettingHistory`

## HTTP API (55)

| Method | Route | Source |
| --- | --- | --- |
| GET | `/artifacts` | [artifacts.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/artifacts/controllers/artifacts.controller.ts) |
| POST | `/artifacts` | [artifacts.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/artifacts/controllers/artifacts.controller.ts) |
| DELETE | `/artifacts/:id` | [artifacts.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/artifacts/controllers/artifacts.controller.ts) |
| GET | `/files` | [files.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files.controller.ts) |
| DELETE | `/files/:id` | [files.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files.controller.ts) |
| GET | `/files/:id` | [files.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files.controller.ts) |
| GET | `/files/:id/archive-entries` | [file-archive.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/file-archive.controller.ts) |
| POST | `/files/:id/archive-password` | [file-archive.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/file-archive.controller.ts) |
| GET | `/files/:id/chunks` | [files.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files.controller.ts) |
| POST | `/files/:id/processing/cancel` | [files.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files.controller.ts) |
| GET | `/files/admin/transcription-costs` | [transcription-costs-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/transcription-costs-admin.controller.ts) |
| GET | `/files/download/:id` | [files.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files.controller.ts) |
| POST | `/files/extract-text` | [files.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files.controller.ts) |
| POST | `/files/transcribe-text` | [files.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files.controller.ts) |
| POST | `/files/upload` | [files.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files.controller.ts) |
| DELETE | `/files/upload/chunked/:uploadId` | [files.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files.controller.ts) |
| POST | `/files/upload/chunked/:uploadId/chunks/:index` | [files.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files.controller.ts) |
| POST | `/files/upload/chunked/:uploadId/complete` | [files.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files.controller.ts) |
| GET | `/files/upload/chunked/:uploadId/status` | [files.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files.controller.ts) |
| POST | `/files/upload/chunked/init` | [files.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files.controller.ts) |
| GET | `/health` | [health.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/health/controllers/health.controller.ts) |
| POST | `/internal/file-manage/delete-confirm` | [file-manage-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/file-manage/controllers/file-manage-internal.controller.ts) |
| POST | `/internal/file-manage/delete-preview` | [file-manage-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/file-manage/controllers/file-manage-internal.controller.ts) |
| POST | `/internal/file-manage/search` | [file-manage-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/file-manage/controllers/file-manage-internal.controller.ts) |
| DELETE | `/internal/files/:id` | [files-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files-internal.controller.ts) |
| POST | `/internal/files/:id/archive-operation` | [files-archive-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files-archive-internal.controller.ts) |
| GET | `/internal/files/:id/archive-state` | [files-archive-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files-archive-internal.controller.ts) |
| GET | `/internal/files/:id/cells` | [files-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files-internal.controller.ts) |
| GET | `/internal/files/:id/chunks` | [files-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files-internal.controller.ts) |
| GET | `/internal/files/:id/content` | [files-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files-internal.controller.ts) |
| GET | `/internal/files/:id/ingestion-state` | [files-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files-internal.controller.ts) |
| POST | `/internal/files/:id/video-frames` | [files-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files-internal.controller.ts) |
| POST | `/internal/files/compose` | [compose-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/compose/controllers/compose-internal.controller.ts) |
| GET | `/internal/files/compose/capabilities` | [compose-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/compose/controllers/compose-internal.controller.ts) |
| POST | `/internal/files/compose/stop` | [compose-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/compose/controllers/compose-internal.controller.ts) |
| POST | `/internal/files/deliver` | [files-link-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files-link-internal.controller.ts) |
| GET | `/internal/files/download-internal/:id` | [files-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files-internal.controller.ts) |
| GET | `/internal/files/download/:id` | [files-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files-internal.controller.ts) |
| GET | `/internal/files/metadata-internal/:id` | [files-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files-internal.controller.ts) |
| POST | `/internal/files/publish-copy` | [files-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files-internal.controller.ts) |
| DELETE | `/internal/files/published-copy/:id` | [files-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files-internal.controller.ts) |
| POST | `/internal/files/scan` | [files-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files-internal.controller.ts) |
| POST | `/internal/files/scan-stream` | [files-scan-stream.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files-scan-stream.controller.ts) |
| POST | `/internal/files/store-generated-audio` | [files-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files-internal.controller.ts) |
| POST | `/internal/files/store-generated-video` | [files-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files-internal.controller.ts) |
| POST | `/internal/files/store-generated-video-stream` | [files-generated-video-stream.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files-generated-video-stream.controller.ts) |
| POST | `/internal/files/store-image` | [files-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files-internal.controller.ts) |
| POST | `/internal/files/transcribe-chunk` | [files-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files-internal.controller.ts) |
| POST | `/internal/files/transcribe-media` | [files-media-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files-media-internal.controller.ts) |
| POST | `/internal/files/transform` | [file-transform-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/file-transform/controllers/file-transform-internal.controller.ts) |
| GET | `/internal/files/transform/capabilities` | [file-transform-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/file-transform/controllers/file-transform-internal.controller.ts) |
| GET | `/internal/files/transform/finished` | [file-transform-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/file-transform/controllers/file-transform-internal.controller.ts) |
| POST | `/internal/files/upload-internal` | [files-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/files/controllers/files-internal.controller.ts) |
| GET | `/metrics` | [metrics.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/metrics/controllers/metrics.controller.ts) |
| GET | `/public/artifacts/:publicId` | [public-artifacts.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-service/src/modules/artifacts/controllers/public-artifacts.controller.ts) |

## Events (inferred from source; verify before a critical change)

- Publishes: `file.archive_expanded`, `file.chunked`, `file.deleted`, `file.downloaded`, `file.extraction_failed`, `file.failed`, `file.ocr_completed`, `file.ocr_failed`, `file.ocr_started`, `file.retention_expired`, `file.transcribe_completed`, `file.transcribe_failed`, `file.transcribe_requested`, `file.upload_completed`, `file.upload_started`, `file.uploaded`, `file.video_process_completed`, `file.video_process_failed`, `file.video_process_requested`, `log.server`
- Consumes: `user.deleted`
