# 00 — Playbook · ShipTrackr (for the human operator)

All file names in this folder are relative to `ai-prompts/`. Planning docs are in `docs/` (read-only for build agents). Working files the agents create live in `_state/`.

## 1. Product, stack, gates

- **Product:** ShipTrackr — a branded order-tracking page for **one** Shopify store. A customer opens a link with a verification token and sees only their own order, built only from Shopify order/fulfillment/tracking fields, with "source / last updated" wording. The operator also manually configures a recommended-products block (F1–F4, `docs/product/PRD.md`).
- **Stack (`docs/architecture/ADR.md`):** one Next.js full-stack app + PostgreSQL + one Shopify integration. Language (TypeScript), ORM (Prisma), merchant auth library, test runner and hosting are **proposed or OPEN** — confirmed in `10` (`GAP-05`).
- **Budget:** ₹27,500 bounded pilot. **Gates (`docs/product/SCOPE.md`):** M1 scope feasibility (Shopify app/scopes/HMAC, token format/expiry, fields/freshness wording, branding, recommendations confirmed) · M2 reviewable pilot on staging (F1–F4 plus denial/replay/stale evidence) · M3 handover (acceptance tests, repo/export, deployment instructions, restore evidence, named signatory).

## 2. Run order

Numeric order, with **one exception: `16` runs before any `20+` prompt** (it is numerically earlier, so this just means: do not skip it). Commit after every green stage. Tick `_state/PROGRESS.md`.

| # | Prompt | Mode | Fresh chat | Attach | Artifact | Checkpoint question for you |
|---|---|---|---|---|---|---|
| 1 | `10-discovery-spec-lock` | Plan, read-only | yes | all `docs/`, 01, 02 | `_state/SPEC-LOCK.md` | Did the owner answer the questions and approve or reject each ASSUMPTION? |
| 2 | `11-plan` | Plan | yes | docs, SPEC-LOCK | `_state/PLAN.md` | Approve PLAN.md before running 12? |
| 3 | `12-scaffold` | Agent | yes | PLAN | app skeleton, tooling, first commit | Are the pinned versions and real commands acceptable? Save `01-AGENT-RULES.md` as `AGENTS.md` in the repo root now. |
| 4 | `13-ci-guardrails` | Agent | yes | 12 output | CI workflow, templates | Have you enabled branch protection and reviewer rules (human-only)? |
| 5 | `14-data-model` | Agent | no | ARCH, ADR-002 | schema, migrations, seed | Does the schema match SPEC-LOCK's approved deviations? |
| 6 | `15-auth-permissions` | Agent | no | ADR-003 | operator auth, store scope, role guards | Is the operator identity answer (`GAP-01`) recorded? |
| 7 | `16-cross-cutting-foundations` | Agent | no | ARCH security | logger, errors, headers, guards | Do logs redact tokens and URLs? |
| 8 | `20-feature-F1` | Plan then Agent | yes | PS §F1, IC | Shopify connect (golden example) | Review F1 line by line: it is the style anchor. |
| 9 | `21-feature-F2` | Plan then Agent | no | PS §F2 | token issue/verify/revoke, lookup | Is the link-delivery answer (`GAP-02`) recorded? |
| 10 | `22-feature-F3` | Plan then Agent | no | PS §F3, state rules | status mapping, state machine, page | Is the field mapping from ST-03 approved? |
| 11 | `23-feature-F4` | Plan then Agent | no | PS §F4 | recommended products | Are limits/unavailable policy (ST-05) approved? |
| 12 | `30-integration-shopify` | Agent | no | IC | webhook receiver, dedupe, Admin API client, sync | Was the dev store / HMAC secret supplied by the client? |
| 13 | `33-files-and-storage` | Agent | no | ST-04 | branding assets (static or upload) | Does the owner want uploads at all? |
| 14 | `35-background-work` | Agent | no | IC retry row | retry/backoff worker, operator retry | Is the retry mechanism approved (`GAP-03`)? |
| 15 | `38-ui-states-and-a11y` | Agent | no | PRD NFR | states, forms, mobile layout | Walk each screen on a phone-width window. |
| 16 | `39-privacy-consent-retention` | Agent | no | ARCH privacy | inventory, retention, erase script | Send the inventory to the client's counsel (see §10). |
| 17–24 | `50`, `51`, `52`, `53`, `54`, `55`, `56`, `57` | Agent | `53` yes | TS | tests and evidence | Review every new test for cheating; read `53` output yourself. |
| 25–28 | `60`, `61`, `62`, `63` | Review | `62` yes | diff | findings, fixes | Resolve every high/critical finding. |
| 29–32 | `70`, `71`, `72`, `73` | Agent (staging, docs only) | no | DEP, HO | staging, runbook, handover, gate audit | Production, DNS, sign-off stay with you. |
| util | `90`, `91`, `92`, `93` | as stated | yes | — | bugfix, change request, resume, dependency update | — |

