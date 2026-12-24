# claw-incident-service

Rendered from `.ai/manifests/` on every publish. Rules for this service: [CLAUDE.md](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-incident-service/CLAUDE.md) · guide: [service guide](https://github.com/ihabkhaled/ClawAI/blob/main/docs/04-backend/service-guide-incident.md).

| Property | Value |
| --- | --- |
| Directory | [apps/claw-incident-service](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-incident-service) |
| Port | 4024 |
| Database | postgresql |
| Test files | 41 (vitest) |
| Internal packages | @claw/shared-auth, @claw/shared-constants, @claw/shared-entitlements, @claw/shared-rabbitmq, @claw/shared-settings, @claw/shared-settings-nest, @claw/shared-types, @claw/shared-utilities |

## Persistence models

- `FixRequest`
- `FixSpend`
- `Incident`
- `IncidentAudit`
- `IncidentConfig`
- `IncidentCounter`
- `IncidentEvent`
- `InstallationKey`
- `TunableSetting`
- `TunableSettingHistory`

## HTTP API (23)

| Method | Route | Source |
| --- | --- | --- |
| DELETE | `/` | [incident-own-data.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-incident-service/src/modules/incident-own-data/controllers/incident-own-data.controller.ts) |
| GET | `/` | [incident-own-data.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-incident-service/src/modules/incident-own-data/controllers/incident-own-data.controller.ts) |
| POST | `/:id/heartbeat` | [heal-runner.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-incident-service/src/modules/incident-fixes/controllers/heal-runner.controller.ts) |
| POST | `/:id/result` | [heal-runner.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-incident-service/src/modules/incident-fixes/controllers/heal-runner.controller.ts) |
| GET | `/audit` | [incident-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-incident-service/src/modules/incident-admin/controllers/incident-admin.controller.ts) |
| GET | `/challenge` | [incident-keys.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-incident-service/src/modules/incident-keys/controllers/incident-keys.controller.ts) |
| POST | `/claim` | [heal-runner.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-incident-service/src/modules/incident-fixes/controllers/heal-runner.controller.ts) |
| GET | `/config` | [incident-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-incident-service/src/modules/incident-admin/controllers/incident-admin.controller.ts) |
| PUT | `/config` | [incident-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-incident-service/src/modules/incident-admin/controllers/incident-admin.controller.ts) |
| POST | `/events` | [incident-ingest.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-incident-service/src/modules/incident-ingest/controllers/incident-ingest.controller.ts) |
| GET | `/fix-requests` | [incident-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-incident-service/src/modules/incident-admin/controllers/incident-admin.controller.ts) |
| POST | `/fix-requests/:id/review` | [incident-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-incident-service/src/modules/incident-admin/controllers/incident-admin.controller.ts) |
| GET | `/health` | [health.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-incident-service/src/modules/health/controllers/health.controller.ts) |
| GET | `/incidents` | [incident-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-incident-service/src/modules/incident-admin/controllers/incident-admin.controller.ts) |
| GET | `/incidents/:id` | [incident-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-incident-service/src/modules/incident-admin/controllers/incident-admin.controller.ts) |
| GET | `/keys` | [incident-keys.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-incident-service/src/modules/incident-keys/controllers/incident-keys.controller.ts) |
| POST | `/keys` | [incident-keys.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-incident-service/src/modules/incident-keys/controllers/incident-keys.controller.ts) |
| DELETE | `/keys/:id` | [incident-keys.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-incident-service/src/modules/incident-keys/controllers/incident-keys.controller.ts) |
| POST | `/keys/:id/rotate` | [incident-keys.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-incident-service/src/modules/incident-keys/controllers/incident-keys.controller.ts) |
| GET | `/metrics` | [metrics.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-incident-service/src/modules/metrics/controllers/metrics.controller.ts) |
| GET | `/quarantine` | [incident-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-incident-service/src/modules/incident-admin/controllers/incident-admin.controller.ts) |
| GET | `/quarantine/:eventId` | [incident-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-incident-service/src/modules/incident-admin/controllers/incident-admin.controller.ts) |
| POST | `/quarantine/:eventId/release` | [incident-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-incident-service/src/modules/incident-admin/controllers/incident-admin.controller.ts) |

## Events (inferred from source; verify before a critical change)

- Publishes: `user.deleted`
- Consumes: none found
