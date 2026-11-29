# claw-llamacpp-service

Rendered from `.ai/manifests/` on every publish. Rules for this service: [CLAUDE.md](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-llamacpp-service/CLAUDE.md) · guide: [service guide](https://github.com/ihabkhaled/ClawAI/blob/main/docs/04-backend/service-guide-llamacpp.md).

| Property | Value |
| --- | --- |
| Directory | [apps/claw-llamacpp-service](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-llamacpp-service) |
| Port | 4017 |
| Database | postgresql |
| Test files | 26 (vitest) |
| Internal packages | @claw/shared-auth, @claw/shared-constants, @claw/shared-entitlements, @claw/shared-rabbitmq, @claw/shared-types, @claw/shared-utilities |

## Persistence models

- `BinaryRelease`
- `FrontierCatalogEntry`
- `HardwareSnapshot`
- `ModelLoadEvent`
- `PreflightOverrideAudit`
- `PullJob`
- `RuntimeConfig`

## HTTP API (26)

| Method | Route | Source |
| --- | --- | --- |
| GET | `/catalog` | [catalog.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-llamacpp-service/src/modules/catalog/controllers/catalog.controller.ts) |
| GET | `/catalog/:id` | [catalog.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-llamacpp-service/src/modules/catalog/controllers/catalog.controller.ts) |
| POST | `/catalog/:id/pull` | [pull-jobs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-llamacpp-service/src/modules/pull-jobs/controllers/pull-jobs.controller.ts) |
| POST | `/catalog/hf-auto-sync` | [catalog.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-llamacpp-service/src/modules/catalog/controllers/catalog.controller.ts) |
| POST | `/catalog/hf-import` | [catalog.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-llamacpp-service/src/modules/catalog/controllers/catalog.controller.ts) |
| GET | `/catalog/hf-models/:author/:name` | [catalog.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-llamacpp-service/src/modules/catalog/controllers/catalog.controller.ts) |
| GET | `/catalog/hf-search` | [catalog.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-llamacpp-service/src/modules/catalog/controllers/catalog.controller.ts) |
| POST | `/catalog/refresh` | [catalog.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-llamacpp-service/src/modules/catalog/controllers/catalog.controller.ts) |
| GET | `/hardware` | [hardware.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-llamacpp-service/src/modules/hardware/controllers/hardware.controller.ts) |
| POST | `/hardware/refresh` | [hardware.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-llamacpp-service/src/modules/hardware/controllers/hardware.controller.ts) |
| GET | `/health` | [health.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-llamacpp-service/src/modules/health/controllers/health.controller.ts) |
| GET | `/internal/llamacpp/loaded-snapshot` | [catalog-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-llamacpp-service/src/modules/catalog/controllers/catalog-internal.controller.ts) |
| PUT | `/models/:id/config` | [models-lifecycle.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-llamacpp-service/src/modules/models-lifecycle/controllers/models-lifecycle.controller.ts) |
| POST | `/models/:id/load` | [models-lifecycle.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-llamacpp-service/src/modules/models-lifecycle/controllers/models-lifecycle.controller.ts) |
| POST | `/models/:id/unload` | [models-lifecycle.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-llamacpp-service/src/modules/models-lifecycle/controllers/models-lifecycle.controller.ts) |
| DELETE | `/models/:id/weights` | [models-lifecycle.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-llamacpp-service/src/modules/models-lifecycle/controllers/models-lifecycle.controller.ts) |
| GET | `/models/loaded` | [models-lifecycle.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-llamacpp-service/src/modules/models-lifecycle/controllers/models-lifecycle.controller.ts) |
| GET | `/pull-jobs` | [pull-jobs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-llamacpp-service/src/modules/pull-jobs/controllers/pull-jobs.controller.ts) |
| DELETE | `/pull-jobs/:id` | [pull-jobs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-llamacpp-service/src/modules/pull-jobs/controllers/pull-jobs.controller.ts) |
| GET | `/pull-jobs/:id` | [pull-jobs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-llamacpp-service/src/modules/pull-jobs/controllers/pull-jobs.controller.ts) |
| POST | `/pull-jobs/:id/retry` | [pull-jobs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-llamacpp-service/src/modules/pull-jobs/controllers/pull-jobs.controller.ts) |
| GET | `/runtime-progress/probe` | [runtime-progress.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-llamacpp-service/src/modules/runtime-progress/controllers/runtime-progress.controller.ts) |
| GET | `/runtime/info` | [binary.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-llamacpp-service/src/modules/binary/controllers/binary.controller.ts) |
| POST | `/runtime/update` | [binary.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-llamacpp-service/src/modules/binary/controllers/binary.controller.ts) |
| POST | `/v1/chat/completions` | [inference.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-llamacpp-service/src/modules/inference/controllers/inference.controller.ts) |
| POST | `/v1/completions` | [inference.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-llamacpp-service/src/modules/inference/controllers/inference.controller.ts) |

## Events (inferred from source; verify before a critical change)

- Publishes: `llamacpp.binary.installed`, `llamacpp.binary.updated`, `llamacpp.model.crashed`, `llamacpp.model.loaded`, `llamacpp.model.unloaded`, `llamacpp.preflight.overridden`, `llamacpp.pull.completed`, `llamacpp.pull.failed`, `llamacpp.pull.progress`, `llamacpp.pull.started`, `llamacpp.weights.deleted`, `log.server`
- Consumes: none found
