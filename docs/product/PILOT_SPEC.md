# Pilot specification — ShipTrackr

Status: **Proposed for client confirmation**. Price: **₹27,500**. Buyer: Shopify D2C Brand. This file supplies the BRD, FRD-level behavior and open-decision register. `PRD.md` remains the feature source; `SCOPE.md` remains the commercial boundary.

## 1. Business requirements (BRD)

### Business need and payer

Shopify's default tracking looks cheap and off-brand. The buyer is one Shopify D2C brand owner/operator. The buyer pays the studio **₹27,500**; tax treatment is unconfirmed. The client pays Shopify, hosting and other provider fees directly.

### Current workflow and cost baseline

Today customers ask for order status by email/WhatsApp and staff look up Shopify or carrier pages before replying. Cost sits in repetitive support time, slow branded experience and any carrier-tracking subscription. Before M1, confirm orders and tracking queries per month, handling minutes per query and current carrier/tool spend; no support-volume reduction or delivery-speed claim is made.

### Jobs to be done

1. Connect one Shopify store with minimal read scopes and verified webhooks.
2. Let a customer look up an order using a non-sequential verification token.
3. Show a branded tracking page using only Shopify-provided fulfillment/tracking fields, with honest freshness wording.
4. Display manually configured recommended products.

### Client-showable outcome

The client can show a branded tracking page for a verified order, populated only from Shopify fulfillment/tracking fields, with a clear “last updated/source” statement. Sequential order IDs cannot expose another order, invalid tokens are denied, and recommended products are manually configured. Carrier aggregation and universal/real-time claims are not part of the pilot.

### Constraints and assumptions

- One store, one branded tracking page, one verification-token scheme and one production environment. No carrier/AfterShip aggregation, universal coverage, guaranteed real-time updates or recommendation engine.
- Shipment status comes only from Shopify-provided fulfillment/tracking fields. Freshness is provider-dependent and must be stated on the page.
- The client supplies Shopify app/scopes/HMAC, verification-token format/expiry, exact tracking fields/freshness wording and recommended-product configuration.
- Success means F1–F4 pass, invalid/expired tokens and sequential IDs are denied, the page matches Shopify data and the client signs off the evidence.

## 2. FRD-level behavior

### Roles and permissions

- **Merchant/operator:** connects the store, configures branding/token/recommended products, reviews sync/webhook status and retries eligible failures.
- **Customer:** uses a valid verification token to view only their own order's branded tracking page and recommended products. Cannot list orders or configuration.
- **Worker/service:** verifies Shopify HMAC, syncs approved order/fulfillment fields and updates tracking records; cannot change configuration or invent carrier status.
- **Anonymous/public:** can view only the token-gated tracking page and published branding/recommendations; no order list or admin access.

### F1 — Connect one Shopify store with minimal read scopes

- **Actor:** Merchant/operator.
- **Input:** Shopify shop domain, approved app authorization with minimal read scopes and webhook subscription.
- **Output:** active `Store` with token reference, scopes and webhook/HMAC status.
- **Validation:** shop domain and scopes match the approved list; HMAC is verified over the raw payload; unsupported scopes/stores are rejected.
- **Empty state:** no connection shows setup instructions and no tracking data.
- **Error state:** denied scope, expired token or failed webhook subscription leaves the store inactive with sanitized retry guidance.
- **Permission failure:** only operator can connect/disconnect; worker cannot change store/scopes; cross-store access is denied.

### F2 — Lookup order with verification token

- **Actor:** Customer.
- **Input:** order reference and verification token (or a signed token containing the reference).
- **Output:** the matching order's tracking page, or a denied/expired state.
- **Validation:** token is random/signed, hashed at rest, scoped to one order/store and unexpired; sequential IDs alone are never sufficient.
- **Empty state:** no token shows the approved lookup form and no order data.
- **Error state:** invalid/expired/mismatched token shows a generic denial and no order details; rate limiting applies.
- **Permission failure:** a token cannot access another order/store; anonymous listing and sequential enumeration are denied.

### F3 — Show branded shipment status from Shopify fields

- **Actor:** worker syncs; customer views.
- **Input:** Shopify order/fulfillment/tracking fields, webhook updates and the approved field mapping.
- **Output:** branded `Shipment` status, carrier/tracking reference if provided by Shopify, last-updated timestamp and source/freshness wording.
- **Validation:** only approved Shopify fields are mapped; status transitions follow the approved mapping; no carrier API is called and no universal/real-time claim is made.
- **Empty state:** no fulfillment shows “ordered/awaiting fulfillment” from Shopify data, not an invented carrier status.
- **Error state:** stale/missing Shopify data shows the last known timestamp and a truthful unavailable state; webhook failure is retryable and visible to the operator.
- **Permission failure:** customer cannot alter status; worker cannot invent status; cross-store data is denied.

### F4 — Display manually configured recommended products

- **Actor:** Merchant/operator configures; customer views.
- **Input:** ordered product handles/IDs, display text and optional link/visibility rule.
- **Output:** recommended-product block on the tracking page.
- **Validation:** products must belong to the approved store and be published/available; count/text/link limits apply; no recommendation engine or personalization is used.
- **Empty state:** no configured products hides the block and does not fabricate recommendations.
- **Error state:** invalid/unavailable product is omitted with an operator-visible configuration warning; the tracking page still renders.
- **Permission failure:** customer/worker cannot change recommendations; cross-store product IDs are denied.

### State and action rules

`ordered → fulfilled → in_transit → delivered_or_exception`

- Verified Shopify order/fulfillment sync: `ordered → fulfilled` when Shopify reports fulfillment; no fulfillment remains `ordered`.
- Shopify tracking status mapping: `fulfilled → in_transit` only when the approved Shopify field indicates it; no carrier API is called.
- Shopify delivered/exception mapping: `in_transit → delivered_or_exception`; unknown/stale data remains visible with last-updated wording and does not invent a status.
- Webhook replay uses the provider event ID and cannot duplicate or regress a shipment state.
- Token expiry/revocation denies access without changing the underlying order/shipment record.

## 3. Open decisions

| ID | Decision | Owner | Status | Build/acceptance impact |
|---|---|---|---|---|
| ST-01 | Shopify app, store, minimal read scopes, HMAC and webhook version | Client owner + provider | **Open — blocker** | Blocks F1–F4 and M1 |
| ST-02 | Verification-token format, entropy/signing, expiry, revocation and lookup reference | Client owner + Studio lead | **Open — blocker** | Blocks F2 |
| ST-03 | Exact Shopify fulfillment/tracking fields, status mapping and freshness wording | Client owner | **Open — blocker** | Blocks F3 |
| ST-04 | Branding/theme assets and page content | Client owner | **Open — blocker** | Blocks F3/F4 |
| ST-05 | Recommended-product selection, ordering and unavailable-product behavior | Client owner | **Open — blocker** | Blocks F4 |
| ST-06 | Shopify-only tracking at ₹27,500; carrier/AfterShip aggregation and universal/real-time claims are later | Studio lead + Client owner | **Resolved for this pilot** | Written in PRD/SCOPE/architecture |
| ST-07 | Named acceptance signatory and representative order/fulfillment fixtures | Client owner | **Open — blocker** | Blocks M2/M3 |
| ST-08 | Tax treatment, revisions, warranty/support and IP terms | Studio lead + Client owner | **Open — commercial gate** | Blocks quote/contract |

Unresolved Shopify, token, field/freshness, branding, recommendation and acceptance-owner items must be closed before a development prompt is treated as build-ready.
