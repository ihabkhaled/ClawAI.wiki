# claw-live-service

Rendered from `.ai/manifests/` on every publish. Rules for this service: [CLAUDE.md](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/CLAUDE.md) · guide: [service guide](https://github.com/ihabkhaled/ClawAI/blob/main/docs/04-backend/service-guide-live.md).

| Property | Value |
| --- | --- |
| Directory | [apps/claw-live-service](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service) |
| Port | 4022 |
| Database | postgresql |
| Test files | 358 (vitest) |
| Internal packages | @claw/shared-auth, @claw/shared-constants, @claw/shared-entitlements, @claw/shared-rabbitmq, @claw/shared-settings, @claw/shared-settings-nest, @claw/shared-types, @claw/shared-utilities |

## Persistence models

- `HighlightAsset`
- `HighlightCandidate`
- `HighlightClip`
- `HighlightClipEdit`
- `HighlightJob`
- `HighlightJobContinue`
- `HighlightJobModel`
- `HighlightJobRefund`
- `HighlightModelCall`
- `HighlightOauthState`
- `HighlightObservation`
- `HighlightPickReplacement`
- `HighlightPolicyVersion`
- `HighlightProviderCost`
- `HighlightPublication`
- `HighlightRendition`
- `HighlightResearchNote`
- `HighlightRightsAttestation`
- `HighlightScannerHealth`
- `HighlightSignalBucket`
- `HighlightSourceFetchConfig`
- `HighlightSourceFetchDay`
- `HighlightSpendReservation`
- `HighlightStageRun`
- `HighlightTiktokAccount`
- `HighlightTiktokAppConfig`
- `HighlightTiktokPost`
- `HighlightTiktokSend`
- `HighlightTokenHold`
- `HighlightTombstone`
- `HighlightTranscriptSegment`
- `HighlightUpload`
- `HighlightUsageCharge`
- `HighlightVote`
- `HighlightWorkUnit`
- `HighlightYoutubeAccount`
- `HighlightYoutubeAppConfig`
- `HighlightYoutubeQuotaDay`
- `HighlightYoutubeUserQuotaDay`
- `LiveBillingState`
- `LiveEnhancement`
- `LiveFeedEvent`
- `LiveFeedEventVersion`
- `LiveMemorySnapshot`
- `LiveOwedCharge`
- `LivePolicyVersion`
- `LiveProcessingRun`
- `LiveProviderCost`
- `LiveRunTombstone`
- `LiveSessionCoverage`
- `LiveStream`
- `LiveTranscriptSegment`
- `LiveTranslation`
- `LiveUsageCharge`
- `LiveUsageMonth`
- `LiveViewerSession`
- `TunableSetting`
- `TunableSettingHistory`

## HTTP API (104)

| Method | Route | Source |
| --- | --- | --- |
| POST | `/` | [highlight-worker-gateway-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/gateway/controllers/highlight-worker-gateway-internal.controller.ts) |
| POST | `/` | [highlight-worker-gateway-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/gateway/controllers/highlight-worker-gateway-internal.controller.ts) |
| POST | `/` | [highlight-worker-gateway-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/gateway/controllers/highlight-worker-gateway-internal.controller.ts) |
| POST | `/` | [highlight-worker-gateway-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/gateway/controllers/highlight-worker-gateway-internal.controller.ts) |
| POST | `/` | [highlight-worker-gateway-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/gateway/controllers/highlight-worker-gateway-internal.controller.ts) |
| POST | `/` | [highlight-worker-gateway-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/gateway/controllers/highlight-worker-gateway-internal.controller.ts) |
| POST | `/` | [highlight-worker-gateway-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/gateway/controllers/highlight-worker-gateway-internal.controller.ts) |
| POST | `/` | [highlight-worker-gateway-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/gateway/controllers/highlight-worker-gateway-internal.controller.ts) |
| POST | `/` | [highlight-worker-gateway-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/gateway/controllers/highlight-worker-gateway-internal.controller.ts) |
| POST | `/` | [highlight-worker-gateway-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/gateway/controllers/highlight-worker-gateway-internal.controller.ts) |
| POST | `/` | [highlight-worker-gateway-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/gateway/controllers/highlight-worker-gateway-internal.controller.ts) |
| POST | `/` | [highlight-worker-gateway-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/gateway/controllers/highlight-worker-gateway-internal.controller.ts) |
| GET | `/health` | [health.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/health/controllers/health.controller.ts) |
| GET | `/highlights/admin/jobs` | [highlight-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/admin/controllers/highlight-admin.controller.ts) |
| POST | `/highlights/admin/jobs/:id/stop` | [highlight-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/admin/controllers/highlight-admin.controller.ts) |
| GET | `/highlights/admin/overview` | [highlight-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/admin/controllers/highlight-admin.controller.ts) |
| GET | `/highlights/admin/policy` | [highlight-policy-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/admin/controllers/highlight-policy-admin.controller.ts) |
| PUT | `/highlights/admin/policy` | [highlight-policy-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/admin/controllers/highlight-policy-admin.controller.ts) |
| POST | `/highlights/admin/policy/rollback` | [highlight-policy-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/admin/controllers/highlight-policy-admin.controller.ts) |
| GET | `/highlights/admin/source-fetch` | [highlight-source-fetch-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/source-fetch/controllers/highlight-source-fetch-admin.controller.ts) |
| PUT | `/highlights/admin/source-fetch` | [highlight-source-fetch-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/source-fetch/controllers/highlight-source-fetch-admin.controller.ts) |
| POST | `/highlights/admin/source-fetch/test` | [highlight-source-fetch-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/source-fetch/controllers/highlight-source-fetch-admin.controller.ts) |
| GET | `/highlights/admin/tiktok-app` | [highlight-tiktok-app.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/tiktok/controllers/highlight-tiktok-app.controller.ts) |
| PUT | `/highlights/admin/tiktok-app` | [highlight-tiktok-app.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/tiktok/controllers/highlight-tiktok-app.controller.ts) |
| GET | `/highlights/admin/users/:userId/usage` | [highlight-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/admin/controllers/highlight-admin.controller.ts) |
| GET | `/highlights/admin/youtube-app` | [highlight-youtube-app.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/youtube/controllers/highlight-youtube-app.controller.ts) |
| PUT | `/highlights/admin/youtube-app` | [highlight-youtube-app.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/youtube/controllers/highlight-youtube-app.controller.ts) |
| DELETE | `/highlights/clips/:id` | [highlight-clips.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/jobs/controllers/highlight-clips.controller.ts) |
| PATCH | `/highlights/clips/:id` | [highlight-clips.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/jobs/controllers/highlight-clips.controller.ts) |
| POST | `/highlights/clips/:id/edits` | [highlight-clips.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/jobs/controllers/highlight-clips.controller.ts) |
| POST | `/highlights/clips/:id/media-tokens` | [highlight-media-token.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/delivery/controllers/highlight-media-token.controller.ts) |
| POST | `/highlights/clips/:id/publications` | [highlight-publications.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/youtube/controllers/highlight-publications.controller.ts) |
| GET | `/highlights/config` | [highlight-config.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/jobs/controllers/highlight-config.controller.ts) |
| POST | `/highlights/estimates` | [highlight-jobs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/jobs/controllers/highlight-jobs.controller.ts) |
| GET | `/highlights/jobs` | [highlight-jobs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/jobs/controllers/highlight-jobs.controller.ts) |
| POST | `/highlights/jobs` | [highlight-jobs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/jobs/controllers/highlight-jobs.controller.ts) |
| DELETE | `/highlights/jobs/:id` | [highlight-jobs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/jobs/controllers/highlight-jobs.controller.ts) |
| GET | `/highlights/jobs/:id` | [highlight-jobs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/jobs/controllers/highlight-jobs.controller.ts) |
| POST | `/highlights/jobs/:id/cancel` | [highlight-jobs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/jobs/controllers/highlight-jobs.controller.ts) |
| GET | `/highlights/jobs/:id/clips` | [highlight-clips.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/jobs/controllers/highlight-clips.controller.ts) |
| POST | `/highlights/jobs/:id/continue` | [highlight-jobs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/jobs/controllers/highlight-jobs.controller.ts) |
| GET | `/highlights/jobs/:id/maybes` | [highlight-maybes.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/jobs/controllers/highlight-maybes.controller.ts) |
| POST | `/highlights/jobs/:id/maybes/:candidateId/pick` | [highlight-maybes.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/jobs/controllers/highlight-maybes.controller.ts) |
| POST | `/highlights/jobs/:id/publications` | [highlight-publications.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/youtube/controllers/highlight-publications.controller.ts) |
| POST | `/highlights/jobs/:id/resume` | [highlight-jobs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/jobs/controllers/highlight-jobs.controller.ts) |
| GET | `/highlights/jobs/:id/retry-draft` | [highlight-jobs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/jobs/controllers/highlight-jobs.controller.ts) |
| POST | `/highlights/jobs/:id/rights` | [highlight-jobs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/jobs/controllers/highlight-jobs.controller.ts) |
| GET | `/highlights/jobs/:id/stream` | [highlight-stream.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/realtime/controllers/highlight-stream.controller.ts) |
| POST | `/highlights/jobs/:id/tiktok/posts` | [highlight-tiktok-posts.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/tiktok/controllers/highlight-tiktok-posts.controller.ts) |
| GET | `/highlights/media/:token` | [highlight-media.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/delivery/controllers/highlight-media.controller.ts) |
| POST | `/highlights/models/eligibility` | [highlight-jobs.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/jobs/controllers/highlight-jobs.controller.ts) |
| GET | `/highlights/plans` | [highlight-plans.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/policy/controllers/highlight-plans.controller.ts) |
| POST | `/highlights/publications/:id/cancel` | [highlight-publications.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/youtube/controllers/highlight-publications.controller.ts) |
| POST | `/highlights/publications/:id/retry` | [highlight-publications.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/youtube/controllers/highlight-publications.controller.ts) |
| POST | `/highlights/publications/:id/visibility` | [highlight-publications.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/youtube/controllers/highlight-publications.controller.ts) |
| POST | `/highlights/sources/probe` | [highlight-source-probe.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/media/controllers/highlight-source-probe.controller.ts) |
| GET | `/highlights/tiktok/accounts` | [highlight-tiktok-accounts.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/tiktok/controllers/highlight-tiktok-accounts.controller.ts) |
| DELETE | `/highlights/tiktok/accounts/:id` | [highlight-tiktok-accounts.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/tiktok/controllers/highlight-tiktok-accounts.controller.ts) |
| GET | `/highlights/tiktok/accounts/:id/creator-info` | [highlight-tiktok-accounts.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/tiktok/controllers/highlight-tiktok-accounts.controller.ts) |
| POST | `/highlights/tiktok/oauth/complete` | [highlight-tiktok-accounts.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/tiktok/controllers/highlight-tiktok-accounts.controller.ts) |
| POST | `/highlights/tiktok/oauth/start` | [highlight-tiktok-accounts.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/tiktok/controllers/highlight-tiktok-accounts.controller.ts) |
| GET | `/highlights/tiktok/posts` | [highlight-tiktok-posts.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/tiktok/controllers/highlight-tiktok-posts.controller.ts) |
| POST | `/highlights/tiktok/posts/:id/cancel` | [highlight-tiktok-posts.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/tiktok/controllers/highlight-tiktok-posts.controller.ts) |
| POST | `/highlights/uploads` | [highlight-upload.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/upload/controllers/highlight-upload.controller.ts) |
| DELETE | `/highlights/uploads/:id` | [highlight-upload.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/upload/controllers/highlight-upload.controller.ts) |
| GET | `/highlights/uploads/:id` | [highlight-upload.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/upload/controllers/highlight-upload.controller.ts) |
| POST | `/highlights/uploads/:id/chunks/:index` | [highlight-upload.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/upload/controllers/highlight-upload.controller.ts) |
| POST | `/highlights/uploads/:id/complete` | [highlight-upload.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/upload/controllers/highlight-upload.controller.ts) |
| GET | `/highlights/youtube/accounts` | [highlight-youtube-accounts.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/youtube/controllers/highlight-youtube-accounts.controller.ts) |
| DELETE | `/highlights/youtube/accounts/:id` | [highlight-youtube-accounts.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/youtube/controllers/highlight-youtube-accounts.controller.ts) |
| GET | `/highlights/youtube/live-streams` | [highlight-youtube-accounts.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/youtube/controllers/highlight-youtube-accounts.controller.ts) |
| POST | `/highlights/youtube/oauth/complete` | [highlight-youtube-accounts.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/youtube/controllers/highlight-youtube-accounts.controller.ts) |
| POST | `/highlights/youtube/oauth/start` | [highlight-youtube-accounts.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/youtube/controllers/highlight-youtube-accounts.controller.ts) |
| GET | `/highlights/youtube/videos` | [highlight-youtube-accounts.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/highlights/youtube/controllers/highlight-youtube-accounts.controller.ts) |
| POST | `/internal/media-links/describe` | [media-links-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/media-links/controllers/media-links-internal.controller.ts) |
| POST | `/internal/media-links/fetch` | [media-links-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/media-links/controllers/media-links-internal.controller.ts) |
| POST | `/internal/platform-media/deliver` | [platform-media-internal.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/platform-media/controllers/platform-media-internal.controller.ts) |
| GET | `/live/admin/overview` | [admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/admin/controllers/admin.controller.ts) |
| GET | `/live/admin/policy` | [live-policy-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/policy/controllers/live-policy-admin.controller.ts) |
| PUT | `/live/admin/policy` | [live-policy-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/policy/controllers/live-policy-admin.controller.ts) |
| POST | `/live/admin/policy/rollback` | [live-policy-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/policy/controllers/live-policy-admin.controller.ts) |
| POST | `/live/admin/runs/:runId/stop` | [admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/admin/controllers/admin.controller.ts) |
| GET | `/live/admin/users/:userId/usage` | [admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/admin/controllers/admin.controller.ts) |
| GET | `/live/config` | [live-config.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/access/controllers/live-config.controller.ts) |
| POST | `/live/events/:eventId/enhance` | [enhance.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/enhance/controllers/enhance.controller.ts) |
| GET | `/live/events/:eventId/versions` | [history.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/history/controllers/history.controller.ts) |
| DELETE | `/live/history` | [deletion.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/deletion/controllers/deletion.controller.ts) |
| GET | `/live/history` | [history.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/history/controllers/history.controller.ts) |
| DELETE | `/live/history/:sessionId` | [deletion.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/deletion/controllers/deletion.controller.ts) |
| GET | `/live/history/:sessionId/events` | [history.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/history/controllers/history.controller.ts) |
| POST | `/live/history/:sessionId/export` | [history.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/history/controllers/history.controller.ts) |
| POST | `/live/sessions` | [live-sessions.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/sessions/controllers/live-sessions.controller.ts) |
| DELETE | `/live/sessions/:sessionId` | [live-sessions.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/sessions/controllers/live-sessions.controller.ts) |
| PATCH | `/live/sessions/:sessionId` | [live-sessions.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/sessions/controllers/live-sessions.controller.ts) |
| POST | `/live/sessions/:sessionId/approve-credits` | [live-sessions.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/sessions/controllers/live-sessions.controller.ts) |
| POST | `/live/sessions/:sessionId/audio` | [live-capture.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/sessions/controllers/live-capture.controller.ts) |
| POST | `/live/sessions/:sessionId/close` | [live-sessions.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/sessions/controllers/live-sessions.controller.ts) |
| POST | `/live/sessions/:sessionId/heartbeat` | [live-sessions.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/sessions/controllers/live-sessions.controller.ts) |
| GET | `/live/sessions/:sessionId/stream` | [live-stream.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/realtime/controllers/live-stream.controller.ts) |
| POST | `/live/sources/resolve` | [live-sources.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/sessions/controllers/live-sources.controller.ts) |
| GET | `/live/streams/:streamId/hls/:file` | [hls-proxy.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/sources/controllers/hls-proxy.controller.ts) |
| GET | `/live/streams/:streamId/hls/p` | [hls-proxy.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/sources/controllers/hls-proxy.controller.ts) |
| GET | `/live/usage` | [live-usage.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/sessions/controllers/live-usage.controller.ts) |
| GET | `/metrics` | [metrics.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-live-service/src/modules/metrics/controllers/metrics.controller.ts) |

## Events (inferred from source; verify before a critical change)

- Publishes: `highlight.job_failed`, `highlight.job_finished`, `highlight.publication_finished`, `live.run_ended`, `user.notification_requested`
- Consumes: `user.deleted`
