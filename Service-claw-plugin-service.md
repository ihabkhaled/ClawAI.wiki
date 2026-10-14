# claw-plugin-service

Rendered from `.ai/manifests/` on every publish. Rules for this service: [CLAUDE.md](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/CLAUDE.md) · guide: [service guide](https://github.com/ihabkhaled/ClawAI/blob/main/docs/04-backend/service-guide-plugin.md).

| Property | Value |
| --- | --- |
| Directory | [apps/claw-plugin-service](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service) |
| Port | 4021 |
| Database | postgresql |
| Test files | 67 (vitest) |
| Internal packages | @claw/shared-auth, @claw/shared-constants, @claw/shared-entitlements, @claw/shared-rabbitmq, @claw/shared-types, @claw/shared-utilities |

## Persistence models

- `McpServer`
- `McpServerCredential`
- `McpServerTool`
- `PluginCatalogEntry`
- `PluginCredential`
- `PluginInstall`
- `PluginInvocation`
- `PluginSetting`
- `PluginTool`
- `PluginToolConsent`
- `PluginVersion`

## HTTP API (30)

| Method | Route | Source |
| --- | --- | --- |
| GET | `/health` | [health.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/health/controllers/health.controller.ts) |
| POST | `/internal/plugins/invoke` | [plugin-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/runtime/controllers/plugin-internal.controller.ts) |
| POST | `/internal/plugins/resolve` | [plugin-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/runtime/controllers/plugin-internal.controller.ts) |
| GET | `/plugins/admin/catalog` | [plugin-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/admin/controllers/plugin-admin.controller.ts) |
| GET | `/plugins/admin/catalog/:slug` | [plugin-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/admin/controllers/plugin-admin.controller.ts) |
| PATCH | `/plugins/admin/catalog/:slug` | [plugin-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/admin/controllers/plugin-admin.controller.ts) |
| GET | `/plugins/admin/settings` | [plugin-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/admin/controllers/plugin-admin.controller.ts) |
| PATCH | `/plugins/admin/settings` | [plugin-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/admin/controllers/plugin-admin.controller.ts) |
| GET | `/plugins/catalog` | [plugin-catalog.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/catalog/controllers/plugin-catalog.controller.ts) |
| GET | `/plugins/catalog/:slug` | [plugin-catalog.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/catalog/controllers/plugin-catalog.controller.ts) |
| GET | `/plugins/installs` | [plugin-installs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/installs/controllers/plugin-installs.controller.ts) |
| POST | `/plugins/installs` | [plugin-installs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/installs/controllers/plugin-installs.controller.ts) |
| DELETE | `/plugins/installs/:id` | [plugin-installs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/installs/controllers/plugin-installs.controller.ts) |
| GET | `/plugins/installs/:id` | [plugin-installs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/installs/controllers/plugin-installs.controller.ts) |
| PATCH | `/plugins/installs/:id` | [plugin-installs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/installs/controllers/plugin-installs.controller.ts) |
| POST | `/plugins/installs/:id/consent` | [plugin-installs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/installs/controllers/plugin-installs.controller.ts) |
| DELETE | `/plugins/installs/:id/consent/:toolName` | [plugin-installs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/installs/controllers/plugin-installs.controller.ts) |
| DELETE | `/plugins/installs/:id/credential` | [plugin-installs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/installs/controllers/plugin-installs.controller.ts) |
| PUT | `/plugins/installs/:id/credential` | [plugin-installs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/installs/controllers/plugin-installs.controller.ts) |
| GET | `/plugins/installs/mentions` | [plugin-installs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/installs/controllers/plugin-installs.controller.ts) |
| POST | `/plugins/invoke` | [plugin-invoke.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/runtime/controllers/plugin-invoke.controller.ts) |
| GET | `/plugins/servers` | [plugin-servers.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/mcp-servers/controllers/plugin-servers.controller.ts) |
| POST | `/plugins/servers` | [plugin-servers.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/mcp-servers/controllers/plugin-servers.controller.ts) |
| DELETE | `/plugins/servers/:id` | [plugin-servers.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/mcp-servers/controllers/plugin-servers.controller.ts) |
| GET | `/plugins/servers/:id` | [plugin-servers.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/mcp-servers/controllers/plugin-servers.controller.ts) |
| PATCH | `/plugins/servers/:id` | [plugin-servers.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/mcp-servers/controllers/plugin-servers.controller.ts) |
| POST | `/plugins/servers/:id/approve-changes` | [plugin-servers.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/mcp-servers/controllers/plugin-servers.controller.ts) |
| DELETE | `/plugins/servers/:id/credential` | [plugin-servers.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/mcp-servers/controllers/plugin-servers.controller.ts) |
| PUT | `/plugins/servers/:id/credential` | [plugin-servers.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/mcp-servers/controllers/plugin-servers.controller.ts) |
| POST | `/plugins/servers/:id/refresh` | [plugin-servers.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/mcp-servers/controllers/plugin-servers.controller.ts) |

## Events (inferred from source; verify before a critical change)

- Publishes: none found
- Consumes: `user.deleted`
