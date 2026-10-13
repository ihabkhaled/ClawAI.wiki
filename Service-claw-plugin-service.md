# claw-plugin-service

Rendered from `.ai/manifests/` on every publish. Rules for this service: [CLAUDE.md](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/CLAUDE.md) · guide: [service guide](https://github.com/ihabkhaled/ClawAI/blob/main/docs/04-backend/service-guide-plugin.md).

| Property | Value |
| --- | --- |
| Directory | [apps/claw-plugin-service](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service) |
| Port | 4021 |
| Database | postgresql |
| Test files | 21 (vitest) |
| Internal packages | @claw/shared-auth, @claw/shared-constants, @claw/shared-entitlements, @claw/shared-types, @claw/shared-utilities |

## Persistence models

- `PluginCatalogEntry`
- `PluginSetting`
- `PluginTool`
- `PluginVersion`

## HTTP API (3)

| Method | Route | Source |
| --- | --- | --- |
| GET | `/health` | [health.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/health/controllers/health.controller.ts) |
| GET | `/plugins/catalog` | [plugin-catalog.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/catalog/controllers/plugin-catalog.controller.ts) |
| GET | `/plugins/catalog/:slug` | [plugin-catalog.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/catalog/controllers/plugin-catalog.controller.ts) |

## Events (inferred from source; verify before a critical change)

- Publishes: none found
- Consumes: none found
