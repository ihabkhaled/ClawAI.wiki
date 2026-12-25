# claw-thread-generation-service

Rendered from `.ai/manifests/` on every publish. Rules for this service: [CLAUDE.md](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-thread-generation-service/CLAUDE.md) · guide: [service guide](https://github.com/ihabkhaled/ClawAI/blob/main/docs/04-backend/service-guide-thread-generation.md).

| Property | Value |
| --- | --- |
| Directory | [apps/claw-thread-generation-service](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-thread-generation-service) |
| Port | 4020 |
| Database | postgresql |
| Test files | 121 (vitest) |
| Internal packages | @claw/shared-auth, @claw/shared-constants, @claw/shared-entitlements, @claw/shared-rabbitmq, @claw/shared-settings, @claw/shared-settings-nest, @claw/shared-types, @claw/shared-utilities |

## Persistence models

- `ThreadDeletedAccount`
- `ThreadGenerationAttempt`
- `ThreadGenerationCheckpoint`
- `ThreadGenerationJob`
- `ThreadGenerationStep`
- `ThreadGenerationWorkerSlot`
- `ThreadModelCommunication`
- `ThreadRevisionDraft`
- `TunableSetting`
- `TunableSettingHistory`

## HTTP API (11)

| Method | Route | Source |
| --- | --- | --- |
| GET | `/health` | [health.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-thread-generation-service/src/modules/health/controllers/health.controller.ts) |
| POST | `/internal/threads/format-preview` | [format-preview-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-thread-generation-service/src/modules/generation/controllers/format-preview-internal.controller.ts) |
| POST | `/internal/threads/generations` | [generation-jobs-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-thread-generation-service/src/modules/generation/controllers/generation-jobs-internal.controller.ts) |
| POST | `/internal/threads/generations/:jobId/cancel` | [generation-jobs-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-thread-generation-service/src/modules/generation/controllers/generation-jobs-internal.controller.ts) |
| POST | `/internal/threads/generations/:jobId/delete` | [generation-jobs-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-thread-generation-service/src/modules/generation/controllers/generation-jobs-internal.controller.ts) |
| POST | `/internal/threads/generations/:jobId/owner-state` | [generation-jobs-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-thread-generation-service/src/modules/generation/controllers/generation-jobs-internal.controller.ts) |
| POST | `/internal/threads/generations/:jobId/progress` | [generation-jobs-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-thread-generation-service/src/modules/generation/controllers/generation-jobs-internal.controller.ts) |
| POST | `/internal/threads/generations/:jobId/retry` | [generation-jobs-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-thread-generation-service/src/modules/generation/controllers/generation-jobs-internal.controller.ts) |
| GET | `/internal/threads/generations/model-health` | [generation-jobs-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-thread-generation-service/src/modules/generation/controllers/generation-jobs-internal.controller.ts) |
| POST | `/internal/threads/generations/revision-reviews` | [generation-jobs-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-thread-generation-service/src/modules/generation/controllers/generation-jobs-internal.controller.ts) |
| GET | `/metrics` | [metrics.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-thread-generation-service/src/modules/metrics/controllers/metrics.controller.ts) |

## Events (inferred from source; verify before a critical change)

- Publishes: `threads.generation_completed`, `threads.generation_failed`, `threads.generation_requested`
- Consumes: `user.deleted`
