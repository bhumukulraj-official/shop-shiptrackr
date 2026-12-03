# Integration contract — Shopify orders and fulfillment (ShipTrackr)

Status: **proposed; Shopify app, store, minimal read scopes, HMAC secret and webhook version not yet confirmed**. Owner: Client owner + Studio lead. Close ST-01/ST-03 before build.

| Item | Contract |
|---|---|
| Provider / direction | Shopify Admin/API and webhooks; inbound order/fulfillment/tracking fields for one approved store. No outbound carrier tracking, AfterShip or universal-coverage call. |
| Sandbox vs live | Shopify development store/test webhooks and synthetic fulfillments first; live only after client approval. |
| Credentials / scopes | Server-side token/secret reference with minimum order/fulfillment read scopes; rotate at handover. |
| Webhook/callback | Verify HMAC over the required raw payload, validate shop/topic and persist before acknowledging. App authorization/token expiry is surfaced to the operator. |
| Idempotency | Unique shop + provider event ID; replay cannot duplicate or regress shipment state. |
| Failure / timeout | Denied scope, expired token, malformed event, timeout or stale Shopify data leaves a visible retry/unavailable state and no invented carrier status. |
| Retry | Bounded backoff for transient sync/webhook failures; permanent failures stop for operator review. Manual retry reuses the event ID. |
| Data limits | Only approved Shopify order/fulfillment/tracking fields are stored; customer verification tokens are hashed and sequential order IDs are never sufficient for access. |
| Freshness | The tracking page shows last-updated timestamp and source/freshness wording. No carrier API is called and no real-time guarantee is made. |