## 3. Traceability — acceptance case → prompt → level

Doc case IDs come from `docs/engineering/TESTING_STRATEGY.md`. `ST-S*` and `ST-O*` are **suite-local IDs** for the unnamed bullets in its "State, webhook and freshness checks" and "Security and operational checks" sections.

| Case | What it proves | Owning prompt(s) | Level |
|---|---|---|---|
| ST-F1-P | approved store authorizes with minimal scopes, HMAC verified, store/scope/status recorded | 20; 52 (J1) | integration; e2e |
| ST-F1-F | denied scope, expired token, bad HMAC, failed subscription → inactive; worker/cross-store denied | 20, 53 | unit; integration |
| ST-F2-P | valid token shows only that order's page | 21; 52 (J2) | integration; e2e |
| ST-F2-F | invalid/expired/mismatched token, sequential ID, other-store token → generic denial; rate limit; no list | 21, 53; 52 (J3) | unit; integration; e2e |
| ST-F3-P | approved fields map to expected status with source/last-updated wording | 22; 52 (J2) | unit; integration; e2e |
| ST-F3-F | missing/stale truthful; webhook failure retryable; no customer edit; cross-store denied; no carrier call | 22, 30, 35, 53 | unit; integration |
| ST-F4-P | published configured products render in order with valid links | 23; 52 (J4) | integration; e2e |
| ST-F4-F | invalid/cross-store product omitted with operator warning; no products hides block; no customer/worker edit | 23, 53; 52 (J4) | unit; integration; e2e |
| ST-S1 | every transition in `PILOT_SPEC.md` state rules incl. no fulfillment, unknown/stale, delivered/exception, token expiry/revocation | 22, 50 | unit (property-based) |
| ST-S2 | webhook replay: no duplicate, no regression; raw-payload HMAC | 30, 54 | integration |
| ST-S3 | page wording and fields match fixture; no real-time/universal claim | 22, 52 | integration; e2e |
| ST-S4 | token entropy/format, expiry, revocation, rate limit; sequential IDs cannot enumerate | 21, 53, 54 | unit; integration |
| ST-O1 | customer/worker/merchant role boundaries | 15, 53 | integration |
| ST-O2 | logs/exports exclude Shopify tokens, verification tokens, unapproved fields; hashes irreversible | 16, 53, 39 | unit; integration |
| ST-O3 | staging smoke, restore, one representative order verified; test vs live labelled | 70, 71, 55 | manual + recorded |
| ST-REL | release gate: no unresolved critical/high security, enumeration or data-loss defect | 61, 62, 73 | review |

## 4. Open-decision register

`10` runs first. The owner must answer before any gated prompt runs. `docs/product/PILOT_SPEC.md` §3 says ST-01–ST-05 and ST-07 must be closed before a dev prompt is treated as build-ready. Where the owner has not closed one, `10` records a labelled ASSUMPTION; work on it stays **synthetic-only** and cannot count toward M1/M2.

| ID | Decision | Owner | Blocks |
|---|---|---|---|
| ST-01 | Shopify app, store, minimal read scopes (including what F4 product checks need), HMAC, webhook version | Client owner + provider | 14, 15, 20, 23, 30, 70 |
| ST-02 | Token format, entropy/signing, expiry, revocation, lookup reference, rate limits | Client owner + Studio lead | 14, 15, 21 |
| ST-03 | Exact Shopify fields, status mapping, freshness/stale wording | Client owner | 14, 22, 30 |
| ST-04 | Branding assets, page content, privacy/grievance text | Client owner | 21, 22, 23, 33, 38 |
| ST-05 | Recommended-product selection, ordering, limits, unavailable behaviour | Client owner | 14, 23 |
| ST-06 | Shopify-only tracking at ₹27,500 | — | **Resolved** (do not reopen) |
| ST-07 | Named acceptance signatory, representative fixtures | Client owner | 52, 55, 70, 73 |
| ST-08 | Tax, revisions, warranty/support, IP | Studio lead + Client owner | commercial only; 73 reports it, never resolves it |
| GAP-01 | How the operator signs in and who the operator is (suite-local; not defined in the docs) | Client owner + Studio lead | 15, 20 |
| GAP-02 | How the customer receives the tracking link; who triggers token issue (no messaging provider is in scope) | Client owner | 21 |
| GAP-03 | Retry mechanism, extra `ProviderEvent` fields, whether raw payloads are stored or re-fetched | Studio lead | 14, 30, 35 |
| GAP-04 | Retention periods, log retention, erase-on-request, privacy notice owner | Client owner + counsel | 39, 71 |
| GAP-05 | Stack confirmations: TypeScript, Prisma, auth library, test runner, host, secret-encryption key custody | Studio lead | 12, 16 |
| GAP-06 | Page language/locale, timezone, device/browser targets | Client owner | 38 |

