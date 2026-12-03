# Architecture — ShipTrackr

Status: proposed minimal design for the ₹27,500 bounded pilot. No source code, migrations or runtime behavior is claimed to exist. Explicit decisions are in `ADR.md`.

## Deployment shape and modules

**One Next.js full-stack application with one Shopify integration.** Modules: merchant identity/store connection → verified Shopify webhook/sync → approved order/fulfillment field mapping → verification-token lookup → branded tracking page → manual recommended products → audit/error handling. Every mutation passes server-side validation and store-scope authorization. No carrier/AfterShip adapter exists.

Data flow: Shopify order/fulfillment webhook or approved read → HMAC/scope validation → idempotent shipment update → token-gated branded page → source/last-updated wording. Webhook processing is idempotent and retryable; page rendering is synchronous. Missing/stale data is shown honestly and never replaced with an invented carrier status.

## Conceptual data model and access

- `Store(id,businessId,shopDomain,tokenRef,scopes,status,connectedAt)` — Merchant read/write; Worker read. Unique approved shop.
- `OrderRef(id,storeId,providerOrderId,orderReference,status,lastSyncedAt)` — Merchant read; Worker create/update; Customer access only through valid token.
- `Shipment(id,orderRefId,carrier,trackingRef,status,sourceFields,lastUpdatedAt)` — Merchant read; Worker create/update from approved Shopify fields; Customer read own via token.
- `TrackingAccess(id,orderRefId,tokenHash,expiresAt,revokedAt)` — Merchant read/revoke; Worker create; Customer access with valid token only. Token is hashed and scoped to one order/store.
- `RecommendedProduct(id,storeId,productHandle,displayOrder,text,status)` — Merchant read/write; Worker read; Customer read published only.
- `ProviderEvent(id,storeId,providerEventId,payloadHash,processedAt)` — Worker create; unique provider event ID.
- `AuditEntry(actor,action,resource,timestamp,outcome)` — Merchant read; service append. Redact tokens and customer/order fields.

All entities carry stable IDs, business/store scope and created/updated timestamps. Foreign keys prevent cross-store/order/shipment/token relationships. Only approved Shopify fields are stored, with source/last-updated metadata. Exact indexes/retention are implemented after ST-01 to ST-05 close.

## State flow and invariants

`ordered → fulfilled → in_transit → delivered_or_exception`

- Verified Shopify order/fulfillment sync: `ordered → fulfilled` when Shopify reports fulfillment; no fulfillment remains `ordered`.
- Shopify tracking status mapping: `fulfilled → in_transit` only when the approved Shopify field indicates it; no carrier API is called.
- Shopify delivered/exception mapping: `in_transit → delivered_or_exception`; unknown/stale data remains visible with last-updated wording and does not invent a status.
- Webhook replay uses the provider event ID and cannot duplicate or regress a shipment state.
- Token expiry/revocation denies access without changing the underlying order/shipment record.

Reject actions that do not apply to the current state and use version/transaction guards on competing mutations. A failed webhook/sync preserves retryable state and visible evidence. No public page or preview changes shipment state.

## Security and privacy model

- Single-store scope. Every store, order, shipment, token and recommendation query checks store ownership; public routes expose only the token-gated tracking page and published recommendations.
- Use maintained merchant auth with secure sessions. Customers receive random/signed, short-lived tokens scoped to one order/store; only token hashes are stored. Sequential IDs are never authorization.
- Verify Shopify HMAC over the required raw payload, reject stale/replayed events when supported, and persist before acknowledging. Rate-limit public lookup.
- Store Shopify tokens server-side as encrypted secret references and rotate at handover. Validate shop domain, token, product handles and field values; sanitize rendered branding/text.
- Record audit entries for connection, sync, token issue/revoke, configuration and denied attempts; redact tokens and customer/order fields from logs.
- Use Shopify development stores and synthetic orders until production approval. Agree retention/backup and provider terms before live orders.

## Product-specific safety / design decisions

- Sequential order IDs are never sufficient for access; verification tokens are scoped and expiring.
- Shipment status uses only Shopify-provided fields; freshness is provider-dependent and stated.
- No carrier API is called and no universal/real-time claim is made.
- Carrier/AfterShip aggregation is a later-phase decision.

These decisions are recorded with Status, Context, Decision and Consequences in `ADR.md`.
