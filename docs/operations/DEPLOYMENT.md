# Deployment, integrations and operations — ShipTrackr

Status: **proposed runbook, not a record of an existing deployment**. No source repository, host, Shopify app, database or production URL exists yet. Runtime: one Next.js full-stack application with one Shopify integration and PostgreSQL. Exact commands and variable names below are proposed and must be pinned to the implementation at M1.

## Client-owned prerequisites

- One Node.js-supported host/managed Next.js environment with HTTPS and raw-body webhook support, one PostgreSQL database and private branding/export storage if used.
- One client-owned Shopify app/store with minimal read scopes, HMAC secret and webhook version (ST-01). Client owner supplies verification-token format/entropy/signing/expiry/revocation/lookup reference (ST-02), exact fulfillment/tracking fields/status mapping/freshness wording (ST-03), branding/theme assets/page content (ST-04), recommended-product selection/ordering/unavailable behavior (ST-05), representative order/fulfillment fixtures and acceptance signatory.
- The client pays Shopify, hosting and related fees directly. No carrier/AfterShip account or universal/real-time tracking service is required.

## Provider-specific readiness

Close ST-01 to ST-05 before activation. Verify `../architecture/INTEGRATION_CONTRACT_SHOPIFY.md` in a development store: minimal scopes, HMAC/raw payload, order/fulfillment fields, duplicate event and status mapping. Test token-gated lookup and sequential-ID denial. A Shopify outage/stale data must show last-known/unavailable honestly; no carrier status may be invented.

## Environment separation

Use separate synthetic development, staging and production stores, databases, tokens and branding prefixes. Proposed configuration names (final names are implementation-defined and must appear in a redacted `.env.example`):

- `APP_ORIGIN`, `DATABASE_URL`, `SESSION_SECRET`, `TRACKING_TOKEN_SECRET` — application origin, PostgreSQL, merchant session and signed verification tokens.
- `SHOPIFY_SHOP_DOMAIN`, `SHOPIFY_API_KEY`, `SHOPIFY_API_SECRET`, `SHOPIFY_SCOPES`, `SHOPIFY_WEBHOOK_SECRET`, `SHOPIFY_WEBHOOK_VERSION` — approved store/webhook.
- `TRACKING_TOKEN_TTL_SECONDS`, `TRACKING_TOKEN_REVOCATION_RULE`, `TRACKING_LOOKUP_REFERENCE` — token-gated access.
- `SHOPIFY_TRACKING_FIELD_MAP`, `SHIPMENT_STATUS_MAP`, `TRACKING_FRESHNESS_WORDING` — approved status/freshness behavior.
- `BRANDING_ASSET_PATH`, `RECOMMENDED_PRODUCT_IDS`, `RECOMMENDED_PRODUCT_ORDER`, `UNAVAILABLE_PRODUCT_POLICY` — page configuration.
- `BACKUP_RETENTION_DAYS`, `LOG_LEVEL` — recovery baseline and sanitized logging.

Never commit Shopify tokens, customer order data, verification tokens, branding without rights or session secrets. Use synthetic orders until production retention/access is approved.

## Proposed commands and deployment sequence

1. Pin Node.js and dependencies in the lockfile. Install with `npm ci`, run checks with `npm test` and build with `npm run build`.
2. Provision PostgreSQL and private branding/export storage if used. Back up before migration, then apply the controlled migration (proposed `npx prisma migrate deploy`). Restrict network, database and storage access.
3. Deploy staging with `npm run start` behind HTTPS. Configure the Shopify development-store webhook with raw-body HMAC verification. Run F1–F4 smoke and failure cases: denied scope, invalid/expired token, sequential ID enumeration, stale/missing Shopify data and unavailable recommended product.
4. Verify one synthetic order/fulfillment, token-gated branded tracking, approved Shopify-only status mapping/last-updated wording and manual recommendations. Replay webhooks and confirm no duplicate/regressed shipment; confirm no carrier/AfterShip call or real-time claim.
5. Deploy production only after client approval. Record version, migration, Shopify/token/branding versions and smoke result. Keep the previous release for rollback; schema rollback may require a forward fix or restore.

## Backups, retention and recovery ownership

The client owner/technical contact owns database backups, Shopify app recovery and order/token/branding retention. Proposed baseline until ST-07 closes: daily encrypted PostgreSQL and private-branding backups with seven daily copies, stored separately from production credentials. Restore at least one isolated sample before M3 and after material schema changes. Order/fulfillment/token/recommendation/branding retention and deletion require written agreement. Recovery point/time and acceptable data loss are not sold as an SLA.

## Monitoring and cost control

Observe Shopify auth/webhook failures, stale/missing tracking data, token denial/enumeration, page/recommendation errors, database health and backup age. Alert through one client-approved channel without order/customer payloads or secrets. No carrier API cost exists; Shopify/hosting spend remains under the client-approved cap.

## Minimal incident runbook

- **Shopify outage/expired token:** pause sync/webhooks, preserve last-known state with honest freshness, re-authorize and replay idempotently; verify no duplicate/regressed shipment.
- **Token/order exposure:** revoke affected tokens/sessions/Shopify credentials, stop public lookup, preserve sanitized evidence and notify the owner under the approved response process.
- **Incorrect status mapping/branding:** unpublish the affected page/version, preserve mapping/branding evidence, obtain owner correction and identify affected orders.
- **Bad deploy/migration:** stop writes, compare version/migration, roll back only if schema-compatible; otherwise forward-fix or restore with approval.

Support contact, production URL, actual commands, health path, observability destination and recovery test results are required at handover and currently **not supplied**.
