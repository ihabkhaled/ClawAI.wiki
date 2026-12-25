# claw-routing-service

Rendered from `.ai/manifests/` on every publish. Rules for this service: [CLAUDE.md](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/CLAUDE.md) · guide: [service guide](https://github.com/ihabkhaled/ClawAI/blob/main/docs/04-backend/service-guide-routing.md).

| Property | Value |
| --- | --- |
| Directory | [apps/claw-routing-service](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service) |
| Port | 4004 |
| Database | postgresql |
| Test files | 192 (vitest) |
| Internal packages | @claw/shared-auth, @claw/shared-constants, @claw/shared-entitlements, @claw/shared-rabbitmq, @claw/shared-settings, @claw/shared-types, @claw/shared-utilities |

## Persistence models

- `AssistantModel`
- `CapabilityEvidence`
- `ModelCostVersion`
- `ModelDeployment`
- `ReplayCase`
- `ReplayRun`
- `RouterAdminOverride`
- `RouterChainEntry`
- `RouterCircuitBreaker`
- `RouterConfiguration`
- `RouterLearnedScore`
- `RouterModelProfile`
- `RouterModelRegistry`
- `RouterProviderAttempt`
- `RouterTopicProfile`
- `RouterWorkflow`
- `RouterWorkspacePrior`
- `RoutingCalibrationSnapshot`
- `RoutingCandidateScore`
- `RoutingDecision`
- `RoutingFeedbackRecord`
- `RoutingOutcomeRecord`
- `RoutingPolicy`
- `SeedExecution`
- `TaxonomyRole`
- `TunableSetting`
- `TunableSettingHistory`

## HTTP API (85)

| Method | Route | Source |
| --- | --- | --- |
| GET | `/health` | [health.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/health/controllers/health.controller.ts) |
| GET | `/internal/assistant-models/:role/candidates` | [assistant-models-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/assistant-models/controllers/assistant-models-internal.controller.ts) |
| GET | `/internal/router-models/context-window/:provider/:model` | [model-context-window-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/router-models/controllers/model-context-window-internal.controller.ts) |
| GET | `/internal/router-models/costs/:provider/:model` | [model-cost-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/router-models/controllers/model-cost-internal.controller.ts) |
| POST | `/internal/router-models/costs/classes` | [model-cost-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/router-models/controllers/model-cost-internal.controller.ts) |
| POST | `/internal/router-models/costs/snapshots` | [model-cost-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/router-models/controllers/model-cost-internal.controller.ts) |
| GET | `/internal/router-models/visibility` | [model-visibility-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/router-models/controllers/model-visibility-internal.controller.ts) |
| POST | `/internal/routing/turn-intent` | [turn-intent-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/routing/controllers/turn-intent-internal.controller.ts) |
| GET | `/metrics` | [metrics.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/metrics/controllers/metrics.controller.ts) |
| GET | `/router-models/costs` | [model-cost.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/router-models/controllers/model-cost.controller.ts) |
| POST | `/router-models/costs` | [model-cost.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/router-models/controllers/model-cost.controller.ts) |
| GET | `/router-models/costs/:provider/:model` | [model-cost.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/router-models/controllers/model-cost.controller.ts) |
| GET | `/router-models/costs/:provider/:model/versions` | [model-cost.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/router-models/controllers/model-cost.controller.ts) |
| GET | `/router-models/costs/catalog` | [model-cost.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/router-models/controllers/model-cost.controller.ts) |
| POST | `/router-models/costs/estimate` | [model-cost.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/router-models/controllers/model-cost.controller.ts) |
| POST | `/router-models/costs/price` | [model-cost.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/router-models/controllers/model-cost.controller.ts) |
| GET | `/router-models/costs/unpriced` | [model-cost.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/router-models/controllers/model-cost.controller.ts) |
| GET | `/router-models/intelligence/:provider/:model` | [model-intelligence.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/router-models/controllers/model-intelligence.controller.ts) |
| PATCH | `/router-models/intelligence/:provider/:model` | [model-intelligence.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/router-models/controllers/model-intelligence.controller.ts) |
| POST | `/router-models/intelligence/:provider/:model/reset` | [model-intelligence.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/router-models/controllers/model-intelligence.controller.ts) |
| GET | `/routing/adaptive-insights` | [routing.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/routing/controllers/routing.controller.ts) |
| GET | `/routing/assistant-models/:role` | [assistant-models.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/assistant-models/controllers/assistant-models.controller.ts) |
| PUT | `/routing/assistant-models/:role` | [assistant-models.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/assistant-models/controllers/assistant-models.controller.ts) |
| GET | `/routing/circuit-breakers` | [reliability.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/reliability/controllers/reliability.controller.ts) |
| GET | `/routing/circuit-breakers/:scope` | [reliability.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/reliability/controllers/reliability.controller.ts) |
| POST | `/routing/circuit-breakers/:scope/reset` | [reliability.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/reliability/controllers/reliability.controller.ts) |
| POST | `/routing/classify` | [classifier.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/classifier/controllers/classifier.controller.ts) |
| GET | `/routing/configurations` | [router-configuration-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/router-configuration-admin/controllers/router-configuration-admin.controller.ts) |
| POST | `/routing/configurations` | [router-configuration-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/router-configuration-admin/controllers/router-configuration-admin.controller.ts) |
| GET | `/routing/configurations/:id` | [router-configuration-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/router-configuration-admin/controllers/router-configuration-admin.controller.ts) |
| PATCH | `/routing/configurations/:id` | [router-configuration-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/router-configuration-admin/controllers/router-configuration-admin.controller.ts) |
| PATCH | `/routing/configurations/:id/entries` | [router-configuration-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/router-configuration-admin/controllers/router-configuration-admin.controller.ts) |
| POST | `/routing/configurations/:id/publish` | [router-configuration-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/router-configuration-admin/controllers/router-configuration-admin.controller.ts) |
| POST | `/routing/configurations/disable` | [router-configuration-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/router-configuration-admin/controllers/router-configuration-admin.controller.ts) |
| POST | `/routing/configurations/enable` | [router-configuration-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/router-configuration-admin/controllers/router-configuration-admin.controller.ts) |
| GET | `/routing/configurations/selectable-deployments` | [router-configuration-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/router-configuration-admin/controllers/router-configuration-admin.controller.ts) |
| GET | `/routing/decisions/:id/legacy-vs-cloud` | [routing.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/routing/controllers/routing.controller.ts) |
| GET | `/routing/decisions/:threadId` | [routing.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/routing/controllers/routing.controller.ts) |
| GET | `/routing/decisions/detail/:id` | [routing.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/routing/controllers/routing.controller.ts) |
| POST | `/routing/detect-language` | [language-detection.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/language-detection/controllers/language-detection.controller.ts) |
| POST | `/routing/detect-modality` | [modality-detection.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/modality-detection/controllers/modality-detection.controller.ts) |
| GET | `/routing/education/model-profiles` | [routing.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/routing/controllers/routing.controller.ts) |
| GET | `/routing/education/snapshot` | [routing.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/routing/controllers/routing.controller.ts) |
| GET | `/routing/education/topic-profiles` | [routing.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/routing/controllers/routing.controller.ts) |
| POST | `/routing/evaluate` | [routing.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/routing/controllers/routing.controller.ts) |
| POST | `/routing/evaluate-shadow` | [evaluate-shadow.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/route-evaluator/controllers/evaluate-shadow.controller.ts) |
| POST | `/routing/evaluate-v2` | [route-evaluator.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/route-evaluator/controllers/route-evaluator.controller.ts) |
| POST | `/routing/learning-loop/feedback` | [learning-loop.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/learning-loop/controllers/learning-loop.controller.ts) |
| GET | `/routing/learning-loop/profile/:profileKey` | [learning-loop.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/learning-loop/controllers/learning-loop.controller.ts) |
| GET | `/routing/model-sizes` | [model-size.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/router-models/controllers/model-size.controller.ts) |
| GET | `/routing/models` | [router-models.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/router-models/controllers/router-models.controller.ts) |
| POST | `/routing/models` | [router-models.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/router-models/controllers/router-models.controller.ts) |
| DELETE | `/routing/models/:id` | [router-models.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/router-models/controllers/router-models.controller.ts) |
| GET | `/routing/models/:id` | [router-models.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/router-models/controllers/router-models.controller.ts) |
| PATCH | `/routing/models/:id` | [router-models.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/router-models/controllers/router-models.controller.ts) |
| GET | `/routing/models/:id/overrides` | [router-models.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/router-models/controllers/router-models.controller.ts) |
| DELETE | `/routing/models/:id/overrides/:fieldName` | [router-models.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/router-models/controllers/router-models.controller.ts) |
| POST | `/routing/models/discovery/run` | [router-models.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/router-models/controllers/router-models.controller.ts) |
| POST | `/routing/models/sync` | [router-sync.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/sync/controllers/router-sync.controller.ts) |
| GET | `/routing/observability/summary` | [observability.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/observability/controllers/observability.controller.ts) |
| POST | `/routing/playground/analyze-semantic` | [playground.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/playground/controllers/playground.controller.ts) |
| GET | `/routing/policies` | [routing.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/routing/controllers/routing.controller.ts) |
| POST | `/routing/policies` | [routing.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/routing/controllers/routing.controller.ts) |
| DELETE | `/routing/policies/:id` | [routing.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/routing/controllers/routing.controller.ts) |
| GET | `/routing/policies/:id` | [routing.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/routing/controllers/routing.controller.ts) |
| PATCH | `/routing/policies/:id` | [routing.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/routing/controllers/routing.controller.ts) |
| GET | `/routing/recovery/stats` | [routing.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/routing/controllers/routing.controller.ts) |
| POST | `/routing/replay` | [routing.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/routing/controllers/routing.controller.ts) |
| POST | `/routing/replay/cases/:caseId/promote` | [routing.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/routing/controllers/routing.controller.ts) |
| POST | `/routing/replay/cases/:caseId/review` | [routing.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/routing/controllers/routing.controller.ts) |
| GET | `/routing/replay/legacy-vs-cloud` | [routing.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/routing/controllers/routing.controller.ts) |
| GET | `/routing/replay/runs` | [routing.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/routing/controllers/routing.controller.ts) |
| GET | `/routing/replay/runs/:runId/cases` | [routing.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/routing/controllers/routing.controller.ts) |
| GET | `/routing/replay/runs/:runId/export` | [routing.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/routing/controllers/routing.controller.ts) |
| GET | `/routing/replay/runs/:runId/suspicious` | [routing.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/routing/controllers/routing.controller.ts) |
| GET | `/routing/replay/runs/compare` | [routing.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/routing/controllers/routing.controller.ts) |
| POST | `/routing/score` | [scoring.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/scoring/controllers/scoring.controller.ts) |
| GET | `/routing/taxonomy/domains` | [taxonomy.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/taxonomy/controllers/taxonomy.controller.ts) |
| GET | `/routing/taxonomy/roles` | [taxonomy.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/taxonomy/controllers/taxonomy.controller.ts) |
| POST | `/routing/taxonomy/roles` | [taxonomy.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/taxonomy/controllers/taxonomy.controller.ts) |
| GET | `/routing/taxonomy/roles/:id` | [taxonomy.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/taxonomy/controllers/taxonomy.controller.ts) |
| GET | `/routing/tunable-settings` | [admin-tunable-settings.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/tunable-settings/controllers/admin-tunable-settings.controller.ts) |
| DELETE | `/routing/tunable-settings/:key` | [admin-tunable-settings.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/tunable-settings/controllers/admin-tunable-settings.controller.ts) |
| PUT | `/routing/tunable-settings/:key` | [admin-tunable-settings.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/tunable-settings/controllers/admin-tunable-settings.controller.ts) |
| GET | `/routing/tunable-settings/:key/history` | [admin-tunable-settings.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-routing-service/src/modules/tunable-settings/controllers/admin-tunable-settings.controller.ts) |

## Events (inferred from source; verify before a critical change)

- Publishes: `log.server`, `message.routed`, `router.trace.emitted`, `routing.model_cost.published`, `routing.models.synced`
- Consumes: `connector.health_checked`, `connector.synced`, `llamacpp.model.crashed`, `llamacpp.model.loaded`, `llamacpp.model.unloaded`, `message.completed`, `message.created`, `model.deleted`, `model.pulled`, `routing.circuit_breaker.closed`, `routing.circuit_breaker.opened`, `routing.learned_score.updated`, `routing.profile.created`, `routing.profile.lifecycle_changed`, `routing.profile.updated`, `user.deleted`
