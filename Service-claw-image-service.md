# claw-image-service

Rendered from `.ai/manifests/` on every publish. Rules for this service: [CLAUDE.md](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/CLAUDE.md) · guide: [service guide](https://github.com/ihabkhaled/ClawAI/blob/main/docs/04-backend/service-guide-image.md).

| Property | Value |
| --- | --- |
| Directory | [apps/claw-image-service](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service) |
| Port | 4012 |
| Database | postgresql |
| Test files | 134 (vitest) |
| Internal packages | @claw/shared-auth, @claw/shared-constants, @claw/shared-convert, @claw/shared-entitlements, @claw/shared-rabbitmq, @claw/shared-settings, @claw/shared-settings-nest, @claw/shared-types, @claw/shared-utilities |

## Persistence models

- `AudioGeneration`
- `AudioGenerationAsset`
- `ImageGeneration`
- `ImageGenerationAsset`
- `ImageGenerationEvent`
- `PaygPendingFinalize`
- `TunableSetting`
- `TunableSettingHistory`
- `VideoGeneration`
- `VideoGenerationAsset`
- `VideoProject`
- `VideoShot`

## HTTP API (45)

| Method | Route | Source |
| --- | --- | --- |
| GET | `/audio/:id` | [audio-generation.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/audio-generation/controllers/audio-generation.controller.ts) |
| POST | `/audio/:id/cancel` | [audio-generation.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/audio-generation/controllers/audio-generation.controller.ts) |
| POST | `/audio/:id/retry` | [audio-generation.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/audio-generation/controllers/audio-generation.controller.ts) |
| GET | `/health` | [health.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/health/controllers/health.controller.ts) |
| GET | `/images` | [image-generation.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/image-generation/controllers/image-generation.controller.ts) |
| GET | `/images/:id` | [image-generation.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/image-generation/controllers/image-generation.controller.ts) |
| POST | `/images/:id/cancel` | [image-generation.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/image-generation/controllers/image-generation.controller.ts) |
| POST | `/images/:id/retry` | [image-generation.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/image-generation/controllers/image-generation.controller.ts) |
| POST | `/images/:id/retry-alternate` | [image-generation.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/image-generation/controllers/image-generation.controller.ts) |
| GET | `/internal/audio/:id` | [internal-audio.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/audio-generation/controllers/internal-audio.controller.ts) |
| POST | `/internal/audio/:id/assistant-message` | [internal-audio.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/audio-generation/controllers/internal-audio.controller.ts) |
| POST | `/internal/audio/:id/cancel` | [internal-audio.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/audio-generation/controllers/internal-audio.controller.ts) |
| GET | `/internal/audio/:id/stored-file` | [internal-audio.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/audio-generation/controllers/internal-audio.controller.ts) |
| POST | `/internal/audio/generate` | [internal-audio.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/audio-generation/controllers/internal-audio.controller.ts) |
| GET | `/internal/audio/speech-chain` | [internal-audio-speech-chain.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/audio-generation/controllers/internal-audio-speech-chain.controller.ts) |
| POST | `/internal/content-check` | [internal-content-check.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/content-safety/controllers/internal-content-check.controller.ts) |
| GET | `/internal/images/:generationId` | [internal-image.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/image-generation/controllers/internal-image.controller.ts) |
| POST | `/internal/images/:generationId/assistant-message` | [internal-image.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/image-generation/controllers/internal-image.controller.ts) |
| POST | `/internal/images/:generationId/cancel` | [internal-image.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/image-generation/controllers/internal-image.controller.ts) |
| POST | `/internal/images/:generationId/retry` | [internal-image.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/image-generation/controllers/internal-image.controller.ts) |
| POST | `/internal/images/:generationId/retry-alternate` | [internal-image.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/image-generation/controllers/internal-image.controller.ts) |
| GET | `/internal/images/:generationId/stored-file` | [internal-image.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/image-generation/controllers/internal-image.controller.ts) |
| POST | `/internal/images/generate` | [internal-image.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/image-generation/controllers/internal-image.controller.ts) |
| POST | `/internal/video-projects` | [internal-video-project.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/video-project/controllers/internal-video-project.controller.ts) |
| GET | `/internal/video-projects/:id` | [internal-video-project.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/video-project/controllers/internal-video-project.controller.ts) |
| POST | `/internal/video-projects/:id/assistant-message` | [internal-video-project.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/video-project/controllers/internal-video-project.controller.ts) |
| GET | `/internal/video-projects/by-key` | [internal-video-project.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/video-project/controllers/internal-video-project.controller.ts) |
| GET | `/internal/video-projects/director-limits` | [internal-video-project.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/video-project/controllers/internal-video-project.controller.ts) |
| POST | `/internal/video-projects/preflight` | [internal-video-project.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/video-project/controllers/internal-video-project.controller.ts) |
| GET | `/internal/videos/:generationId` | [internal-video.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/video-generation/controllers/internal-video.controller.ts) |
| POST | `/internal/videos/:generationId/assistant-message` | [internal-video.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/video-generation/controllers/internal-video.controller.ts) |
| POST | `/internal/videos/:generationId/cancel` | [internal-video.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/video-generation/controllers/internal-video.controller.ts) |
| GET | `/internal/videos/:generationId/stored-file` | [internal-video.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/video-generation/controllers/internal-video.controller.ts) |
| POST | `/internal/videos/generate` | [internal-video.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/video-generation/controllers/internal-video.controller.ts) |
| GET | `/metrics` | [metrics.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/metrics/controllers/metrics.controller.ts) |
| GET | `/video-projects` | [video-project.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/video-project/controllers/video-project.controller.ts) |
| GET | `/video-projects/:id` | [video-project.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/video-project/controllers/video-project.controller.ts) |
| GET | `/video-projects/:id/captions` | [video-project.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/video-project/controllers/video-project.controller.ts) |
| POST | `/video-projects/:id/retry` | [video-project.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/video-project/controllers/video-project.controller.ts) |
| POST | `/video-projects/:id/shots/:shotId/retry` | [video-project.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/video-project/controllers/video-project.controller.ts) |
| POST | `/video-projects/:id/start` | [video-project.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/video-project/controllers/video-project.controller.ts) |
| POST | `/video-projects/:id/stop` | [video-project.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/video-project/controllers/video-project.controller.ts) |
| GET | `/videos/:id` | [video-generation.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/video-generation/controllers/video-generation.controller.ts) |
| POST | `/videos/:id/cancel` | [video-generation.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/video-generation/controllers/video-generation.controller.ts) |
| POST | `/videos/:id/retry` | [video-generation.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-image-service/src/modules/video-generation/controllers/video-generation.controller.ts) |

## Events (inferred from source; verify before a critical change)

- Publishes: `image.failed`, `log.server`
- Consumes: `user.deleted`