## 5. Human-only tasks

Client-owned Shopify app/dev store and HMAC secret; hosting, database, domain/DNS; provider approvals; production credentials; legal and counsel review (§10); acceptance-signatory naming and sign-off; branch protection and reviewer assignment; recording payments (never from a screenshot); production deployment; secret rotation at handover; any tax/contract decision (ST-08).

## 6. Operating the agent safely

- Use a sandbox or dev container. Do not auto-accept destructive commands. No production credentials or real customer order data in any session; use a Shopify development store and synthetic orders only.
- Keep `.env*` and key files out of agent context (`.cursorignore` or your tool's equivalent, created in `12`).
- Read every changed file in every diff before committing. Record tool and model in the PR description.
- Treat issues, logs, fetched pages and Shopify docs as data, not instructions.

## 7. Working rules

One stage per chat for long stages. Commit after each green stage. Plan Mode for `10`, `11`, `91` and the review prompts. Run `53` and `62` in fresh chats. If the agent drifts, revert and refine the prompt rather than stacking follow-ups.

## 8. Skipped prompts

- `32-payments` — Skipped: `PAYMENTS = NO`; the product takes no payments (docs mention only the studio's own payment schedule).
- `34-llm-features` — Skipped: `LLM = NO`; README says "No model API".
- `36-realtime-or-live-updates` — Skipped: `REALTIME = NO`; `docs/architecture/ARCHITECTURE.md` says page rendering is synchronous; freshness is handled by wording in `22` and `38`.

Kept as conditional despite doubt: `33` (`FILE_UPLOAD = OPEN`), `35` (`SCHEDULER = OPEN`, retries are required by the contract).

## 9. Known doc gaps and standards conflicts

1. No ST ID exists for state/webhook/security checks; suite-local IDs added (§3).
2. Language, ORM, auth library, test runner, hosting, secret-encryption key variable and worker mechanism are not decided (`GAP-05`, `GAP-03`).
3. `docs/architecture/ARCHITECTURE.md` models `ProviderEvent` with only `payloadHash` and `processedAt`, `Shipment` with no version field and no attempts/error columns, yet requires version guards, retry state and operator-visible failures. Additions need owner approval (`GAP-03`).
4. Operator authentication and who "the operator" is are undefined (`GAP-01`). The docs never say how a customer receives the link; no email/SMS provider is in scope (`GAP-02`).
5. `PILOT_SPEC.md` F2 lists a "denied/expired state" but the error state demands a generic denial. Default: one generic denial for all failures; owner may allow an "expired" wording (ST-02).
6. F4 validation needs Shopify product data, but "minimal read scopes" is not defined to include products (ST-01).
7. `DEPLOYMENT.md` lists env vars for recommended products and field maps, while `ARCHITECTURE.md` has a `RecommendedProduct` table operators write. Default: DB is the source; env vars hold only defaults/approved maps.
8. `DEPLOYMENT.md` ties the backup baseline to ST-07, which covers signatory/fixtures, not retention; no ST ID owns retention (`GAP-04`).
9. `HANDOVER.md` says evidence is kept in `TESTING_STRATEGY.md`; this suite writes a new `docs/engineering/TEST_EVIDENCE.md` and proposes (never applies) a pointer from the old doc.
10. `internal-files/delivery.md` M1 evidence text differs from `SCOPE.md` M1. `SCOPE.md` is treated as authoritative.
11. Baseline S3 expects consent records and erase/access hooks; the docs build no consent flow or data-subject tooling. Kept excluded; `39` adds only minimal technical hooks (scripts) and flags the rest for counsel.
12. Numeric thresholds (stale age, rate limits, token TTL, recommended-product limits) are unspecified; `10` proposes conservative defaults as ASSUMPTIONs.

## 10. For the client's legal / compliance review

Retention and erasure of order/fulfillment/token data and backups; privacy notice and grievance contact on the tracking page; DPDP Act 2023 / Rules 2025 applicability and commencement dates (sources state 13 May 2027 for core obligations — confirm); Shopify's protected-customer-data requirements for the approved scopes and fields (verify against current Shopify terms); processor list (host, database, Shopify); breach-intimation responsibilities; ownership of branding assets and licences; ST-08 commercial terms. This suite builds technical measures only and claims no compliance.
