# Handover — ShipTrackr

**Handover checklist. No delivery, payment, source transfer or client acceptance has occurred.** Budget: ₹27,500 provisional, not proof of paid work.

## Deliverable register

| Item | Current status | Evidence required |
|---|---|---|
| Approved request/quote/agreement | Not supplied | Signed scope, price/tax, revisions, support and schedule |
| Source repository and license/IP terms | Not built / not agreed | Real repository/archive, version/commit, dependency notices |
| F1–F4 workflow | Not implemented | Sanitized demonstration and pass/fail evidence for Shopify connection, token lookup, branded tracking and recommendations |
| Live/staging application | Not deployed | HTTPS URL, merchant/customer access and smoke result |
| Database/schema and migrations | Proposed only | Migration files, export and tested isolated restore |
| Shopify app and credentials | Not configured | Client-owned store/app, minimal scopes/webhooks and rotated secrets |
| Branding/token configuration | Not configured | Licensed assets, token custody/expiry/revocation and page evidence |
| Operational transfer | Not performed | Commands, backup owner, monitoring and incident runbook |
| Final client acceptance | Not recorded | Named merchant/owner signatory and approval date |

## Product-specific artifacts to verify

- One Shopify store connection with minimal read scopes and verified HMAC/webhooks.
- Non-sequential verification-token lookup with entropy/signing/expiry/revocation; invalid/expired tokens and sequential IDs are denied.
- Branded tracking page using only approved Shopify fulfillment/tracking fields, status mapping and last-updated/source/freshness wording.
- Webhook replay evidence: no duplicate or regressed shipment; no carrier/AfterShip call or universal/real-time claim.
- Manually configured recommended products with ordering/unavailable behavior; customer/worker cannot alter configuration or access other orders.

## Open integration/compliance gates

- ST-01: Shopify app, store, minimal read scopes, HMAC and webhook version — Client owner + provider — **Open — blocker**.
- ST-02: verification-token format, entropy/signing, expiry, revocation and lookup reference — Client owner + Studio lead — **Open — blocker**.
- ST-03: exact Shopify fulfillment/tracking fields, status mapping and freshness wording — Client owner — **Open — blocker**.
- ST-04: branding/theme assets and page content — Client owner — **Open — blocker**.
- ST-05: recommended-product selection, ordering and unavailable-product behavior — Client owner — **Open — blocker**.
- ST-06: Shopify-only tracking; carrier/AfterShip aggregation later — Studio lead + Client owner — **Resolved for this pilot**.
- ST-07: named acceptance signatory and representative order/fulfillment fixtures — Client owner — **Open — blocker**.
- ST-08: tax, revisions, warranty/support and IP terms — Studio lead + Client owner — **Open — commercial gate**.

## Source and access transfer procedure

Transfer the actual source, lockfile, proposed commands, redacted `.env.example`, migrations, Shopify/token/status/branding/recommendation versions, licensed assets, synthetic fixtures, tracking-page samples and known limitations. Invite the client to its own hosting and Shopify store rather than emailing passwords. Rotate temporary Shopify/token/session secrets and remove developer access only after the client verifies connection, lookup, tracking, recommendations and restore. Confirm order/fulfillment/token/recommendation/branding export, retention and deletion obligations.

## Acceptance evidence and publication

Retain sanitized F1–F4 pass/fail records, Shopify test/live mode, order/fulfillment/token IDs, page evidence, environment and reviewer/timestamp in `../engineering/TESTING_STRATEGY.md`. Current truthful description: **proposed ShipTrackr Shopify-only branded tracking pilot for one store**. Do not call it built, carrier-aggregated, real-time or delivered until real evidence and client acceptance exist. A public case study needs explicit consent, scrubbed order/customer data, licensed assets and real links; publish a curated draft, not this private handover bundle.

## Required decisions before contract

Name the acceptance owner; confirm Shopify/token/status/freshness/branding/recommendation rules, retention, supported environment, exclusions and tax; agree warranty/support/revision count, final IP/license terms and payment release criteria. Document unresolved limitations before acceptance instead of treating unchecked tasks as delivered.
