# Scope and commercial plan — ShipTrackr

**Proposed bounded pilot, pending client acceptance.** Price: **₹27,500**. Scope changes need a written change request. The original request remains in `internal-files/request.md`; this file records the recommended pilot boundary after the delivery review.

## Included pilot

1. **F1:** One Shopify store with minimal read scopes and verified webhooks/HMAC.
2. **F2:** Customer order lookup using a non-sequential, expiring verification token scoped to one order/store.
3. **F3:** Branded tracking page using only Shopify-provided fulfillment/tracking fields, with source and last-updated/freshness wording.
4. **F4:** Manually configured, published recommended products from the same store.

One store, one branded tracking page, one verification-token scheme and one production environment. No carrier API is called.

## Explicitly excluded / later phase

Carrier/AfterShip-style aggregation, universal carrier coverage, guaranteed real-time updates and an upsell recommendation engine. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Provisional development allocation

| Work package | Amount |
|---|---:|
| Brief, prototype and provider feasibility | ₹5,500 |
| Implement the approved pilot workflow | ₹15,125 |
| Acceptance tests and defect corrections | ₹4,125 |
| Deployment instructions and handover | ₹2,750 |
| **Total** | **₹27,500** |

Allocation is illustrative, not a committed invoice breakdown. Taxes, hosting, domains, AI usage, storage/video, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees are excluded provisionally and paid directly by the client. Confirm tax-inclusive/exclusive treatment before issuing a quote. No recurring provider fee is implied to be included in this one-time budget.

## Proposed delivery gates

| Gate | Work / evidence | Client approval |
|---|---|---|
| M1 — scope feasibility | Shopify app/scopes/HMAC, token format/expiry, exact fields/freshness wording, branding and recommendations confirmed | Owner approves the bounded scope and baseline fixtures |
| M2 — reviewable pilot | F1–F4 demonstrated on staging with denied scope, invalid HMAC, invalid/expired/other-store token, enumeration, stale data, webhook replay and invalid recommendation evidence | Owner reviews artifacts and requests in-scope corrections |
| M3 — handover | Acceptance tests, repository/export, deployment instructions, backup/restore evidence and sanitized order/tracking records | Named signatory records final acceptance |

Payment proposal (negotiable): 50% ₹13,750 on accepted quote/agreement; 50% ₹13,750 on the agreed final review gate. Payment rows are separate from technical milestones. Never mark funds received from a user screenshot alone.

## Changes, timing and dependencies

No delivery date is promised until M1 confirms Shopify access and field mapping. Estimate duration after M1. Carrier aggregation, extra stores, recommendation engines or previously excluded promises require a written change request with revised price/date. Revision count, warranty length, maintenance pricing, cancellation/refund rules and IP transfer terms remain open commercial decisions, not assumed free services.

## Go / no-go conditions

- Never expose orders through sequential identifiers. Verification tokens are non-sequential, scoped and expiring.
- Shipment status uses only Shopify-provided fields. Carrier freshness is provider-dependent and stated on the page.
- Validate Shopify webhook HMAC. No carrier API is called and no universal/real-time claim is made.
- Carrier/AfterShip aggregation requires a later written change request.
