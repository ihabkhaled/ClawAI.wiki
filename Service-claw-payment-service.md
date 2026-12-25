# claw-payment-service

Rendered from `.ai/manifests/` on every publish. Rules for this service: [CLAUDE.md](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/CLAUDE.md) · guide: [service guide](https://github.com/ihabkhaled/ClawAI/blob/main/docs/04-backend/service-guide-payment.md).

| Property | Value |
| --- | --- |
| Directory | [apps/claw-payment-service](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service) |
| Port | 4018 |
| Database | postgresql |
| Test files | 155 (vitest) |
| Internal packages | @claw/shared-auth, @claw/shared-constants, @claw/shared-entitlements, @claw/shared-rabbitmq, @claw/shared-settings, @claw/shared-types, @claw/shared-utilities |

## Persistence models

- `BillingCustomer`
- `CheckoutSession`
- `FxQuote`
- `GatewayConfiguration`
- `GatewayPlanMapping`
- `IdempotencyRecord`
- `InboxEvent`
- `Invoice`
- `InvoiceDelivery`
- `InvoiceLine`
- `OutboxEvent`
- `PaymentMethod`
- `PaymentTransaction`
- `ProrationQuote`
- `ReconciliationDivergence`
- `ReconciliationRun`
- `Refund`
- `RefundResolution`
- `SeedExecution`
- `Subscription`
- `TunableSetting`
- `TunableSettingHistory`
- `WebhookEvent`

## HTTP API (47)

| Method | Route | Source |
| --- | --- | --- |
| GET | `/admin/billing/dashboard` | [billing-dashboard.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/billing-dashboard/controllers/billing-dashboard.controller.ts) |
| GET | `/admin/billing/dashboard/price-version-counts` | [billing-dashboard.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/billing-dashboard/controllers/billing-dashboard.controller.ts) |
| POST | `/admin/billing/reconciliation` | [reconciliation-admin.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/reconciliation/controllers/reconciliation-admin.controller.ts) |
| POST | `/admin/billing/refunds` | [refund.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/refunds/controllers/refund.controller.ts) |
| GET | `/admin/billing/refunds/:refundId/gateway-state` | [refund.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/refunds/controllers/refund.controller.ts) |
| POST | `/admin/billing/refunds/:refundId/resolution` | [refund.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/refunds/controllers/refund.controller.ts) |
| GET | `/admin/billing/refunds/refundable-transactions` | [refund.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/refunds/controllers/refund.controller.ts) |
| GET | `/admin/billing/refunds/topup-transactions` | [topup-refund.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/refunds/controllers/topup-refund.controller.ts) |
| GET | `/admin/billing/tunable-settings` | [admin-tunable-settings.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/tunable-settings/controllers/admin-tunable-settings.controller.ts) |
| DELETE | `/admin/billing/tunable-settings/:key` | [admin-tunable-settings.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/tunable-settings/controllers/admin-tunable-settings.controller.ts) |
| PUT | `/admin/billing/tunable-settings/:key` | [admin-tunable-settings.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/tunable-settings/controllers/admin-tunable-settings.controller.ts) |
| GET | `/admin/billing/tunable-settings/:key/history` | [admin-tunable-settings.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/tunable-settings/controllers/admin-tunable-settings.controller.ts) |
| GET | `/admin/billing/users/:userId/subscription` | [admin-user-billing.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/admin-user-billing/controllers/admin-user-billing.controller.ts) |
| GET | `/admin/payment-gateways` | [admin-gateway-config.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/gateway-config/controllers/admin-gateway-config.controller.ts) |
| PUT | `/admin/payment-gateways/:gateway` | [admin-gateway-config.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/gateway-config/controllers/admin-gateway-config.controller.ts) |
| POST | `/billing/checkout-sessions` | [checkout.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/checkout/controllers/checkout.controller.ts) |
| GET | `/billing/checkout-sessions/:id` | [checkout.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/checkout/controllers/checkout.controller.ts) |
| POST | `/billing/checkout-sessions/:id/complete-paymob` | [checkout.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/checkout/controllers/checkout.controller.ts) |
| POST | `/billing/checkout-sessions/:id/complete-paypal` | [checkout.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/checkout/controllers/checkout.controller.ts) |
| POST | `/billing/checkout-sessions/:id/complete-paypal-sdk` | [checkout.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/checkout/controllers/checkout.controller.ts) |
| POST | `/billing/credit-topup/checkout-sessions` | [credit-topup.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/checkout/controllers/credit-topup.controller.ts) |
| GET | `/billing/credit-topup/checkout-sessions/:id` | [credit-topup.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/checkout/controllers/credit-topup.controller.ts) |
| GET | `/billing/credit-topup/packages` | [credit-topup.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/checkout/controllers/credit-topup.controller.ts) |
| GET | `/billing/display-currency` | [public-display-currency.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/display-fx/controllers/public-display-currency.controller.ts) |
| GET | `/billing/gateways` | [checkout-gateways.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/gateway-config/controllers/checkout-gateways.controller.ts) |
| GET | `/billing/invoices` | [subscriptions.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/subscriptions/controllers/subscriptions.controller.ts) |
| GET | `/billing/invoices/:id/pdf` | [subscriptions.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/subscriptions/controllers/subscriptions.controller.ts) |
| GET | `/billing/me` | [subscriptions.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/subscriptions/controllers/subscriptions.controller.ts) |
| POST | `/billing/payment-method-setup-sessions` | [checkout.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/checkout/controllers/checkout.controller.ts) |
| GET | `/billing/payment-method-setup-sessions/:id` | [checkout.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/checkout/controllers/checkout.controller.ts) |
| GET | `/billing/payment-methods` | [subscriptions.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/subscriptions/controllers/subscriptions.controller.ts) |
| DELETE | `/billing/payment-methods/:id` | [subscriptions.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/subscriptions/controllers/subscriptions.controller.ts) |
| GET | `/billing/plans` | [checkout.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/checkout/controllers/checkout.controller.ts) |
| DELETE | `/billing/subscription` | [subscriptions.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/subscriptions/controllers/subscriptions.controller.ts) |
| POST | `/billing/subscription/cancel` | [subscriptions.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/subscriptions/controllers/subscriptions.controller.ts) |
| POST | `/billing/subscription/change/confirm` | [subscriptions.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/subscriptions/controllers/subscriptions.controller.ts) |
| POST | `/billing/subscription/change/quote` | [subscriptions.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/subscriptions/controllers/subscriptions.controller.ts) |
| POST | `/billing/subscription/resume` | [subscriptions.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/subscriptions/controllers/subscriptions.controller.ts) |
| GET | `/health` | [health.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/health/health.controller.ts) |
| GET | `/internal/payments/subscriptions/:id/status` | [internal-payments.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/internal-payments/controllers/internal-payments.controller.ts) |
| GET | `/internal/payments/transactions/:id/status` | [internal-payments.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/internal-payments/controllers/internal-payments.controller.ts) |
| GET | `/internal/payments/users/:userId/entitlement` | [internal-payments.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/internal-payments/controllers/internal-payments.controller.ts) |
| GET | `/metrics` | [metrics.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/metrics/controllers/metrics.controller.ts) |
| POST | `/payments/webhooks/paymob` | [paymob-webhook.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/webhooks/controllers/paymob-webhook.controller.ts) |
| POST | `/payments/webhooks/paymob/card-token` | [paymob-webhook.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/webhooks/controllers/paymob-webhook.controller.ts) |
| POST | `/payments/webhooks/paymob/transaction` | [paymob-webhook.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/webhooks/controllers/paymob-webhook.controller.ts) |
| POST | `/payments/webhooks/paypal` | [paypal-webhook.controller.ts](https://github.com/ihabkhaled/ClawAI/blob/main/apps/claw-payment-service/src/modules/webhooks/controllers/paypal-webhook.controller.ts) |

## Events (inferred from source; verify before a critical change)

- Publishes: `billing.credit.topup_reversed`, `log.server`
- Consumes: `billing.credit.topup_succeeded`, `billing.payment.chargeback`, `billing.payment.refunded`, `billing.subscription.activated`, `billing.subscription.cancelled`, `billing.subscription.downgrade_scheduled`, `billing.subscription.downgraded`, `billing.subscription.expired`, `billing.subscription.past_due`, `billing.subscription.suspended`, `billing.subscription.upgraded`, `user.deleted`
