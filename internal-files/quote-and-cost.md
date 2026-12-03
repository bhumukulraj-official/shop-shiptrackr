# Cost — ShipTrackr

Provisional budget for build. No quote has been issued to a client, and no payment has been recorded.

- Pilot label: bounded pilot MVP
- Total: ₹27,500
- Total in paise for payment APIs: 2750000
- Tax: unconfirmed. Treat the figure as the development amount only.
- Client pays hosting, domains, AI usage, storage, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees directly.

## Line items
Quote line items on the studio API use rupees.

| Work package | Rupees | Paise |
|---|---:|---:|
| Brief, prototype and provider feasibility | ₹5,500 | 550000 |
| Implement the approved pilot workflow | ₹15,125 | 1512500 |
| Acceptance tests and defect corrections | ₹4,125 | 412500 |
| Deployment instructions and handover | ₹2,750 | 275000 |
| **Total** | **₹27,500** | **2750000** |

## Payment schedule
- Advance, on accepted quote: ₹13,750 (1375000 paise)
- Final, on the agreed review gate: ₹13,750 (1375000 paise)
- Payments are separate from the M1–M3 delivery gates.

## Left out of this price
Carrier/AfterShip-style aggregation, universal carrier coverage, guaranteed real-time updates and an upsell recommendation engine. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Still open before a quote is sent

| Item | Owner | Status | Due gate / build impact |
|---|---|---|---|
| ST-01 Shopify app/store/minimal scopes/HMAC/webhook version | Client owner + provider | Open — blocker | M1; blocks connection/tracking |
| ST-02 verification-token format/entropy/signing/expiry/revocation | Client owner + Studio lead | Open — blocker | M1; blocks lookup |
| ST-03 Shopify fulfillment/tracking fields/status mapping/freshness | Client owner | Open — blocker | M1; blocks tracking |
| ST-04 branding/theme assets and page content | Client owner | Open — blocker | M1/M2; blocks page |
| ST-05 recommended-product selection/ordering/unavailable behavior | Client owner | Open — blocker | M2; blocks recommendations |
| ST-07 acceptance signatory and order/fulfillment fixtures | Client owner | Open — blocker | M2/M3; blocks acceptance |
| ST-06 Shopify-only tracking at ₹27,500; carrier/AfterShip aggregation and universal/real-time claims are later | Studio lead + Client owner | Resolved for this pilot | Written in PRD/SCOPE/architecture |
| ST-08 tax inclusive/exclusive, revisions, contract signature, quote validity, warranty, support, cancellation and IP | Studio lead + Client owner | Open — commercial gate | Blocks quote/contract |
