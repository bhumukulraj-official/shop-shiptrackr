# Scope and commercial plan — ShipTrackr

**Approved scope and budget.** Price: **₹27,500**. Scope changes need a written change request.

## Included pilot
1. **F1:** Connect one Shopify store with minimal read scopes.
2. **F2:** Lookup orders with verification token.
3. **F3:** Show branded shipment status from available provider data.
4. **F4:** Display manually configured recommended products.

One business, one operator unless a requirement explicitly needs branch/staff/end-user roles; one production environment; only the connectors and limits stated above. Where SCOPE differs from the broad portfolio tagline, this bounded pilot governs the proposal.

## Explicitly excluded / later phase
Universal carrier coverage, guaranteed real-time updates, upsell recommendation engine. Also excluded: native mobile apps, enterprise multi-tenancy unless explicitly scoped, data migration, 24/7 support, custom hardware, penetration-test certification and full legal/tax compliance certification.

## Provisional development allocation
| Work package | Amount |
|---|---:|
| Brief, prototype and provider feasibility | ₹5,500 |
| Implement the approved pilot workflow | ₹15,125 |
| Acceptance tests and defect corrections | ₹4,125 |
| Deployment instructions and handover | ₹2,750 |
| **Total** | **₹27,500** |

Allocation is illustrative, not a committed invoice breakdown. Taxes, hosting, domains, AI usage, storage/video, SMS/WhatsApp, telephony, API subscriptions and payment transaction fees are **excluded provisionally and paid directly by the client**. Confirm tax-inclusive/exclusive treatment before issuing a quote. No recurring provider fee is implied to be included in this one-time budget.

## Proposed delivery gates
| Gate | Work / evidence | Client approval |
|---|---|---|
| M1 — scope feasibility | F1 inputs, sample data, access/permissions and provider sandbox success | Owner approves bounded scope and baseline fixtures |
| M2 — reviewable pilot | Demonstrate F1–F4 and failure handling on staging | Owner reviews artifacts and requests in-scope corrections |
| M3 — handover | Acceptance tests, repository/export, deployment instructions and restore evidence | Named signatory records final acceptance |

Payment proposal (negotiable): 50% ₹13,750 upon accepted quote/agreement; 50% ₹13,750 upon agreed final review gate. Payment rows are separate from technical milestones. Never mark funds received from a user screenshot alone.

## Changes, timing and dependencies
No delivery date is promised without provider approval and samples. Estimate duration after M1. New connectors, extra roles/branches, larger batch sizes or previously excluded promises require written change request with revised price/date; do not absorb them into this budget. Revision count, warranty length, maintenance pricing, cancellation/refund rules and IP transfer terms remain open commercial decisions, not assumed free services.

## Go / no-go conditions
- Never expose orders through sequential identifiers.
- Carrier freshness is provider-dependent.
- Validate Shopify webhook HMAC.

If provider access is denied, stop and obtain approval for a manual/import fallback or re-quote; do not substitute unauthorized scraping, fabricated responses, fake paid transactions or an undocumented connector.
