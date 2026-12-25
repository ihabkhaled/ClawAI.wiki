# claw-research-service

Rendered from `.ai/manifests/` on every publish. Rules for this service: [CLAUDE.md](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/CLAUDE.md) · guide: [service guide](https://github.com/ihabkhaled/ClawAI/blob/main/docs/04-backend/service-guide-research.md).

| Property | Value |
| --- | --- |
| Directory | [apps/claw-research-service](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service) |
| Port | 4016 |
| Database | postgresql |
| Test files | 357 (vitest) |
| Internal packages | @claw/shared-auth, @claw/shared-constants, @claw/shared-entitlements, @claw/shared-rabbitmq, @claw/shared-settings, @claw/shared-settings-nest, @claw/shared-types, @claw/shared-utilities |

## Persistence models

- `FetchJob`
- `FetchStrategyConfig`
- `HostStrategyMemory`
- `PageCache`
- `ResearchBlockedDomain`
- `ResearchCatalogProbe`
- `ResearchCatalogProbeRun`
- `ResearchCatalogSource`
- `ResearchClaim`
- `ResearchClaimEvidence`
- `ResearchCostEntry`
- `ResearchGovernanceConfig`
- `ResearchJob`
- `ResearchJobConfig`
- `ResearchJobPlanLimit`
- `ResearchJobSource`
- `ResearchMediaTranscription`
- `ResearchPlanLimit`
- `ResearchPlatform`
- `ResearchRun`
- `ResearchSource`
- `RuntimeCrawlConfig`
- `RuntimeCrawlPage`
- `RuntimeCrawlRun`
- `SearchProvider`
- `SearchProviderTemplate`
- `SearchRun`
- `TunableSetting`
- `TunableSettingHistory`

## HTTP API (88)

| Method | Route | Source |
| --- | --- | --- |
| GET | `/` | [catalog-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/catalog/controllers/catalog-admin.controller.ts) |
| GET | `/` | [catalog-probe-run.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/catalog/controllers/catalog-probe-run.controller.ts) |
| GET | `/` | [reading-block.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/catalog/controllers/reading-block.controller.ts) |
| POST | `/` | [catalog-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/catalog/controllers/catalog-admin.controller.ts) |
| POST | `/` | [catalog-probe-run.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/catalog/controllers/catalog-probe-run.controller.ts) |
| POST | `/` | [reading-block.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/catalog/controllers/reading-block.controller.ts) |
| DELETE | `/:id` | [catalog-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/catalog/controllers/catalog-admin.controller.ts) |
| DELETE | `/:id` | [reading-block.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/catalog/controllers/reading-block.controller.ts) |
| GET | `/:id` | [catalog-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/catalog/controllers/catalog-admin.controller.ts) |
| GET | `/:id` | [catalog-probe-run.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/catalog/controllers/catalog-probe-run.controller.ts) |
| PATCH | `/:id` | [catalog-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/catalog/controllers/catalog-admin.controller.ts) |
| POST | `/:id/cancel` | [catalog-probe-run.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/catalog/controllers/catalog-probe-run.controller.ts) |
| POST | `/:id/probe` | [catalog-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/catalog/controllers/catalog-admin.controller.ts) |
| GET | `/:id/probes` | [catalog-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/catalog/controllers/catalog-admin.controller.ts) |
| GET | `/candidates` | [catalog-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/catalog/controllers/catalog-internal.controller.ts) |
| GET | `/health` | [health.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/health/health.controller.ts) |
| POST | `/import` | [catalog-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/catalog/controllers/catalog-admin.controller.ts) |
| POST | `/internal/platform-content/read` | [platform-content-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/platform-content/controllers/platform-content-internal.controller.ts) |
| POST | `/internal/research/citations/verify` | [citations-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/validation/controllers/citations-internal.controller.ts) |
| POST | `/internal/research/deep/jobs` | [deep-research-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/deep-research/controllers/deep-research-internal.controller.ts) |
| POST | `/internal/research/deep/jobs/:id/cancel` | [deep-research-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/deep-research/controllers/deep-research-internal.controller.ts) |
| GET | `/internal/research/deep/jobs/:id/evidence` | [deep-research-evidence.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/deep-research/controllers/deep-research-evidence.controller.ts) |
| POST | `/internal/research/deep/jobs/:id/report` | [deep-research-evidence.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/deep-research/controllers/deep-research-evidence.controller.ts) |
| POST | `/internal/research/fetch` | [fetch-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/fetch/controllers/fetch-internal.controller.ts) |
| POST | `/internal/research/runs` | [research-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/research/controllers/research-internal.controller.ts) |
| GET | `/metrics` | [metrics.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/metrics/controllers/metrics.controller.ts) |
| GET | `/research/crawl/runs` | [runtime-crawl.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/runtime-crawl/controllers/runtime-crawl.controller.ts) |
| POST | `/research/crawl/runs` | [runtime-crawl.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/runtime-crawl/controllers/runtime-crawl.controller.ts) |
| GET | `/research/crawl/runs/:id` | [runtime-crawl.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/runtime-crawl/controllers/runtime-crawl.controller.ts) |
| GET | `/research/crawl/runs/:id/pages` | [runtime-crawl.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/runtime-crawl/controllers/runtime-crawl.controller.ts) |
| GET | `/research/deep/admin` | [deep-research-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/deep-research/controllers/deep-research-admin.controller.ts) |
| PATCH | `/research/deep/admin` | [deep-research-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/deep-research/controllers/deep-research-admin.controller.ts) |
| GET | `/research/deep/admin/dashboard` | [deep-research-dashboard.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/deep-research/controllers/deep-research-dashboard.controller.ts) |
| GET | `/research/deep/admin/jobs` | [deep-research-dashboard.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/deep-research/controllers/deep-research-dashboard.controller.ts) |
| DELETE | `/research/deep/admin/plans/:planSlug` | [deep-research-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/deep-research/controllers/deep-research-admin.controller.ts) |
| PUT | `/research/deep/admin/plans/:planSlug` | [deep-research-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/deep-research/controllers/deep-research-admin.controller.ts) |
| GET | `/research/deep/eligibility` | [deep-research.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/deep-research/controllers/deep-research.controller.ts) |
| GET | `/research/deep/jobs` | [deep-research.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/deep-research/controllers/deep-research.controller.ts) |
| POST | `/research/deep/jobs` | [deep-research.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/deep-research/controllers/deep-research.controller.ts) |
| DELETE | `/research/deep/jobs/:id` | [deep-research.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/deep-research/controllers/deep-research.controller.ts) |
| GET | `/research/deep/jobs/:id` | [deep-research.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/deep-research/controllers/deep-research.controller.ts) |
| POST | `/research/deep/jobs/:id/cancel` | [deep-research.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/deep-research/controllers/deep-research.controller.ts) |
| POST | `/research/deep/jobs/:id/chat` | [deep-research.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/deep-research/controllers/deep-research.controller.ts) |
| POST | `/research/fetch` | [fetch.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/fetch/controllers/fetch.controller.ts) |
| GET | `/research/fetch-strategies` | [fetch-strategy.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/fetch/controllers/fetch-strategy.controller.ts) |
| PATCH | `/research/fetch-strategies/:kind` | [fetch-strategy.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/fetch/controllers/fetch-strategy.controller.ts) |
| GET | `/research/fetch/jobs` | [fetch.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/fetch/controllers/fetch.controller.ts) |
| GET | `/research/fetch/jobs/:id` | [fetch.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/fetch/controllers/fetch.controller.ts) |
| GET | `/research/governance` | [research-governance.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/governance/controllers/research-governance.controller.ts) |
| PATCH | `/research/governance` | [research-governance.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/governance/controllers/research-governance.controller.ts) |
| GET | `/research/governance/costs` | [research-governance.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/governance/controllers/research-governance.controller.ts) |
| DELETE | `/research/governance/plans/:planSlug` | [research-governance.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/governance/controllers/research-governance.controller.ts) |
| PUT | `/research/governance/plans/:planSlug` | [research-governance.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/governance/controllers/research-governance.controller.ts) |
| GET | `/research/governance/provider-health` | [research-governance.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/governance/controllers/research-governance.controller.ts) |
| GET | `/research/platforms` | [research-platform.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/platforms/controllers/research-platform.controller.ts) |
| POST | `/research/platforms` | [research-platform.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/platforms/controllers/research-platform.controller.ts) |
| DELETE | `/research/platforms/:id` | [research-platform.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/platforms/controllers/research-platform.controller.ts) |
| GET | `/research/platforms/:id` | [research-platform.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/platforms/controllers/research-platform.controller.ts) |
| PATCH | `/research/platforms/:id` | [research-platform.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/platforms/controllers/research-platform.controller.ts) |
| POST | `/research/platforms/:id/test` | [research-platform.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/platforms/controllers/research-platform.controller.ts) |
| GET | `/research/runs` | [research.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/research/controllers/research.controller.ts) |
| POST | `/research/runs` | [research.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/research/controllers/research.controller.ts) |
| GET | `/research/runs/:id` | [research.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/research/controllers/research.controller.ts) |
| GET | `/research/runtime-crawl/config` | [runtime-crawl-config.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/runtime-crawl/controllers/runtime-crawl-config.controller.ts) |
| PATCH | `/research/runtime-crawl/config` | [runtime-crawl-config.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/runtime-crawl/controllers/runtime-crawl-config.controller.ts) |
| POST | `/research/search` | [search.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/search/controllers/search.controller.ts) |
| GET | `/research/search-provider-templates` | [search-provider-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/search/controllers/search-provider-admin.controller.ts) |
| GET | `/research/search-provider-templates/:id` | [search-provider-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/search/controllers/search-provider-admin.controller.ts) |
| PATCH | `/research/search-provider-templates/:id` | [search-provider-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/search/controllers/search-provider-admin.controller.ts) |
| GET | `/research/search-providers` | [search-provider.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/search/controllers/search-provider.controller.ts) |
| POST | `/research/search-providers` | [search-provider.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/search/controllers/search-provider.controller.ts) |
| DELETE | `/research/search-providers/:id` | [search-provider.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/search/controllers/search-provider.controller.ts) |
| GET | `/research/search-providers/:id` | [search-provider.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/search/controllers/search-provider.controller.ts) |
| PATCH | `/research/search-providers/:id` | [search-provider.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/search/controllers/search-provider.controller.ts) |
| POST | `/research/search-providers/:id/archive` | [search-provider-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/search/controllers/search-provider-admin.controller.ts) |
| POST | `/research/search-providers/:id/clear-credit` | [search-provider-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/search/controllers/search-provider-admin.controller.ts) |
| POST | `/research/search-providers/:id/duplicate` | [search-provider-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/search/controllers/search-provider-admin.controller.ts) |
| POST | `/research/search-providers/:id/test` | [search-provider-try.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/vendor-read/controllers/search-provider-try.controller.ts) |
| POST | `/research/search-providers/:id/try` | [search-provider-try.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/vendor-read/controllers/search-provider-try.controller.ts) |
| GET | `/research/search-providers/:id/usage` | [search-provider-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/search/controllers/search-provider-admin.controller.ts) |
| GET | `/research/search-providers/choices` | [search-provider.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/search/controllers/search-provider.controller.ts) |
| POST | `/research/search-providers/from-template` | [search-provider-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/search/controllers/search-provider-admin.controller.ts) |
| GET | `/research/search-providers/kinds` | [search-provider.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/search/controllers/search-provider.controller.ts) |
| GET | `/research/search-providers/kinds/details` | [search-provider.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/search/controllers/search-provider.controller.ts) |
| POST | `/research/search-providers/vendor-key` | [search-provider-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/search/controllers/search-provider-admin.controller.ts) |
| GET | `/research/search/runs` | [search.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/search/controllers/search.controller.ts) |
| GET | `/research/search/runs/:id` | [search.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/search/controllers/search.controller.ts) |
| GET | `/sources` | [catalog-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-research-service/src/modules/catalog/controllers/catalog-internal.controller.ts) |

## Events (inferred from source; verify before a critical change)

- Publishes: `audit.event`, `log.server`, `research.deep_job.sources_ready`, `user.notification_requested`
- Consumes: `user.deleted`
