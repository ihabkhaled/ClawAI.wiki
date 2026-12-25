# claw-auth-service

Rendered from `.ai/manifests/` on every publish. Rules for this service: [CLAUDE.md](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/CLAUDE.md) · guide: [service guide](https://github.com/ihabkhaled/ClawAI/blob/main/docs/04-backend/service-guide-auth.md).

| Property | Value |
| --- | --- |
| Directory | [apps/claw-auth-service](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service) |
| Port | 4001 |
| Database | postgresql |
| Test files | 399 (vitest) |
| Internal packages | @claw/shared-auth, @claw/shared-constants, @claw/shared-rabbitmq, @claw/shared-settings, @claw/shared-types, @claw/shared-utilities |

## Persistence models

- `AbuseSignal`
- `AbuseSuspension`
- `BannedDeviceMark`
- `CreditFreeAllowanceUsage`
- `CreditLateSettle`
- `CreditLedgerEntry`
- `CreditPackage`
- `CreditPackageVersion`
- `DeepResearchAdmission`
- `DeploymentCredential`
- `DeviceAuthorizationGrant`
- `EmailChangeRequest`
- `EmailVerificationToken`
- `EntitlementInboxEvent`
- `FeatureUsageRecord`
- `OpsAccessToken`
- `PasswordResetToken`
- `Plan`
- `PlanFeatureRule`
- `PlanModelAccess`
- `PlanPriceVersion`
- `PlanRetirementMigration`
- `PlanTrialRedemption`
- `PriceChangeNotice`
- `PushSubscription`
- `Role`
- `RolePermission`
- `SeedExecution`
- `Session`
- `SessionAdminAudit`
- `SystemSetting`
- `ThreadJobBudget`
- `ThreadJobBudgetCall`
- `TokenCallCharge`
- `TokenUsageLedger`
- `TunableSetting`
- `TunableSettingHistory`
- `UnbilledThinkingRecord`
- `User`
- `UserClientPresence`
- `UserCreditWallet`
- `UserDeletionOutboxEvent`
- `UserDevice`
- `UserNotification`
- `UserNotificationPreference`
- `UserPlanAssignment`
- `WeightedUsageRecord`

## HTTP API (195)

| Method | Route | Source |
| --- | --- | --- |
| GET | `/admin/credit/late-settles` | [admin-credit-late-settle.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/credit/controllers/admin-credit-late-settle.controller.ts) |
| GET | `/admin/credit/packages` | [admin-credit.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/credit/controllers/admin-credit.controller.ts) |
| POST | `/admin/credit/packages` | [admin-credit.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/credit/controllers/admin-credit.controller.ts) |
| POST | `/admin/credit/packages/:id/versions` | [admin-credit.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/credit/controllers/admin-credit.controller.ts) |
| GET | `/admin/credit/wallets/:userId` | [admin-credit.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/credit/controllers/admin-credit.controller.ts) |
| POST | `/admin/credit/wallets/:userId/adjust` | [admin-credit.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/credit/controllers/admin-credit.controller.ts) |
| GET | `/admin/deployment` | [deployment-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/deployment/controllers/deployment-admin.controller.ts) |
| POST | `/admin/deployment/automation` | [deployment-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/deployment/controllers/deployment-admin.controller.ts) |
| DELETE | `/admin/deployment/credentials` | [deployment-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/deployment/controllers/deployment-admin.controller.ts) |
| PUT | `/admin/deployment/credentials` | [deployment-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/deployment/controllers/deployment-admin.controller.ts) |
| POST | `/admin/deployment/reset` | [deployment-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/deployment/controllers/deployment-admin.controller.ts) |
| GET | `/admin/deployment/run` | [deployment-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/deployment/controllers/deployment-admin.controller.ts) |
| POST | `/admin/deployment/trigger` | [deployment-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/deployment/controllers/deployment-admin.controller.ts) |
| GET | `/admin/observability/clients` | [admin-observability.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/admin-statistics/controllers/admin-observability.controller.ts) |
| GET | `/admin/observability/filter-options` | [admin-observability.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/admin-statistics/controllers/admin-observability.controller.ts) |
| GET | `/admin/observability/health` | [admin-observability.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/admin-statistics/controllers/admin-observability.controller.ts) |
| GET | `/admin/observability/models` | [admin-observability.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/admin-statistics/controllers/admin-observability.controller.ts) |
| GET | `/admin/observability/models/detail` | [admin-observability.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/admin-statistics/controllers/admin-observability.controller.ts) |
| GET | `/admin/observability/overview` | [admin-observability.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/admin-statistics/controllers/admin-observability.controller.ts) |
| GET | `/admin/observability/plans` | [admin-observability.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/admin-statistics/controllers/admin-observability.controller.ts) |
| GET | `/admin/observability/providers` | [admin-observability.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/admin-statistics/controllers/admin-observability.controller.ts) |
| GET | `/admin/observability/providers/:provider` | [admin-observability.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/admin-statistics/controllers/admin-observability.controller.ts) |
| GET | `/admin/observability/users` | [admin-observability.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/admin-statistics/controllers/admin-observability.controller.ts) |
| GET | `/admin/observability/users/export` | [admin-observability.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/admin-statistics/controllers/admin-observability.controller.ts) |
| GET | `/admin/observability/workflows` | [admin-observability.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/admin-statistics/controllers/admin-observability.controller.ts) |
| GET | `/admin/ops-tokens` | [admin-ops-token.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/ops-tokens/controllers/admin-ops-token.controller.ts) |
| POST | `/admin/ops-tokens` | [admin-ops-token.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/ops-tokens/controllers/admin-ops-token.controller.ts) |
| DELETE | `/admin/ops-tokens/:id` | [admin-ops-token.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/ops-tokens/controllers/admin-ops-token.controller.ts) |
| GET | `/admin/plans` | [plans.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/plans/controllers/plans.controller.ts) |
| POST | `/admin/plans` | [plans.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/plans/controllers/plans.controller.ts) |
| DELETE | `/admin/plans/:id` | [plans.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/plans/controllers/plans.controller.ts) |
| DELETE | `/admin/plans/:id` | [plans.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/plans/controllers/plans.controller.ts) |
| GET | `/admin/plans/:id` | [plans.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/plans/controllers/plans.controller.ts) |
| PATCH | `/admin/plans/:id` | [plans.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/plans/controllers/plans.controller.ts) |
| POST | `/admin/plans/:id/activate` | [plans.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/plans/controllers/plans.controller.ts) |
| POST | `/admin/plans/:id/deactivate` | [plans.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/plans/controllers/plans.controller.ts) |
| PUT | `/admin/plans/:id/interval-discounts` | [plans.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/plans/controllers/plans.controller.ts) |
| GET | `/admin/plans/:id/interval-pricing` | [plans.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/plans/controllers/plans.controller.ts) |
| PUT | `/admin/plans/:id/model-access` | [plans.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/plans/controllers/plans.controller.ts) |
| GET | `/admin/plans/:id/price-versions` | [plans.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/plans/controllers/plans.controller.ts) |
| POST | `/admin/plans/:id/price-versions` | [plans.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/plans/controllers/plans.controller.ts) |
| POST | `/admin/plans/:id/set-default` | [plans.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/plans/controllers/plans.controller.ts) |
| POST | `/admin/plans/:id/set-popular` | [plans.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/plans/controllers/plans.controller.ts) |
| GET | `/admin/plans/:id/users` | [plans.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/plans/controllers/plans.controller.ts) |
| DELETE | `/admin/plans/popular` | [plans.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/plans/controllers/plans.controller.ts) |
| GET | `/admin/plans/price-change-notice/status` | [price-change-notice.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/price-change-notice/controllers/price-change-notice.controller.ts) |
| POST | `/admin/plans/reorder` | [plans.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/plans/controllers/plans.controller.ts) |
| POST | `/admin/plans/users/:userId/assign` | [plans.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/plans/controllers/plans.controller.ts) |
| POST | `/admin/plans/users/:userId/trial-days` | [plans.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/plans/controllers/plans.controller.ts) |
| GET | `/admin/roles` | [roles.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/roles/controllers/roles.controller.ts) |
| POST | `/admin/roles` | [roles.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/roles/controllers/roles.controller.ts) |
| DELETE | `/admin/roles/:id` | [roles.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/roles/controllers/roles.controller.ts) |
| GET | `/admin/roles/:id` | [roles.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/roles/controllers/roles.controller.ts) |
| PATCH | `/admin/roles/:id` | [roles.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/roles/controllers/roles.controller.ts) |
| PUT | `/admin/roles/:id/permissions` | [roles.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/roles/controllers/roles.controller.ts) |
| GET | `/admin/roles/permissions` | [roles.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/roles/controllers/roles.controller.ts) |
| GET | `/admin/security/sign-up/email-check` | [admin-signup-protection.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/anti-abuse/controllers/admin-signup-protection.controller.ts) |
| GET | `/admin/security/sign-up/status` | [admin-signup-protection.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/anti-abuse/controllers/admin-signup-protection.controller.ts) |
| GET | `/admin/settings` | [admin-system-setting.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/system-settings/controllers/admin-system-setting.controller.ts) |
| GET | `/admin/settings/:key` | [admin-system-setting.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/system-settings/controllers/admin-system-setting.controller.ts) |
| PUT | `/admin/settings/:key` | [admin-system-setting.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/system-settings/controllers/admin-system-setting.controller.ts) |
| GET | `/admin/tunable-settings` | [admin-tunable-settings.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/tunable-settings/controllers/admin-tunable-settings.controller.ts) |
| DELETE | `/admin/tunable-settings/:key` | [admin-tunable-settings.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/tunable-settings/controllers/admin-tunable-settings.controller.ts) |
| PUT | `/admin/tunable-settings/:key` | [admin-tunable-settings.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/tunable-settings/controllers/admin-tunable-settings.controller.ts) |
| GET | `/admin/tunable-settings/:key/history` | [admin-tunable-settings.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/tunable-settings/controllers/admin-tunable-settings.controller.ts) |
| GET | `/admin/usage-analytics` | [admin-usage-analytics.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/admin-statistics/controllers/admin-usage-analytics.controller.ts) |
| GET | `/admin/usage-explorer/leaderboard` | [admin-usage-explorer.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/admin-statistics/controllers/admin-usage-explorer.controller.ts) |
| GET | `/admin/usage-explorer/timeseries` | [admin-usage-explorer.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/admin-statistics/controllers/admin-usage-explorer.controller.ts) |
| GET | `/admin/usage-explorer/users` | [admin-usage-explorer.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/admin-statistics/controllers/admin-usage-explorer.controller.ts) |
| GET | `/admin/usage-explorer/users/:userId` | [admin-usage-explorer.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/admin-statistics/controllers/admin-usage-explorer.controller.ts) |
| GET | `/admin/usage-explorer/users/:userId/requests` | [admin-usage-explorer.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/admin-statistics/controllers/admin-usage-explorer.controller.ts) |
| GET | `/admin/usage-explorer/users/export` | [admin-usage-explorer.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/admin-statistics/controllers/admin-usage-explorer.controller.ts) |
| GET | `/admin/users/:userId/abuse` | [admin-abuse.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/abuse-defense/controllers/admin-abuse.controller.ts) |
| GET | `/admin/users/:userId/linked-accounts` | [admin-linked-accounts.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/anti-abuse/controllers/admin-linked-accounts.controller.ts) |
| GET | `/admin/users/:userId/plan-overview` | [admin-user-statistics.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/admin-statistics/controllers/admin-user-statistics.controller.ts) |
| GET | `/admin/users/:userId/usage-breakdown` | [admin-user-statistics.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/admin-statistics/controllers/admin-user-statistics.controller.ts) |
| GET | `/admin/users/:userId/usage-statistics` | [admin-user-statistics.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/admin-statistics/controllers/admin-user-statistics.controller.ts) |
| POST | `/auth/bot-check/challenge` | [bot-check.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/auth/controllers/bot-check.controller.ts) |
| GET | `/auth/bot-check/config` | [bot-check.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/auth/controllers/bot-check.controller.ts) |
| POST | `/auth/email-change/confirm` | [auth.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/auth/controllers/auth.controller.ts) |
| POST | `/auth/email-verification/confirm` | [auth.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/auth/controllers/auth.controller.ts) |
| POST | `/auth/email-verification/resend` | [auth.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/auth/controllers/auth.controller.ts) |
| POST | `/auth/grafana-access` | [grafana-access.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/grafana-access/controllers/grafana-access.controller.ts) |
| GET | `/auth/grafana-access/verify` | [grafana-access.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/grafana-access/controllers/grafana-access.controller.ts) |
| POST | `/auth/login` | [auth.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/auth/controllers/auth.controller.ts) |
| POST | `/auth/logout` | [auth.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/auth/controllers/auth.controller.ts) |
| GET | `/auth/me` | [auth.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/auth/controllers/auth.controller.ts) |
| GET | `/auth/me/entitlements` | [me-entitlements.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/entitlements/controllers/me-entitlements.controller.ts) |
| GET | `/auth/me/organizations/:organizationId/usage` | [me-usage-attribution.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/usage-attribution/controllers/me-usage-attribution.controller.ts) |
| GET | `/auth/me/usage` | [me-entitlements.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/entitlements/controllers/me-entitlements.controller.ts) |
| GET | `/auth/me/usage/breakdown` | [me-usage-attribution.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/usage-attribution/controllers/me-usage-attribution.controller.ts) |
| POST | `/auth/password-reset/confirm` | [auth.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/auth/controllers/auth.controller.ts) |
| POST | `/auth/password-reset/request` | [auth.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/auth/controllers/auth.controller.ts) |
| POST | `/auth/refresh` | [auth.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/auth/controllers/auth.controller.ts) |
| POST | `/auth/register` | [auth.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/auth/controllers/auth.controller.ts) |
| POST | `/auth/session-security/challenge` | [session-global.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/sessions/controllers/session-global.controller.ts) |
| POST | `/auth/session-security/clear-logs` | [session-global.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/sessions/controllers/session-global.controller.ts) |
| POST | `/auth/session-security/terminate-all` | [session-global.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/sessions/controllers/session-global.controller.ts) |
| POST | `/auth/vscode/authorize/approve` | [vscode-authorization.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/auth/controllers/vscode-authorization.controller.ts) |
| POST | `/auth/vscode/authorize/details` | [vscode-authorization.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/auth/controllers/vscode-authorization.controller.ts) |
| POST | `/auth/vscode/authorize/exchange` | [vscode-authorization.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/auth/controllers/vscode-authorization.controller.ts) |
| POST | `/auth/vscode/authorize/init` | [vscode-authorization.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/auth/controllers/vscode-authorization.controller.ts) |
| POST | `/auth/web-session/logout` | [web-session.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/auth/controllers/web-session.controller.ts) |
| POST | `/auth/web-session/refresh` | [web-session.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/auth/controllers/web-session.controller.ts) |
| GET | `/credit/me` | [credit.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/credit/controllers/credit.controller.ts) |
| GET | `/credit/me/ledger` | [credit.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/credit/controllers/credit.controller.ts) |
| GET | `/credit/notice` | [credit-notice.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/credit/controllers/credit-notice.controller.ts) |
| GET | `/credit/packages` | [credit.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/credit/controllers/credit.controller.ts) |
| GET | `/health` | [health.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/health/controllers/health.controller.ts) |
| POST | `/internal/abuse/signals` | [abuse-signals-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/abuse-defense/controllers/abuse-signals-internal.controller.ts) |
| GET | `/internal/billing-metrics/provider-costs` | [provider-cost-metrics-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/quota/controllers/provider-cost-metrics-internal.controller.ts) |
| POST | `/internal/credit/finalize` | [credit-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/credit/controllers/credit-internal.controller.ts) |
| POST | `/internal/credit/job-debits` | [credit-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/credit/controllers/credit-internal.controller.ts) |
| POST | `/internal/credit/job-refund` | [credit-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/credit/controllers/credit-internal.controller.ts) |
| POST | `/internal/credit/may-start` | [credit-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/credit/controllers/credit-internal.controller.ts) |
| POST | `/internal/credit/media-quote` | [credit-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/credit/controllers/credit-internal.controller.ts) |
| GET | `/internal/credit/packages` | [credit-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/credit/controllers/credit-internal.controller.ts) |
| GET | `/internal/credit/packages/:id/active-version` | [credit-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/credit/controllers/credit-internal.controller.ts) |
| POST | `/internal/credit/platform-cost` | [credit-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/credit/controllers/credit-internal.controller.ts) |
| POST | `/internal/credit/release` | [credit-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/credit/controllers/credit-internal.controller.ts) |
| POST | `/internal/credit/reserve` | [credit-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/credit/controllers/credit-internal.controller.ts) |
| GET | `/internal/credit/wallet/:userId` | [credit-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/credit/controllers/credit-internal.controller.ts) |
| POST | `/internal/deep-research/admit` | [deep-research-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/deep-research-allowance/controllers/deep-research-internal.controller.ts) |
| GET | `/internal/deep-research/allowance/:userId` | [deep-research-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/deep-research-allowance/controllers/deep-research-internal.controller.ts) |
| POST | `/internal/deep-research/settle` | [deep-research-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/deep-research-allowance/controllers/deep-research-internal.controller.ts) |
| POST | `/internal/deployment/notify` | [deployment-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/deployment/controllers/deployment-internal.controller.ts) |
| POST | `/internal/ops-tokens/verify` | [ops-token-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/ops-tokens/controllers/ops-token-internal.controller.ts) |
| GET | `/internal/plans/buyer-prices` | [plans-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/plans/controllers/plans-internal.controller.ts) |
| GET | `/internal/plans/catalog` | [plans-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/plans/controllers/plans-internal.controller.ts) |
| GET | `/internal/plans/price` | [plans-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/plans/controllers/plans-internal.controller.ts) |
| GET | `/internal/plans/price-versions/:id` | [plans-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/plans/controllers/plans-internal.controller.ts) |
| POST | `/internal/plans/retirement-migrations/:id/outcome` | [plans-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/plans/controllers/plans-internal.controller.ts) |
| GET | `/internal/plans/retirement-migrations/pending` | [plans-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/plans/controllers/plans-internal.controller.ts) |
| POST | `/internal/quota/features/consume` | [quota-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/quota/controllers/quota-internal.controller.ts) |
| POST | `/internal/quota/features/refund-try` | [quota-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/quota/controllers/quota-internal.controller.ts) |
| POST | `/internal/quota/features/renew` | [quota-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/quota/controllers/quota-internal.controller.ts) |
| POST | `/internal/quota/features/reserve` | [quota-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/quota/controllers/quota-internal.controller.ts) |
| POST | `/internal/quota/features/settle` | [quota-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/quota/controllers/quota-internal.controller.ts) |
| POST | `/internal/quota/finalize` | [quota-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/quota/controllers/quota-internal.controller.ts) |
| POST | `/internal/quota/release` | [quota-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/quota/controllers/quota-internal.controller.ts) |
| POST | `/internal/quota/reserve` | [quota-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/quota/controllers/quota-internal.controller.ts) |
| POST | `/internal/quota/unbilled-thinking` | [quota-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/quota/controllers/quota-internal.controller.ts) |
| POST | `/internal/runtime/admissions` | [runtime-admission-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/entitlements/controllers/runtime-admission-internal.controller.ts) |
| POST | `/internal/runtime/admissions/release` | [runtime-admission-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/entitlements/controllers/runtime-admission-internal.controller.ts) |
| GET | `/internal/security-activity` | [security-activity-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/auth/controllers/security-activity-internal.controller.ts) |
| GET | `/internal/sessions/:sessionId/state` | [session-state-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/auth/controllers/session-state-internal.controller.ts) |
| POST | `/internal/threads/budgets/calls/finalize` | [thread-job-budget-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/entitlements/controllers/thread-job-budget-internal.controller.ts) |
| POST | `/internal/threads/budgets/calls/release` | [thread-job-budget-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/entitlements/controllers/thread-job-budget-internal.controller.ts) |
| POST | `/internal/threads/budgets/calls/reserve` | [thread-job-budget-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/entitlements/controllers/thread-job-budget-internal.controller.ts) |
| POST | `/internal/threads/budgets/close` | [thread-job-budget-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/entitlements/controllers/thread-job-budget-internal.controller.ts) |
| POST | `/internal/threads/budgets/reserve` | [thread-job-budget-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/entitlements/controllers/thread-job-budget-internal.controller.ts) |
| POST | `/internal/threads/budgets/summary` | [thread-job-budget-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/entitlements/controllers/thread-job-budget-internal.controller.ts) |
| GET | `/internal/users/:id/entitlements` | [entitlements-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/entitlements/controllers/entitlements-internal.controller.ts) |
| GET | `/internal/users/:id/identity` | [users-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/users/controllers/users-internal.controller.ts) |
| GET | `/internal/users/:id/speech-preferences` | [users-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/users/controllers/users-internal.controller.ts) |
| POST | `/internal/users/blocked` | [users-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/users/controllers/users-internal.controller.ts) |
| GET | `/internal/users/by-username/:username` | [users-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/users/controllers/users-internal.controller.ts) |
| POST | `/internal/users/public-profiles` | [users-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/users/controllers/users-internal.controller.ts) |
| GET | `/metrics` | [metrics.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/metrics/controllers/metrics.controller.ts) |
| GET | `/notifications` | [notifications.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/notifications/controllers/notifications.controller.ts) |
| POST | `/notifications/:id/read` | [notifications.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/notifications/controllers/notifications.controller.ts) |
| GET | `/notifications/preferences` | [notifications.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/notifications/controllers/notifications.controller.ts) |
| PUT | `/notifications/preferences` | [notifications.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/notifications/controllers/notifications.controller.ts) |
| GET | `/notifications/push/config` | [notifications.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/notifications/controllers/notifications.controller.ts) |
| DELETE | `/notifications/push/subscriptions` | [notifications.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/notifications/controllers/notifications.controller.ts) |
| POST | `/notifications/push/subscriptions` | [notifications.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/notifications/controllers/notifications.controller.ts) |
| POST | `/notifications/read-all` | [notifications.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/notifications/controllers/notifications.controller.ts) |
| GET | `/users` | [users.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/users/controllers/users.controller.ts) |
| POST | `/users` | [users.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/users/controllers/users.controller.ts) |
| DELETE | `/users/:id` | [users.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/users/controllers/users.controller.ts) |
| GET | `/users/:id` | [users.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/users/controllers/users.controller.ts) |
| PATCH | `/users/:id` | [users.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/users/controllers/users.controller.ts) |
| PATCH | `/users/:id/activate` | [users.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/users/controllers/users.controller.ts) |
| POST | `/users/:id/ban` | [users.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/users/controllers/users.controller.ts) |
| POST | `/users/:id/password` | [users.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/users/controllers/users.controller.ts) |
| PATCH | `/users/:id/reactivate` | [users.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/users/controllers/users.controller.ts) |
| PATCH | `/users/:id/role` | [users.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/users/controllers/users.controller.ts) |
| GET | `/users/:id/sessions` | [session-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/sessions/controllers/session-admin.controller.ts) |
| DELETE | `/users/:id/sessions/:familyId/log` | [session-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/sessions/controllers/session-admin.controller.ts) |
| POST | `/users/:id/sessions/:familyId/terminate` | [session-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/sessions/controllers/session-admin.controller.ts) |
| DELETE | `/users/:id/sessions/logs` | [session-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/sessions/controllers/session-admin.controller.ts) |
| POST | `/users/:id/sessions/terminate-all` | [session-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/sessions/controllers/session-admin.controller.ts) |
| POST | `/users/:id/temporary-password` | [users.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/users/controllers/users.controller.ts) |
| POST | `/users/:id/unban` | [users.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/users/controllers/users.controller.ts) |
| DELETE | `/users/me` | [users.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/users/controllers/users.controller.ts) |
| PATCH | `/users/me` | [users.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/users/controllers/users.controller.ts) |
| DELETE | `/users/me/email-change` | [users.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/users/controllers/users.controller.ts) |
| GET | `/users/me/email-change` | [users.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/users/controllers/users.controller.ts) |
| POST | `/users/me/email-change` | [users.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/users/controllers/users.controller.ts) |
| POST | `/users/me/email-change/resend` | [users.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/users/controllers/users.controller.ts) |
| POST | `/users/me/email-change/verify-current` | [users.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/users/controllers/users.controller.ts) |
| POST | `/users/me/heartbeat` | [users.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/users/controllers/users.controller.ts) |
| PATCH | `/users/me/password` | [users.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/users/controllers/users.controller.ts) |
| PATCH | `/users/me/preferences` | [users.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/users/controllers/users.controller.ts) |
| GET | `/users/presence-summary` | [users.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-auth-service/src/modules/users/controllers/users.controller.ts) |

## Events (inferred from source; verify before a critical change)

- Publishes: `credit.balance.exhausted`, `credit.balance.low`, `credit.grant.renewed`, `log.server`, `user.activated`, `user.created`, `user.deactivated`, `user.deleted`, `user.login`, `user.logout`, `user.reactivated`, `user.role_changed`, `user.temporary_password_issued`, `user.updated`
- Consumes: `billing.credit.topup_reversed`, `billing.credit.topup_succeeded`, `billing.entitlement.reconcile_requested`, `billing.payment.chargeback`, `billing.payment.refunded`, `billing.subscription.activated`, `billing.subscription.cancelled`, `billing.subscription.downgraded`, `billing.subscription.expired`, `billing.subscription.renewed`, `billing.subscription.suspended`, `billing.subscription.upgraded`, `routing.model_cost.published`, `user.notification_requested`
