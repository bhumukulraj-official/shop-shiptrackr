# Testing and acceptance — ShipTrackr

Status: **cases defined; execution not yet recorded**. Use an approved Shopify development store and synthetic orders/fulfillments. Every case needs fixture, environment, result, timestamp, reviewer and sanitized evidence.

## Feature acceptance cases

| ID | Feature | Pass case | Fail case |
|---|---|---|---|
| ST-F1-P / ST-F1-F | Connect Shopify store | **Pass:** the approved store authorizes with minimal read scopes and verified webhook/HMAC; store/scope/status is recorded. | **Fail:** denied scope, expired token, invalid HMAC or failed subscription leaves the store inactive with sanitized retry guidance; worker cannot connect; cross-store access is denied. |
| ST-F2-P / ST-F2-F | Token order lookup | **Pass:** a valid unexpired token scoped to one order/store shows only that order's branded page. | **Fail:** invalid/expired/mismatched token, sequential order ID or another store's token returns a generic denial and no order details; rate limits apply; no order list is exposed. |
| ST-F3-P / ST-F3-F | Branded Shopify status | **Pass:** approved Shopify fulfillment/tracking fields map to the expected branded status with source and last-updated wording. | **Fail:** missing/stale data shows a truthful state and never invents carrier status; webhook failure is retryable; customer cannot alter status; cross-store data is denied; no carrier API is called. |
| ST-F4-P / ST-F4-F | Recommended products | **Pass:** manually configured published store products render in the approved order with valid links. | **Fail:** invalid/unavailable/cross-store product is omitted with an operator warning and the tracking page still renders; no recommendations hides the block; customer/worker cannot change configuration. |

## State, webhook and freshness checks

- Verify every transition in `PILOT_SPEC.md` §"State and action rules", including no fulfillment, unknown/stale status, delivered/exception and token expiry/revocation.
- Replay Shopify webhooks and confirm no duplicate shipment or state regression; verify raw-payload HMAC handling.
- Test the exact Shopify field mapping and confirm the page's source/last-updated wording matches the fixture; no universal/real-time claim appears.
- Confirm token entropy/format, expiry, revocation and rate limiting; sequential IDs cannot enumerate orders.

## Security and operational checks

- Customer cannot access another order/store or configuration; worker cannot change store/recommendations; merchant cannot access another store.
- Logs/exports exclude Shopify tokens, verification tokens and unapproved order/customer fields; token hashes are not reversible.
- Staging smoke, backup restore and one representative order/fulfillment/tracking-page verification are recorded before M3. Shopify test versus live evidence is labelled.

## Release gate / evidence register

No unresolved critical/high security, order-enumeration or data-loss defect is accepted. The business owner approves F1–F4, token/field/freshness policy and exclusions. All current results are **NOT RUN**.

| Evidence item | Required record |
|---|---|
| Test execution | Test ID, fixture ID, environment, result, timestamp and reviewer |
| Tracking evidence | Shopify field fixture, mapped status, source/last-updated wording and sanitized page result |
| Access evidence | Token scope/expiry/revocation, denied enumeration and webhook replay result |
| Handover | Accepted limitations, credential/retention owner and client signatory |
