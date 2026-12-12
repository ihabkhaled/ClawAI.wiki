# claw-server-logs-service

Rendered from `.ai/manifests/` on every publish. Rules for this service: [CLAUDE.md](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-server-logs-service/CLAUDE.md) · guide: [service guide](https://github.com/ihabkhaled/ClawAI/blob/main/docs/04-backend/service-guide-server-logs.md).

| Property | Value |
| --- | --- |
| Directory | [apps/claw-server-logs-service](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-server-logs-service) |
| Port | env only |
| Database | mongodb |
| Test files | 16 (vitest) |
| Internal packages | @claw/shared-auth, @claw/shared-constants, @claw/shared-entitlements, @claw/shared-rabbitmq, @claw/shared-types, @claw/shared-utilities |

## Persistence models

- `ServerLog`

## HTTP API (11)

| Method | Route | Source |
| --- | --- | --- |
| GET | `/health` | [health.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-server-logs-service/src/modules/health/controllers/health.controller.ts) |
| GET | `/ops/logs` | [ops-logs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-server-logs-service/src/modules/ops/controllers/ops-logs.controller.ts) |
| GET | `/ops/logs/stats` | [ops-logs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-server-logs-service/src/modules/ops/controllers/ops-logs.controller.ts) |
| GET | `/ops/logs/timeseries` | [ops-logs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-server-logs-service/src/modules/ops/controllers/ops-logs.controller.ts) |
| GET | `/server-logs` | [server-logs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-server-logs-service/src/modules/server-logs/controllers/server-logs.controller.ts) |
| POST | `/server-logs` | [server-logs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-server-logs-service/src/modules/server-logs/controllers/server-logs.controller.ts) |
| POST | `/server-logs/batch` | [server-logs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-server-logs-service/src/modules/server-logs/controllers/server-logs.controller.ts) |
| GET | `/server-logs/distinct` | [server-logs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-server-logs-service/src/modules/server-logs/controllers/server-logs.controller.ts) |
| POST | `/server-logs/ingest/containers` | [server-logs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-server-logs-service/src/modules/server-logs/controllers/server-logs.controller.ts) |
| GET | `/server-logs/stats` | [server-logs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-server-logs-service/src/modules/server-logs/controllers/server-logs.controller.ts) |
| GET | `/server-logs/timeseries` | [server-logs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-server-logs-service/src/modules/server-logs/controllers/server-logs.controller.ts) |

## Events (inferred from source; verify before a critical change)

- Publishes: `log.server`
- Consumes: `user.deleted`
