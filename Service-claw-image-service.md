# claw-image-service

Rendered from `.ai/manifests/` on every publish. Rules for this service: [CLAUDE.md](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/CLAUDE.md) · guide: [service guide](https://github.com/ihabkhaled/ClawAI/blob/main/docs/04-backend/service-guide-image.md).

| Property | Value |
| --- | --- |
| Directory | [apps/claw-image-service](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service) |
| Port | 4012 |
| Database | postgresql |
| Test files | 48 (vitest) |
| Internal packages | @claw/shared-auth, @claw/shared-constants, @claw/shared-entitlements, @claw/shared-rabbitmq, @claw/shared-types, @claw/shared-utilities |

## Persistence models

- `ImageGeneration`
- `ImageGenerationAsset`
- `ImageGenerationEvent`
- `VideoGeneration`
- `VideoGenerationAsset`

## HTTP API (18)

| Method | Route | Source |
| --- | --- | --- |
| GET | `/health` | [health.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/health/controllers/health.controller.ts) |
| GET | `/images` | [image-generation.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/image-generation/controllers/image-generation.controller.ts) |
| GET | `/images/:id` | [image-generation.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/image-generation/controllers/image-generation.controller.ts) |
| POST | `/images/:id/cancel` | [image-generation.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/image-generation/controllers/image-generation.controller.ts) |
| POST | `/images/:id/retry` | [image-generation.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/image-generation/controllers/image-generation.controller.ts) |
| POST | `/images/:id/retry-alternate` | [image-generation.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/image-generation/controllers/image-generation.controller.ts) |
| GET | `/internal/images/:generationId` | [internal-image.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/image-generation/controllers/internal-image.controller.ts) |
| POST | `/internal/images/:generationId/assistant-message` | [internal-image.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/image-generation/controllers/internal-image.controller.ts) |
| POST | `/internal/images/:generationId/retry` | [internal-image.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/image-generation/controllers/internal-image.controller.ts) |
| POST | `/internal/images/:generationId/retry-alternate` | [internal-image.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/image-generation/controllers/internal-image.controller.ts) |
| POST | `/internal/images/generate` | [internal-image.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/image-generation/controllers/internal-image.controller.ts) |
| GET | `/internal/videos/:generationId` | [internal-video.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/video-generation/controllers/internal-video.controller.ts) |
| POST | `/internal/videos/:generationId/assistant-message` | [internal-video.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/video-generation/controllers/internal-video.controller.ts) |
| POST | `/internal/videos/generate` | [internal-video.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/video-generation/controllers/internal-video.controller.ts) |
| GET | `/metrics` | [metrics.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/metrics/controllers/metrics.controller.ts) |
| GET | `/videos/:id` | [video-generation.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/video-generation/controllers/video-generation.controller.ts) |
| POST | `/videos/:id/cancel` | [video-generation.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/video-generation/controllers/video-generation.controller.ts) |
| POST | `/videos/:id/retry` | [video-generation.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/video-generation/controllers/video-generation.controller.ts) |

## Events (inferred from source; verify before a critical change)

- Publishes: `image.failed`, `log.server`
- Consumes: none found
