# claw-file-generation-service

Rendered from `.ai/manifests/` on every publish. Rules for this service: [CLAUDE.md](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-generation-service/CLAUDE.md) · guide: [service guide](https://github.com/ihabkhaled/ClawAI/blob/main/docs/04-backend/service-guide-file-generation.md).

| Property | Value |
| --- | --- |
| Directory | [apps/claw-file-generation-service](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-generation-service) |
| Port | 4013 |
| Database | postgresql |
| Test files | 64 (vitest) |
| Internal packages | @claw/shared-auth, @claw/shared-constants, @claw/shared-entitlements, @claw/shared-output-verify, @claw/shared-rabbitmq, @claw/shared-settings, @claw/shared-settings-nest, @claw/shared-types, @claw/shared-utilities |

## Persistence models

- `FileGeneration`
- `FileGenerationAsset`
- `FileGenerationEvent`
- `TunableSetting`
- `TunableSettingHistory`

## HTTP API (13)

| Method | Route | Source |
| --- | --- | --- |
| GET | `/file-generations` | [file-generation.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-generation-service/src/modules/file-generation/controllers/file-generation.controller.ts) |
| GET | `/file-generations/:id` | [file-generation.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-generation-service/src/modules/file-generation/controllers/file-generation.controller.ts) |
| GET | `/file-generations/:id/assets/:assetId/download` | [file-generation.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-generation-service/src/modules/file-generation/controllers/file-generation.controller.ts) |
| POST | `/file-generations/:id/rebuild` | [file-generation.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-generation-service/src/modules/file-generation/controllers/file-generation.controller.ts) |
| POST | `/file-generations/:id/retry` | [file-generation.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-generation-service/src/modules/file-generation/controllers/file-generation.controller.ts) |
| POST | `/file-generations/export` | [file-generation.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-generation-service/src/modules/file-generation/controllers/file-generation.controller.ts) |
| GET | `/health` | [health.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-generation-service/src/modules/health/controllers/health.controller.ts) |
| GET | `/internal/file-generations/:generationId` | [internal-file-generation.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-generation-service/src/modules/file-generation/controllers/internal-file-generation.controller.ts) |
| POST | `/internal/file-generations/:generationId/retry` | [internal-file-generation.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-generation-service/src/modules/file-generation/controllers/internal-file-generation.controller.ts) |
| GET | `/internal/file-generations/by-reservation/:reservationId` | [internal-file-generation.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-generation-service/src/modules/file-generation/controllers/internal-file-generation.controller.ts) |
| POST | `/internal/file-generations/generate` | [internal-file-generation.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-generation-service/src/modules/file-generation/controllers/internal-file-generation.controller.ts) |
| POST | `/internal/file-generations/render-pdf` | [internal-file-generation.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-generation-service/src/modules/file-generation/controllers/internal-file-generation.controller.ts) |
| GET | `/metrics` | [metrics.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-file-generation-service/src/modules/metrics/controllers/metrics.controller.ts) |

## Events (inferred from source; verify before a critical change)

- Publishes: `log.server`
- Consumes: `user.deleted`
