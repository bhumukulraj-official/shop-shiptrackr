# PROGRESS — ShipTrackr

Build agents update this file at the end of every stage. Statuses: `NOT STARTED`, `IN PROGRESS`, `DONE`, `BLOCKED`. Case statuses: `NOT RUN`, `PASS`, `FAIL` (with a pointer to the evidence row in `docs/engineering/TEST_EVIDENCE.md`). Never write `PASS` without a recorded run.

## Prompts

| Prompt | Status | Commit / PR | Notes |
|---|---|---|---|
| 10-discovery-spec-lock | NOT STARTED | | |
| 11-plan | NOT STARTED | | |
| 12-scaffold | NOT STARTED | | |
| 13-ci-guardrails | NOT STARTED | | |
| 14-data-model | NOT STARTED | | |
| 15-auth-permissions | NOT STARTED | | |
| 16-cross-cutting-foundations | NOT STARTED | | |
| 20-feature-F1 | NOT STARTED | | |
| 21-feature-F2 | NOT STARTED | | |
| 22-feature-F3 | NOT STARTED | | |
| 23-feature-F4 | NOT STARTED | | |
| 30-integration-shopify | NOT STARTED | | |
| 33-files-and-storage | NOT STARTED | | |
| 35-background-work | NOT STARTED | | |
| 38-ui-states-and-a11y | NOT STARTED | | |
| 39-privacy-consent-retention | NOT STARTED | | |
| 50-unit-test-gap-pass | NOT STARTED | | |
| 51-integration-tests | NOT STARTED | | |
| 52-e2e-acceptance | NOT STARTED | | |
| 53-negative-security-privacy-tests | NOT STARTED | | |
| 54-concurrency-idempotency-resilience | NOT STARTED | | |
| 55-test-evidence-register | NOT STARTED | | |
| 56-accessibility-and-responsive-checks | NOT STARTED | | |
| 57-performance-smoke | NOT STARTED | | |
| 60-self-review-and-human-pass | NOT STARTED | | |
| 61-security-review | NOT STARTED | | |
| 62-independent-review | NOT STARTED | | |
| 63-supply-chain-and-license-audit | NOT STARTED | | |
| 70-deployment-staging | NOT STARTED | | |
| 71-backup-restore-runbook | NOT STARTED | | |
| 72-handover-docs | NOT STARTED | | |
| 73-release-gate-audit | NOT STARTED | | |

Utilities `90`–`93` are run on demand and not tracked here.

## Acceptance cases

Doc IDs are from `docs/engineering/TESTING_STRATEGY.md`. `ST-S*`, `ST-O*` and `ST-REL` are suite-local IDs for its unnamed bullets and its release gate.

| Case | Owning prompt(s) | Level | Status |
|---|---|---|---|
| ST-F1-P | 20; 52 (J1) | integration; e2e | NOT RUN |
| ST-F1-F | 20, 53 | unit; integration | NOT RUN |
| ST-F2-P | 21; 52 (J2) | integration; e2e | NOT RUN |
| ST-F2-F | 21, 53; 52 (J3) | unit; integration; e2e | NOT RUN |
| ST-F3-P | 22; 52 (J2) | unit; integration; e2e | NOT RUN |
| ST-F3-F | 22, 30, 35, 53 | unit; integration | NOT RUN |
| ST-F4-P | 23; 52 (J4) | integration; e2e | NOT RUN |
| ST-F4-F | 23, 53; 52 (J4) | unit; integration; e2e | NOT RUN |
| ST-S1 | 22, 50 | unit (property-based) | NOT RUN |
| ST-S2 | 30, 54 | integration | NOT RUN |
| ST-S3 | 22, 52 | integration; e2e | NOT RUN |
| ST-S4 | 21, 53, 54 | unit; integration | NOT RUN |
| ST-O1 | 15, 53 | integration | NOT RUN |
| ST-O2 | 16, 53, 39 | unit; integration | NOT RUN |
| ST-O3 | 70, 71, 55 | manual, recorded | NOT RUN |
| ST-REL | 61, 62, 73 | review | NOT RUN |

## Decisions and deviations

(empty — append `date · ID · decision/deviation · approver · ADR link if any`)
