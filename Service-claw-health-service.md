# claw-health-service

Rendered from `.ai/manifests/` on every publish. Rules for this service: [CLAUDE.md](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-health-service/CLAUDE.md) · guide: [service guide](https://github.com/ihabkhaled/ClawAI/blob/main/docs/04-backend/service-guide-health.md).

| Property | Value |
| --- | --- |
| Directory | [apps/claw-health-service](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-health-service) |
| Port | 4009 |
| Database | none |
| Test files | 14 (vitest) |
| Internal packages | @claw/shared-auth, @claw/shared-types, @claw/shared-utilities |

## Persistence models

None.

## HTTP API (3)

| Method | Route | Source |
| --- | --- | --- |
| GET | `/health` | [health.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-health-service/src/modules/health/controllers/health.controller.ts) |
| GET | `/health/status` | [status-page.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-health-service/src/modules/health/controllers/status-page.controller.ts) |
| GET | `/metrics` | [metrics.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-health-service/src/modules/health/controllers/metrics.controller.ts) |

## Events (inferred from source; verify before a critical change)

- Publishes: none found
- Consumes: none found
