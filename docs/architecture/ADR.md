# Architecture Decision Records — ShipTrackr

These records cover the ₹27,500 bounded pilot for one Shopify store and Shopify-only branded tracking.

## ADR-001 — Next.js full-stack application with one Shopify integration

- **Status:** Accepted
- **Context:** The original “like AfterShip” wording implied carrier aggregation in addition to Shopify. Two outside integrations and universal/real-time claims exceed the lower-band price. The core job is a branded tracking page from data the merchant already has.
- **Decision:** Use one maintained Next.js full-stack application with one Shopify integration. Read only the approved order/fulfillment/tracking fields and render the branded page. Do not add a carrier/AfterShip adapter, universal coverage or a recommendation engine.
- **Consequences:** The pilot has one provider contract and honest freshness wording. The client must close Shopify scopes/fields before build. Carrier aggregation or additional stores requires a new ADR and scope/price review.

## ADR-002 — PostgreSQL for store, shipment and token records

- **Status:** Accepted
- **Context:** Customers must not enumerate orders, and Shopify webhooks can repeat. Tracking data must be traceable to Shopify and a last-updated time.
- **Decision:** Use PostgreSQL for `Store`, `OrderRef`, `Shipment`, `TrackingAccess`, `RecommendedProduct`, `ProviderEvent` and `AuditEntry`. Store verification tokens only as hashes, scoped to one order/store with expiry. Enforce unique provider event IDs and map only approved Shopify fields, retaining source/last-updated metadata.
- **Consequences:** Token access and shipment history are auditable. The client must approve token expiry, retention and field mapping. Exact indexes/retention are set after ST-01 to ST-05 close.

## ADR-003 — Merchant/operator and token-gated customer access

- **Status:** Accepted
- **Context:** The tracking page is customer-facing, but order data is private. Sequential order IDs must not become an enumeration API.
- **Decision:** Use maintained merchant/operator authentication with secure sessions and store-scoped authorization. Give customers random/signed, short-lived verification tokens scoped to one order/store; store only token hashes. Verify Shopify HMAC over the raw payload for webhooks. Worker may sync approved fields but cannot change configuration or invent status.
- **Consequences:** No customer account or public order list is built. Token expiry/revocation, operator offboarding and Shopify secret rotation become handover items. A customer portal or multi-store service needs a new ADR and price.

## ADR-004 — Shopify-only status mapping with honest freshness

- **Status:** Accepted
- **Context:** Carrier aggregation would add a second provider and create freshness expectations the pilot cannot guarantee. Shopify already supplies fulfillment/tracking fields for the core branded page.
- **Decision:** Map only the approved Shopify order/fulfillment/tracking fields into `ordered → fulfilled → in_transit → delivered_or_exception`. Display the source and last-updated timestamp and state that freshness depends on Shopify/carrier updates. Process verified webhooks idempotently and show stale/missing data honestly. Do not call carrier APIs or claim universal/real-time coverage.
- **Consequences:** The page is useful without a second provider, but status detail is limited to Shopify data. The client must approve the mapping and wording. Carrier aggregation requires a later provider contract, freshness/SLA review and scope/price decision.
