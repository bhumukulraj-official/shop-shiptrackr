# Request — ShipTrackr

Planning record for the studio seed. This is the job a client would submit. No Nestlancer client account is attached yet.

- Repo name: `shop-shiptrackr`
- Source pack: `nestlancer-documentation/projects/17-shiptrackr`
- Request category: `ecommerce`
- Intended buyer: Shopify D2C Brand

## Title
ShipTrackr - Branded Order Tracking Page

## What was asked
Shopify default tracking looks cheap, no brand. The original business claims are supplied assumptions, not independently validated market statistics.

## Build concept
Shopify order tracking with upsells (like AfterShip).

**Delivery review (proposed, not client-approved):** the ₹27,500 pilot uses only Shopify-provided fulfillment/tracking fields, verified order lookup and manually configured recommended products. Carrier/AfterShip-style aggregation and universal or guaranteed real-time coverage are a later priced phase requiring written client re-scope.

## Requirements
- **F1:** Connect one Shopify store with minimal read scopes and verified webhooks/HMAC.
- **F2:** Look up orders with a non-sequential, expiring verification token scoped to one order/store.
- **F3:** Show branded shipment status from approved Shopify fields with source and last-updated/freshness wording.
- **F4:** Display manually configured, published recommended products from the same store.

## Budget the request would carry
- Proposed: ₹27,500
- Same amount in paise for `POST /requests`: 2750000
- Currency: INR
- Flexible: no, until a client negotiates
- Deadline: not set

## Still open before seed
- Nestlancer client account (name, email, company)
- Preferred start date and deadline
- Whether budget min/max should differ from the proposed total
