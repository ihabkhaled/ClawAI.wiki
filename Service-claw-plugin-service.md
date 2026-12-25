# claw-plugin-service

Rendered from `.ai/manifests/` on every publish. Rules for this service: [CLAUDE.md](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/CLAUDE.md) · guide: [service guide](https://github.com/ihabkhaled/ClawAI/blob/main/docs/04-backend/service-guide-plugin.md).

| Property | Value |
| --- | --- |
| Directory | [apps/claw-plugin-service](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service) |
| Port | 4021 |
| Database | postgresql |
| Test files | 158 (vitest) |
| Internal packages | @claw/shared-auth, @claw/shared-constants, @claw/shared-entitlements, @claw/shared-rabbitmq, @claw/shared-types, @claw/shared-utilities |

## Persistence models

- `ImportedPlugin`
- `ImportedPluginFile`
- `McpServer`
- `McpServerCredential`
- `McpServerTool`
- `PluginAdminAudit`
- `PluginCatalogEntry`
- `PluginChatConsent`
- `PluginConnectRequest`
- `PluginConsentRequest`
- `PluginCredential`
- `PluginHostRule`
- `PluginImportAudit`
- `PluginImportDraft`
- `PluginInstall`
- `PluginInstallTool`
- `PluginInvocation`
- `PluginOAuthApp`
- `PluginOAuthAppSlug`
- `PluginOAuthDiscovery`
- `PluginOAuthState`
- `PluginRunClaim`
- `PluginSetting`
- `PluginTool`
- `PluginToolConsent`
- `PluginToolPermission`
- `PluginVersion`

## HTTP API (79)

| Method | Route | Source |
| --- | --- | --- |
| GET | `/health` | [health.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/health/controllers/health.controller.ts) |
| GET | `/internal/plugins/activity-feed` | [activity-feed.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/activity-feed/controllers/activity-feed.controller.ts) |
| POST | `/internal/plugins/connect-requests` | [internal-connect-requests.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/connect-requests/controllers/internal-connect-requests.controller.ts) |
| POST | `/internal/plugins/connect-requests/:id/wait` | [internal-connect-requests.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/connect-requests/controllers/internal-connect-requests.controller.ts) |
| POST | `/internal/plugins/consent-requests/:id/wait` | [internal-consent-requests.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/consent-requests/controllers/internal-consent-requests.controller.ts) |
| POST | `/internal/plugins/invoke` | [plugin-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/runtime/controllers/plugin-internal.controller.ts) |
| POST | `/internal/plugins/platforms/candidates` | [internal-connect-requests.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/connect-requests/controllers/internal-connect-requests.controller.ts) |
| POST | `/internal/plugins/resolve` | [plugin-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/runtime/controllers/plugin-internal.controller.ts) |
| GET | `/plugins/admin/audit` | [host-rules-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/admin-curation/controllers/host-rules-admin.controller.ts) |
| GET | `/plugins/admin/catalog` | [plugin-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/admin/controllers/plugin-admin.controller.ts) |
| GET | `/plugins/admin/catalog/:slug` | [plugin-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/admin/controllers/plugin-admin.controller.ts) |
| PATCH | `/plugins/admin/catalog/:slug` | [plugin-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/admin/controllers/plugin-admin.controller.ts) |
| GET | `/plugins/admin/curated` | [curated-catalog.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/admin-curation/controllers/curated-catalog.controller.ts) |
| POST | `/plugins/admin/curated` | [curated-catalog.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/admin-curation/controllers/curated-catalog.controller.ts) |
| DELETE | `/plugins/admin/curated/:slug` | [curated-catalog.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/admin-curation/controllers/curated-catalog.controller.ts) |
| GET | `/plugins/admin/curated/:slug` | [curated-catalog.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/admin-curation/controllers/curated-catalog.controller.ts) |
| PUT | `/plugins/admin/curated/:slug` | [curated-catalog.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/admin-curation/controllers/curated-catalog.controller.ts) |
| POST | `/plugins/admin/curated/:slug/health-check` | [curated-catalog.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/admin-curation/controllers/curated-catalog.controller.ts) |
| PATCH | `/plugins/admin/curated/:slug/state` | [curated-catalog.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/admin-curation/controllers/curated-catalog.controller.ts) |
| POST | `/plugins/admin/curated/preview` | [curated-catalog.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/admin-curation/controllers/curated-catalog.controller.ts) |
| POST | `/plugins/admin/curated/publish-ready` | [curated-catalog.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/admin-curation/controllers/curated-catalog.controller.ts) |
| GET | `/plugins/admin/oauth-apps` | [oauth-apps-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/oauth-apps/controllers/oauth-apps-admin.controller.ts) |
| DELETE | `/plugins/admin/oauth-apps/:name` | [oauth-apps-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/oauth-apps/controllers/oauth-apps-admin.controller.ts) |
| PUT | `/plugins/admin/oauth-apps/:name` | [oauth-apps-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/oauth-apps/controllers/oauth-apps-admin.controller.ts) |
| GET | `/plugins/admin/rules` | [host-rules-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/admin-curation/controllers/host-rules-admin.controller.ts) |
| POST | `/plugins/admin/rules` | [host-rules-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/admin-curation/controllers/host-rules-admin.controller.ts) |
| DELETE | `/plugins/admin/rules/:id` | [host-rules-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/admin-curation/controllers/host-rules-admin.controller.ts) |
| GET | `/plugins/admin/servers` | [server-approval.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/admin-curation/controllers/server-approval.controller.ts) |
| GET | `/plugins/admin/servers/:id` | [server-approval.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/admin-curation/controllers/server-approval.controller.ts) |
| POST | `/plugins/admin/servers/:id/approve` | [server-approval.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/admin-curation/controllers/server-approval.controller.ts) |
| POST | `/plugins/admin/servers/:id/reject` | [server-approval.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/admin-curation/controllers/server-approval.controller.ts) |
| GET | `/plugins/admin/settings` | [plugin-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/admin/controllers/plugin-admin.controller.ts) |
| PATCH | `/plugins/admin/settings` | [plugin-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/admin/controllers/plugin-admin.controller.ts) |
| GET | `/plugins/agent-tools` | [agent-tools.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/agent-tools/controllers/agent-tools.controller.ts) |
| GET | `/plugins/catalog` | [plugin-catalog.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/catalog/controllers/plugin-catalog.controller.ts) |
| GET | `/plugins/catalog/:slug` | [plugin-catalog.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/catalog/controllers/plugin-catalog.controller.ts) |
| GET | `/plugins/connect-requests` | [connect-requests.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/connect-requests/controllers/connect-requests.controller.ts) |
| GET | `/plugins/connect-requests/:id` | [connect-requests.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/connect-requests/controllers/connect-requests.controller.ts) |
| POST | `/plugins/connect-requests/:id/decision` | [connect-requests.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/connect-requests/controllers/connect-requests.controller.ts) |
| GET | `/plugins/connect-requests/timing` | [connect-requests.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/connect-requests/controllers/connect-requests.controller.ts) |
| GET | `/plugins/connections` | [platform-connections.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/platform-connections/controllers/platform-connections.controller.ts) |
| DELETE | `/plugins/connections/:slug` | [platform-connections.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/platform-connections/controllers/platform-connections.controller.ts) |
| PATCH | `/plugins/connections/:slug/permissions` | [platform-connections.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/platform-connections/controllers/platform-connections.controller.ts) |
| POST | `/plugins/connections/:slug/refresh-tools` | [platform-connections.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/platform-connections/controllers/platform-connections.controller.ts) |
| GET | `/plugins/consent-requests` | [consent-requests.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/consent-requests/controllers/consent-requests.controller.ts) |
| GET | `/plugins/consent-requests` | [consent-requests.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/consent-requests/controllers/consent-requests.controller.ts) |
| DELETE | `/plugins/consent-requests/:id` | [consent-requests.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/consent-requests/controllers/consent-requests.controller.ts) |
| GET | `/plugins/consent-requests/:id` | [consent-requests.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/consent-requests/controllers/consent-requests.controller.ts) |
| POST | `/plugins/consent-requests/:id/decision` | [consent-requests.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/consent-requests/controllers/consent-requests.controller.ts) |
| GET | `/plugins/imports` | [plugin-import.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/plugin-import/controllers/plugin-import.controller.ts) |
| POST | `/plugins/imports/:draftId/confirm` | [plugin-import.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/plugin-import/controllers/plugin-import.controller.ts) |
| DELETE | `/plugins/imports/:id` | [plugin-import.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/plugin-import/controllers/plugin-import.controller.ts) |
| GET | `/plugins/imports/:id` | [plugin-import.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/plugin-import/controllers/plugin-import.controller.ts) |
| POST | `/plugins/imports/preview/github` | [plugin-import.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/plugin-import/controllers/plugin-import.controller.ts) |
| POST | `/plugins/imports/preview/upload` | [plugin-import.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/plugin-import/controllers/plugin-import.controller.ts) |
| GET | `/plugins/installs` | [plugin-installs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/installs/controllers/plugin-installs.controller.ts) |
| POST | `/plugins/installs` | [plugin-installs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/installs/controllers/plugin-installs.controller.ts) |
| DELETE | `/plugins/installs/:id` | [plugin-installs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/installs/controllers/plugin-installs.controller.ts) |
| GET | `/plugins/installs/:id` | [plugin-installs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/installs/controllers/plugin-installs.controller.ts) |
| PATCH | `/plugins/installs/:id` | [plugin-installs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/installs/controllers/plugin-installs.controller.ts) |
| POST | `/plugins/installs/:id/consent` | [plugin-installs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/installs/controllers/plugin-installs.controller.ts) |
| DELETE | `/plugins/installs/:id/consent/:toolName` | [plugin-installs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/installs/controllers/plugin-installs.controller.ts) |
| DELETE | `/plugins/installs/:id/credential` | [plugin-installs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/installs/controllers/plugin-installs.controller.ts) |
| PUT | `/plugins/installs/:id/credential` | [plugin-installs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/installs/controllers/plugin-installs.controller.ts) |
| POST | `/plugins/installs/:id/oauth/start` | [oauth.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/oauth/controllers/oauth.controller.ts) |
| GET | `/plugins/installs/mentions` | [plugin-installs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/installs/controllers/plugin-installs.controller.ts) |
| POST | `/plugins/invoke` | [plugin-invoke.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/runtime/controllers/plugin-invoke.controller.ts) |
| GET | `/plugins/mentions` | [plugin-mentions.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/own-servers-chat/controllers/plugin-mentions.controller.ts) |
| GET | `/plugins/oauth/callback` | [oauth.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/oauth/controllers/oauth.controller.ts) |
| GET | `/plugins/servers` | [plugin-servers.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/mcp-servers/controllers/plugin-servers.controller.ts) |
| POST | `/plugins/servers` | [plugin-servers.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/mcp-servers/controllers/plugin-servers.controller.ts) |
| DELETE | `/plugins/servers/:id` | [plugin-servers.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/mcp-servers/controllers/plugin-servers.controller.ts) |
| GET | `/plugins/servers/:id` | [plugin-servers.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/mcp-servers/controllers/plugin-servers.controller.ts) |
| PATCH | `/plugins/servers/:id` | [plugin-servers.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/mcp-servers/controllers/plugin-servers.controller.ts) |
| POST | `/plugins/servers/:id/approve-changes` | [plugin-servers.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/mcp-servers/controllers/plugin-servers.controller.ts) |
| DELETE | `/plugins/servers/:id/credential` | [plugin-servers.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/mcp-servers/controllers/plugin-servers.controller.ts) |
| PUT | `/plugins/servers/:id/credential` | [plugin-servers.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/mcp-servers/controllers/plugin-servers.controller.ts) |
| POST | `/plugins/servers/:id/oauth/start` | [oauth.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/oauth/controllers/oauth.controller.ts) |
| POST | `/plugins/servers/:id/refresh` | [plugin-servers.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-plugin-service/src/modules/mcp-servers/controllers/plugin-servers.controller.ts) |

## Events (inferred from source; verify before a critical change)

- Publishes: `plugin.installed`, `plugin.invoked`, `plugin.server.needs_review`, `plugin.server.registered`, `plugin.uninstalled`, `user.notification_requested`
- Consumes: `user.deleted`
