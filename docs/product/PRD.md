# Product requirements — ShipTrackr

Status: proposed for client confirmation. Budget envelope: ₹27,500. BRD, per-feature behavior and open decisions: `PILOT_SPEC.md`.

## Business need

Shopify's default tracking looks cheap and off-brand. The pilot must prove a branded tracking page using only Shopify-provided fulfillment/tracking fields. It must not imply carrier aggregation or universal real-time coverage at this price.

## Users and intended result

- **Merchant/operator:** connects the store, configures branding/token/recommended products, reviews sync/webhook status and retries eligible failures.
- **Customer:** uses a valid verification token to view only their own order's branded tracking page and recommended products.
- **Worker/service:** verifies HMAC, syncs approved Shopify fields and updates tracking records; cannot change configuration or invent carrier status.
- **Anonymous/public:** only the token-gated tracking page and published branding/recommendations. See `PILOT_SPEC.md` for the permission matrix.

## Pilot functional requirements

1. **F1:** Connect one Shopify store with minimal read scopes and verified webhooks/HMAC.
2. **F2:** Let customers look up an order with a non-sequential, expiring verification token scoped to one order/store.
3. **F3:** Show a branded shipment status using only Shopify-provided fulfillment/tracking fields, with source and last-updated/freshness wording.
4. **F4:** Display manually configured, published recommended products from the same store.

## Main user journey

The merchant connects one Shopify store and configures branding, token rules and recommended products. A customer opens the tracking link with a valid verification token; the app shows only that order's branded status from Shopify fields, with source and last-updated wording. The merchant sees webhook/sync failures and retries eligible ones. Sequential order IDs and invalid/expired tokens are denied. No carrier API is called, and no universal or guaranteed real-time claim is made.

Domain lifecycle proposal: `ordered → fulfilled → in_transit → delivered_or_exception`.

## Acceptance and success evidence

- Demonstrate F1–F4 using the pass/fail cases in `../engineering/TESTING_STRATEGY.md`; retain sanitized evidence in the handover checklist.
- Prove denied Shopify scope, invalid HMAC, invalid/expired/other-store token, sequential enumeration, stale/missing fulfillment, webhook replay and invalid recommendation before go-live.
- Prove the page matches the approved Shopify field fixture and that no carrier API or universal/real-time claim is present.
- No unsupported claims of carrier coverage, delivery accuracy, real-time updates or sales uplift. Agree numeric targets using client-approved representative orders before acceptance.

## Dependencies and launch constraints

- The client supplies Shopify app/scopes/HMAC, verification-token format/expiry, exact tracking fields/freshness wording and recommended-product configuration (`PILOT_SPEC.md` §3).
- Shipment status comes only from Shopify-provided fields. Carrier/AfterShip aggregation and universal/real-time claims are later-phase items.
- Never expose orders through sequential identifiers. Validate Shopify webhook HMAC.

## Non-functional baseline

Use HTTPS, server-side secrets, secure merchant sessions, hashed/expiring verification tokens, input limits, rate-limited public lookup and audit trails for important writes. UI must expose empty/loading/error states, keyboard-accessible controls and mobile-readable tracking screens. Baseline workload is one store and one branded page, not a carrier platform. Availability, response-time and recovery SLAs are not sold at this price.

## Decisions required before build

See `PILOT_SPEC.md` §3. ST-01 through ST-05 and ST-07 are unresolved build/acceptance blockers; ST-08 is a commercial gate. ST-06 records the resolved decision to restrict the pilot to Shopify-only tracking at ₹27,500, deferring carrier aggregation and universal/real-time claims.
