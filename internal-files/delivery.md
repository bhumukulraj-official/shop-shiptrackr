# Delivery — ShipTrackr

Nothing has been built, deployed, paid or accepted. Update this file when the work actually finishes, then mirror it into the studio seed.

Current description: proposed ShipTrackr pilot for Shopify D2C Brand

## Delivery gates
| Gate | Evidence | Client approval | Status |
|---|---|---|---|
| M1 — scope feasibility | F1 inputs, sample data, access/permissions and provider sandbox success | Owner approves bounded scope and baseline fixtures | pending |
| M2 — reviewable pilot | Demonstrate F1–F4 and failure handling on staging | Owner reviews artifacts and requests in-scope corrections | pending |
| M3 — handover | Acceptance tests, repository/export, deployment instructions, order/tracking and restore evidence | Named signatory records final acceptance | pending |

## Go / no-go
- Never expose orders through sequential identifiers. Verification tokens are non-sequential, scoped and expiring.
- Shipment status uses only Shopify-provided fields. Carrier freshness is provider-dependent and stated on the page.
- Validate Shopify webhook HMAC. No carrier API is called and no universal/real-time claim is made.
- Carrier/AfterShip aggregation requires a later written change request.

## Fill in after completion
- Repository URL:
- Deployment URL:
- Acceptance signatory:
- Acceptance date:
- Payments received (amount, date, reference):
- Final delivery file or link:

## Seed files to add when this job is real
- `requests/shop-shiptrackr-req.json` — create, attach the brief, submit
- `quotes/shop-shiptrackr-quote.json` — create and send the quote from the line items above
- `projects/shop-shiptrackr-project.json` — only after the client accepts; the project is created by the quote-accepted event
- Record each installment when money is actually received. Leave milestones pending until that gate is approved.
