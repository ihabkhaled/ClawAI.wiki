# claw-client-logs-service

Rendered from `.ai/manifests/` on every publish. Rules for this service: [CLAUDE.md](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-client-logs-service/CLAUDE.md) · guide: [service guide](https://github.com/ihabkhaled/ClawAI/blob/main/docs/04-backend/service-guide-client-logs.md).

| Property | Value |
| --- | --- |
| Directory | [apps/claw-client-logs-service](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-client-logs-service) |
| Port | env only |
| Database | mongodb |
| Test files | 11 (vitest) |
| Internal packages | @claw/shared-auth, @claw/shared-constants, @claw/shared-rabbitmq, @claw/shared-types, @claw/shared-utilities |

## Persistence models

- `ClientLog`

## HTTP API (6)

| Method | Route | Source |
| --- | --- | --- |
| GET | `/client-logs` | [client-logs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-client-logs-service/src/modules/client-logs/controllers/client-logs.controller.ts) |
| POST | `/client-logs` | [client-logs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-client-logs-service/src/modules/client-logs/controllers/client-logs.controller.ts) |
| POST | `/client-logs/batch` | [client-logs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-client-logs-service/src/modules/client-logs/controllers/client-logs.controller.ts) |
| GET | `/client-logs/distinct` | [client-logs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-client-logs-service/src/modules/client-logs/controllers/client-logs.controller.ts) |
| GET | `/client-logs/stats` | [client-logs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-client-logs-service/src/modules/client-logs/controllers/client-logs.controller.ts) |
| GET | `/health` | [health.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-client-logs-service/src/modules/health/controllers/health.controller.ts) |

## Events (inferred from source; verify before a critical change)

- Publishes: `log.server`
- Consumes: `user.deleted`
