# RabbitMQ events

Exchange `claw.events`. Rendered from `.ai/manifests/event-graph.json` on every publish; producers and consumers are inferred from source.

| Pattern | Producers | Consumers |
| --- | --- | --- |
| `agent.capability.approved` | claw-agent-service | claw-audit-service |
| `agent.capability.auto_approved` | claw-agent-service | claw-audit-service |
| `agent.capability.cancelled` | claw-agent-service | claw-audit-service |
| `agent.capability.denied` | claw-agent-service | claw-audit-service |
| `agent.capability.executed` | claw-agent-service | claw-audit-service |
| `agent.capability.executing` | — | claw-agent-service, claw-audit-service |
| `agent.capability.expired` | claw-agent-service | claw-audit-service |
| `agent.capability.failed` | claw-agent-service | claw-audit-service |
| `agent.capability.policy_matched` | claw-agent-service | claw-audit-service |
| `agent.capability.proposed` | claw-agent-service | claw-audit-service |
| `agent.capability.rejected` | claw-agent-service | claw-audit-service |
| `agent.capability.rolled_back` | claw-agent-service | claw-audit-service |
| `agent.command_approved` | claw-agent-service | — |
| `agent.command_cancelled` | claw-agent-service | — |
| `agent.command_completed` | claw-agent-service | — |
| `agent.command_rejected` | claw-agent-service | — |
| `agent.command_requested` | claw-agent-service | — |
| `agent.command_streamed` | — | — |
| `agent.device_paired` | claw-agent-service | claw-audit-service |
| `agent.device_revoked` | claw-agent-service | claw-audit-service |
| `agent.mobile_action` | claw-agent-service | claw-audit-service |
| `agent.policy_violated` | claw-agent-service | claw-audit-service |
| `agent.session_connected` | claw-agent-service | claw-audit-service |
| `agent.session_disconnected` | claw-agent-service | claw-audit-service |
| `agent.token_reuse_detected` | claw-agent-service | claw-audit-service |
| `agent.token_rotated` | claw-agent-service | claw-audit-service |
| `ai_action.approved` | claw-workspace-service | claw-audit-service |
| `ai_action.auto_approved` | claw-workspace-service | claw-audit-service |
| `ai_action.denied` | claw-workspace-service | claw-audit-service |
| `ai_action.edited` | claw-workspace-service | claw-audit-service |
| `ai_action.executed` | — | claw-audit-service |
| `ai_action.expired` | claw-workspace-service | claw-audit-service |
| `ai_action.pending_approval` | claw-workspace-service | claw-audit-service |
| `ai_action.policy.created` | claw-workspace-service | claw-audit-service |
| `ai_action.policy.deleted` | claw-workspace-service | claw-audit-service |
| `ai_action.policy.updated` | claw-workspace-service | claw-audit-service |
| `ai_action.rejected` | claw-workspace-service | claw-audit-service |
| `ai_action.suggestion_created` | claw-workspace-service | claw-audit-service |
| `audit.event` | claw-research-service, claw-workspace-service | claw-audit-service |
| `billing.credit.topup_reversed` | — | claw-audit-service, claw-auth-service, claw-payment-service |
| `billing.credit.topup_succeeded` | — | claw-audit-service, claw-auth-service, claw-payment-service |
| `billing.entitlement.reconcile_requested` | — | claw-audit-service, claw-auth-service |
| `billing.payment.chargeback` | — | claw-audit-service, claw-auth-service, claw-payment-service |
| `billing.payment.refunded` | — | claw-audit-service, claw-auth-service, claw-payment-service |
| `billing.subscription.activated` | — | claw-audit-service, claw-auth-service, claw-payment-service |
| `billing.subscription.cancelled` | — | claw-audit-service, claw-auth-service, claw-payment-service |
| `billing.subscription.downgrade_scheduled` | — | claw-audit-service, claw-payment-service |
| `billing.subscription.downgraded` | — | claw-audit-service, claw-auth-service, claw-payment-service |
| `billing.subscription.expired` | — | claw-audit-service, claw-auth-service, claw-payment-service |
| `billing.subscription.past_due` | — | claw-audit-service, claw-payment-service |
| `billing.subscription.renewed` | — | claw-audit-service, claw-auth-service |
| `billing.subscription.suspended` | — | claw-audit-service, claw-auth-service, claw-payment-service |
| `billing.subscription.upgraded` | — | claw-audit-service, claw-auth-service, claw-payment-service |
| `catalog.updated` | — | — |
| `chat.share.published` | — | claw-audit-service, claw-chat-service |
| `chat.share.revoked` | — | claw-audit-service, claw-chat-service |
| `chat.share.safety_rejected` | — | claw-audit-service, claw-chat-service |
| `chat.share.updated` | — | claw-audit-service, claw-chat-service |
| `chat.share.url_regenerated` | — | claw-audit-service, claw-chat-service |
| `chat.share.visibility_changed` | — | claw-audit-service, claw-chat-service |
| `chat_thread.context_toggled` | claw-chat-service | — |
| `chat_thread.memory_toggled` | claw-chat-service | — |
| `connector.created` | claw-connector-service | claw-audit-service |
| `connector.deleted` | claw-connector-service | claw-audit-service |
| `connector.health_checked` | claw-connector-service | claw-audit-service, claw-routing-service |
| `connector.model_exposure_changed` | claw-connector-service | claw-chat-service |
| `connector.synced` | claw-connector-service, claw-ollama-service | claw-audit-service, claw-routing-service |
| `connector.updated` | claw-connector-service, claw-ollama-service | claw-audit-service |
| `context.receipt_written` | claw-chat-service | — |
| `context_pack.attached` | — | — |
| `context_pack.created` | — | — |
| `context_pack.deleted` | — | — |
| `context_pack.detached` | — | — |
| `context_pack.shared` | — | — |
| `context_pack.updated` | — | — |
| `context_pack.used` | — | — |
| `context_pack.version_created` | claw-memory-service | — |
| `context_pack.version_reverted` | claw-memory-service | — |
| `credit.balance.exhausted` | claw-auth-service | — |
| `credit.balance.low` | claw-auth-service | — |
| `credit.grant.renewed` | claw-auth-service | — |
| `file.archive_expanded` | claw-file-service | claw-audit-service |
| `file.chunked` | claw-file-service | claw-audit-service |
| `file.deleted` | claw-file-service | claw-audit-service |
| `file.downloaded` | claw-file-service | claw-audit-service |
| `file.extraction_failed` | claw-file-service | claw-audit-service |
| `file.failed` | claw-file-service | claw-audit-service |
| `file.generated` | — | — |
| `file.ocr_completed` | claw-file-service | claw-audit-service |
| `file.ocr_failed` | claw-file-service | claw-audit-service |
| `file.ocr_started` | claw-file-service | claw-audit-service |
| `file.retention_expired` | claw-file-service | claw-audit-service |
| `file.transcribe_completed` | claw-file-service | — |
| `file.transcribe_failed` | claw-file-service | — |
| `file.transcribe_requested` | claw-file-service | — |
| `file.upload_completed` | claw-file-service | claw-audit-service |
| `file.upload_started` | claw-file-service | claw-audit-service |
| `file.uploaded` | claw-file-service | claw-audit-service |
| `file.video_process_completed` | claw-file-service | claw-audit-service |
| `file.video_process_failed` | claw-file-service | claw-audit-service |
| `file.video_process_requested` | claw-file-service | claw-audit-service |
| `file_generation.failed` | — | — |
| `health.check` | — | — |
| `highlight.job_failed` | claw-live-service | claw-audit-service |
| `highlight.job_finished` | claw-live-service | — |
| `highlight.publication_finished` | claw-live-service | — |
| `image.failed` | claw-image-service | — |
| `image.generated` | — | — |
| `live.run_ended` | claw-live-service | — |
| `llamacpp.binary.installed` | claw-llamacpp-service | claw-audit-service |
| `llamacpp.binary.updated` | claw-llamacpp-service | claw-audit-service |
| `llamacpp.model.crashed` | claw-llamacpp-service | claw-audit-service, claw-routing-service |
| `llamacpp.model.loaded` | claw-llamacpp-service | claw-audit-service, claw-routing-service |
| `llamacpp.model.unloaded` | claw-llamacpp-service | claw-audit-service, claw-routing-service |
| `llamacpp.preflight.overridden` | claw-llamacpp-service | claw-audit-service |
| `llamacpp.pull.completed` | claw-llamacpp-service | claw-audit-service |
| `llamacpp.pull.failed` | claw-llamacpp-service | claw-audit-service |
| `llamacpp.pull.progress` | claw-llamacpp-service | claw-audit-service |
| `llamacpp.pull.started` | claw-llamacpp-service | claw-audit-service |
| `llamacpp.weights.deleted` | claw-llamacpp-service | claw-audit-service |
| `log.server` | claw-agent-service, claw-audit-service, claw-auth-service, claw-chat-service, claw-client-logs-service, claw-connector-service, claw-file-generation-service, claw-file-service, claw-image-service, claw-llamacpp-service, claw-memory-service, claw-ollama-service, claw-payment-service, claw-research-service, claw-routing-service, claw-server-logs-service, claw-workspace-service | — |
| `memory.approved` | claw-memory-service | — |
| `memory.extracted` | claw-memory-service | claw-audit-service |
| `memory.forgotten` | claw-memory-service | — |
| `memory.paused` | — | — |
| `memory.preference.upserted` | claw-workspace-service | — |
| `memory.redacted` | claw-memory-service | — |
| `memory.rejected` | claw-memory-service | — |
| `memory.suggested` | claw-memory-service | — |
| `memory.used` | — | — |
| `message.completed` | claw-chat-service | claw-audit-service, claw-memory-service, claw-routing-service |
| `message.created` | claw-chat-service | claw-routing-service |
| `message.feedback_set` | claw-chat-service | — |
| `message.routed` | claw-chat-service, claw-routing-service | — |
| `model.deleted` | — | claw-routing-service |
| `model.pulled` | — | claw-routing-service |
| `plugin.installed` | claw-plugin-service | claw-audit-service |
| `plugin.invoked` | claw-plugin-service | claw-audit-service |
| `plugin.server.needs_review` | claw-plugin-service | claw-audit-service |
| `plugin.server.registered` | claw-plugin-service | claw-audit-service |
| `plugin.uninstalled` | claw-plugin-service | claw-audit-service |
| `research.deep_job.sources_ready` | claw-research-service | claw-chat-service |
| `router.trace.emitted` | claw-routing-service | claw-chat-service |
| `routing.circuit_breaker.closed` | — | claw-audit-service, claw-routing-service |
| `routing.circuit_breaker.half_open` | — | claw-audit-service |
| `routing.circuit_breaker.opened` | — | claw-audit-service, claw-routing-service |
| `routing.decision_made` | — | claw-audit-service |
| `routing.learned_score.updated` | — | claw-audit-service, claw-routing-service |
| `routing.model_cost.published` | claw-routing-service | claw-auth-service |
| `routing.models.synced` | claw-routing-service | claw-audit-service |
| `routing.no_execution_model` | — | claw-audit-service |
| `routing.policy.changed` | — | claw-audit-service |
| `routing.profile.created` | — | claw-audit-service, claw-routing-service |
| `routing.profile.lifecycle_changed` | — | claw-audit-service, claw-routing-service |
| `routing.profile.updated` | — | claw-audit-service, claw-routing-service |
| `threads.generation_completed` | claw-thread-generation-service | claw-threads-service |
| `threads.generation_failed` | claw-thread-generation-service | claw-audit-service, claw-threads-service |
| `threads.generation_requested` | claw-thread-generation-service | — |
| `user.activated` | claw-auth-service | claw-audit-service |
| `user.created` | claw-auth-service | — |
| `user.deactivated` | claw-auth-service | — |
| `user.deleted` | claw-auth-service, claw-incident-service | claw-agent-service, claw-audit-service, claw-chat-service, claw-client-logs-service, claw-connector-service, claw-file-generation-service, claw-file-service, claw-image-service, claw-live-service, claw-memory-service, claw-payment-service, claw-plugin-service, claw-research-service, claw-routing-service, claw-server-logs-service, claw-thread-generation-service, claw-threads-service, claw-workspace-service |
| `user.login` | claw-auth-service | claw-audit-service |
| `user.logout` | claw-auth-service | claw-audit-service |
| `user.notification_requested` | claw-live-service, claw-plugin-service, claw-research-service, claw-threads-service | claw-auth-service |
| `user.reactivated` | claw-auth-service | — |
| `user.role_changed` | claw-auth-service | — |
| `user.temporary_password_issued` | claw-auth-service | claw-audit-service |
| `user.updated` | claw-auth-service | — |
| `workspace.auto_suggest.tick.completed` | claw-workspace-service | — |
| `workspace.auto_suggest.tick.failed` | claw-workspace-service | — |
| `workspace.auto_suggest.tick.started` | claw-workspace-service | — |
| `workspace.event.ingested` | claw-workspace-service | — |
| `workspace.suggestion.factory_processed` | claw-workspace-service | — |
| `workspace.sync.dlq_sent` | claw-workspace-service | claw-audit-service |
| `workspace.sync.manual_triggered` | claw-workspace-service | claw-audit-service |
| `workspace.sync.paused` | claw-workspace-service | claw-audit-service |
| `workspace.sync.rate_limited` | — | claw-audit-service |
| `workspace.sync.resumed` | claw-workspace-service | claw-audit-service |
| `workspace.sync.run_completed` | claw-workspace-service | claw-audit-service |
| `workspace.sync.run_failed` | claw-workspace-service | claw-audit-service |
| `workspace.sync.run_started` | claw-workspace-service | claw-audit-service |
| `workspace.sync.stale_detected` | claw-workspace-service | claw-audit-service |
| `workspace.webhook.received` | claw-workspace-service | — |
| `workspace.webhook.rejected` | claw-workspace-service | — |
| `workspace.webhook.replayed` | claw-workspace-service | — |
| `workspace_action.approved` | claw-workspace-service | — |
| `workspace_action.bulk_approved` | claw-workspace-service | claw-audit-service |
| `workspace_action.drafted` | claw-workspace-service | — |
| `workspace_action.edited` | claw-workspace-service | claw-audit-service |
| `workspace_action.executed` | claw-workspace-service | — |
| `workspace_action.failed` | claw-workspace-service | — |
| `workspace_action.rejected` | claw-workspace-service | — |
| `workspace_action.stale_blocked` | claw-workspace-service | claw-audit-service |
| `workspace_connector.created` | claw-workspace-service | — |
| `workspace_connector.deleted` | claw-workspace-service | — |
| `workspace_connector.health_checked` | — | — |
| `workspace_connector.synced` | — | — |
| `workspace_connector.updated` | claw-workspace-service | — |
| `workspace_object.synced` | claw-workspace-service | — |
