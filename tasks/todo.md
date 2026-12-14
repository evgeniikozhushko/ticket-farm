# Ticket cancellation

## Plan

- [x] Verify `feat/dashboard-ui` has no pending changes or unpushed commits and inspect ticket pickup, participant summaries, and the roadmap.
- [x] Add an organization-admin cancellation action using the same conditional ticket write as redemption. In one MongoDB transaction, cancel the active ticket, decrement the participant's active-ticket count, and record the actor, timestamp, and state transition on the ticket alongside its organization and Reference.
- [x] Add a confirmed Cancel ticket action to the Ticket pickup panel for admins. Display ticket status in pickup, both winners layouts, and participant history. Refresh the affected data after cancellation.
- [x] Verify that members and other organizations cannot cancel, checked-in and canceled tickets reject repeat changes, and concurrent cancellation and redemption produce one valid outcome with correct counts and audit data.
- [x] Run targeted tests with the disposable MongoDB replica set, lint, and type checking. Review the diff and record results.

## Summary mismatch follow-up

- [x] Explain rollback on summary mismatch, fix the mobile label, and document the repair procedure.
- [x] Cover missing and zero-count summaries and unexpected errors. Run targeted and replica-set tests, lint, and TypeScript, then review the diff.

The follow-up now tells admins to contact support when a summary mismatch rolls
back cancellation. Both rollback cases preserved the original ticket and
summary state. The mobile label matches the other ticket labels.

Verification passed for the 26 targeted tests and all 289 tests across 36 files
on the disposable MongoDB replica set, as well as lint, TypeScript, and
`git diff --check`. The [production backfill evidence](../BETA_OPERATIONS.md#participant-summary-repair)
still needs operator verification before rollout.

## Review

- Ticket pickup now offers a confirmation step for admins. Cancellation records the actor and timestamp and decrements the participant's active-ticket count in one transaction. A missing or inconsistent active count rolls back the cancellation.
- Pickup, both winners layouts, and participant history display ticket status. The confirmation explains that queued winner emails may still be sent. The snapshot-based worker and retry path can still send those emails, and the canceled Reference cannot be checked in.
- Before the summary mismatch follow-up, 24 targeted unit and dashboard tests, 7 focused MongoDB tests, and all 286 tests across 36 files passed on the disposable replica set. Lint, TypeScript, and `git diff --check` passed.
- A headless Chrome fixture with mocked server actions verified member controls, confirmation and dismissal, and status refresh in pickup and both winners layouts. Signed-in validation against a deployed app remains unverified.

# Dashboard UI — sidebar cleanup (branch feat/dashboard-ui) — November 25, 2026

- [x] Removed template "Quick Create" button and dead Inbox icon (no handlers) from `components/nav-main.tsx`.
- [x] Main nav items (Lottery, Participants, Analytics) now render as `next/link` links; previously they were plain buttons and did nothing. Analytics remains a `#` placeholder.
- [x] "Ticket Farm" sidebar header links to `/dashboard` (redirects to `/dashboard/lottery`).
- Verification: `tsc --noEmit` and eslint on changed files clean. Not yet clicked through in a signed-in browser session.

# Dashboard UI — sidebar round 2 (branch feat/dashboard-ui)

- [x] Review sidebar navigation, organization lookup, settings save, and public route matching.
- [x] Highlight internal navigation, set `aria-current` on exact matches, use `Link` for Settings and Billing, and close the mobile sheet from sidebar links and the header.
- [x] Show the enabled public page for members and admins, preserve admin navigation, and refresh the link after Settings saves.
- [x] Match protected route segments so prefixed organization slugs can load their public pages.
- [x] Update sidebar, settings action, and middleware regression tests.
- [x] Run TypeScript, targeted lint and tests, and the full suite.
- [x] Verify signed-out public routes in the dev server.
- [ ] Verify signed-in desktop and mobile flows in the dev server. Computer Use permissions blocked the browser check.
- [x] Review the implementation and test diff.

## Review

- Navigation marks the current page, closes the mobile sheet on link clicks, and uses client-side links for Settings and Billing.
- Members and admins get a new-tab registration link when the public page is enabled. Settings saves revalidate the sidebar, and Clerk route matching uses complete path segments.
- `npx tsc --noEmit`, ESLint on all nine changed TypeScript files, and the three targeted test files passed. The full suite passed all 277 tests across 36 files against a disposable local MongoDB replica set.
- The isolated dev server rendered the registration form with HTTP 200 for signed-out requests to `/example-club`, `/org-demo`, and `/dashboard-tickets`. `/org/settings` and `/dashboard/lottery` returned HTTP 307 redirects to sign-in.

# Dependency patch before beta — November 25, 2026

- [x] Update next/eslint-config-next 16.3.8 → 16.4.6 (clears critical/high and moderate Next advisories) and zod → ^4.6.7.
- [x] Refresh the systeminformation resolution under inngest (range ^5.31.6 already allows ≥5.33.16); lockfile now resolves 5.33.26.
- [x] Re-run `pnpm audit:production`, then `pnpm check:release` against a disposable MongoDB replica set with the default (Turbopack) build.
- [x] Commit and push the candidate: `3be0fe44cb52691cdb9e5b7e2dbe2722990c7d2b` on `chore/beta-launch-readiness`; PR #13 opened against `main`.
- [x] CI `Release checks` run 45736386778 on `3be0fe4`: success — 36 files / 260 tests, audit 0 high/critical, Next.js 16.4.6 Turbopack build.
- [x] Branch protection: active ruleset 28125947 "main: require PR and release check" (pull request + `release` from GitHub Actions, no bypass actors). PR #13 lists `release` as required and passing; PR remains open. Pre-existing disabled ruleset `protect-branch` left unchanged.
- [x] Preview automation bypass: the existing "Ticket Farm Preview Providers" bypass is used (secret not recorded). A duplicate bypass created by mistake during setup was revoked.
- [x] Unsigned POST through the bypass to `/api/webhooks/resend` on `dpl_67T5dJTVvRUCt5r3rZM68KZBzBwa` returned the app's `400 {"error":"Invalid signature"}`.
- [x] Inngest showed the branch app synced to deployment `dpl_67T5dJTVvRUCt5r3rZM68KZBzBwa` on commit `3be0fe4`.
- [x] The owner confirmed rotation of the "Ticket Farm Preview Providers" automation bypass.
- [x] The Inngest branch app re-sync succeeded after applying the rotated bypass.
- [x] Resend confirmed the existing Preview webhook endpoint was updated to the immutable deployment with the rotated bypass.
- [ ] 12-recipient draw (11 `delivered+…`, 1 `bounced+…`, all winners): 3 batch steps, `sent: 12`, one message ID per address, delivered/bounced webhooks 200, bounced recipient shown in the refreshed winner panel. Record Inngest run ID.
- [ ] Replay: fresh run on the same dispatch ID returns `sent: 0, skipped: 12`, no new provider messages. Record run ID.
- [ ] Live lease recovery: record as unexercised unless a recipient is observed `sending` with an active claim; crash recovery covered by the MongoDB integration test.

### Preview access verification

- [x] GitHub Preview deployment `8074025332` for `3be0fe44cb52691cdb9e5b7e2dbe2722990c7d2b` reports success at `ticket-farm-a0slfc3s9-evgeniis-projects-797be76f.vercel.app`.
- Owner-reported live draw run `01M8AW25EPMHS354VJD16M3E5H`, dispatch `6b079df82a0b97504d57f045`: sent 2, skipped 0, failed 0, uncertain 0. Batch step count remains unverified.
- The owner confirmed that rerun `01M8AWQYFMD1RKZT1GCX5FGM56` used the same dispatch ID and returned 0 sent, 2 skipped, 0 failed and 0 uncertain. Resend still showed only the two original messages after the rerun. The two-recipient duplicate-send check passed.
- Owner-reported Resend delivery event `msg_3Mcshg0m8zq1Bmk0b8LJngOq8tj` for email ID `01a215c1-240c-7e84-9539-3de2cb1c05f2`: HTTP 200 on attempt 1 at `2026-11-26T02:48:30.608Z`, response `{"received":true}`.

### Verification — uncommitted candidate (seven review fixes + dependency patch)

- `pnpm check:release` exited 0 with `TICKET_FARM_TEST_MONGODB_URI` on a disposable localhost MongoDB 8.0.14 replica set: lint, `tsc`, 36 files / 260 tests (no skips), audit and the default Next.js 16.4.6 Turbopack build all passed.
- Production audit: 0 critical, 0 high; 2 moderate remain (glob, minimatch via inngest → @opentelemetry/auto-instrumentations-node → gcp-metadata → rimraf). Below the gate's `high` threshold; not addressed.
- `next@16.0.1` remains in the lockfile only through the dev dependency `@react-email/preview-server`; it is not in the production audit scope.
- Not yet verified: remote CI on the committed revision, and Preview email recovery/webhooks against real Inngest and Resend.

# Latest Preview validation — October 3, 2026

## Execution plan — October 11, 2026

- [ ] Re-verify the committed candidate's automated release gate with a disposable MongoDB replica set and record exact evidence.
- [x] Run the full database suite on committed candidate `e1c6be2`: 36 files / 255 tests / no skips; lint, types and production audit passed. Standard build remains blocked by local Turbopack worker-port permissions.
- [x] Remediate the newly discovered production-audit dependency advisories, then repeat the audit and static/build verification.
- [x] Add the local CI workflow for the release gate.
- [ ] Verify its first remote run and required branch protection after commit/push.
- [ ] Inspect available Vercel/Preview access and complete only safe, non-destructive live validation; record concrete access blockers if any remain.
- [ ] Execute or document the remaining Preview R5 scenarios: tenant isolation, roles, pagination, multi-batch delivery/recovery, and signed provider webhooks.
- [ ] Verify Production configuration and remote release protection without changing settings; keep paid price IDs unset.
- [ ] Complete and document operating evidence: assigned coverage, backup/restore, capacity, rollback target, and synthetic shutdown/deletion drill.
- [ ] Review the final evidence, update the readiness checklist, and identify any remaining authorization-dependent release steps.

User authorized implementation of the approved free-beta readiness plan on October 11, 2026. Production promotion, external configuration changes, sends, and destructive data operations remain subject to their individual authorization and safety constraints.

## Review — October 11 execution

### Changes

- Updated the affected Next.js dependency chain, corrected the resulting lint failures, and added a MongoDB replica-set GitHub Actions release workflow.
- Recorded exact local verification and concrete external-access blockers in [the October 11 execution report](../reports/production-readiness-2026-10-11.md).

### Verification

- `pnpm audit:production`, lint, type checking, ordinary tests, frozen-lockfile install, workflow YAML parsing, and `git diff --check` passed. The initial build passed; the final Turbopack rerun encountered worker-port permission restrictions. See the execution report for alternate-build results.
- `pnpm test:release` correctly refused to run without a disposable replica set; its integration suites are not yet re-verified for this uncommitted candidate.

### Remaining blockers

- Candidate changes are committed as `e1c6be2`. Validate its first remote CI run/branch protection, the remaining Preview R5 gates, Production configuration, and R6/R7 operating drills. The database integration suite is now verified; standard build still requires remote confirmation.

### Follow-up verification — committed candidate

- Disposable localhost MongoDB 8.0.16 replica set: all 255 tests passed without skips on `e1c6be2`; external sends were mocked by the suites.
- `pnpm check:release` passed lint, types, tests and audit, then stopped at the local Turbopack worker-port restriction. The command as a whole is not marked passed.
- Prior Preview connectivity/index and core workflow passes from September 30, plus isolation, registration-disable and quota passes from October 3, remain completed evidence. Their absence from the latest agent run does not invalidate them.

## Approved plan

- [x] Inspect the candidate revision and preserve existing documentation changes.
- [ ] Identify a Ready Preview for `84af0d05ae4d1363ace812d9fa3f69b89b199525`; record its immutable URL and deployment ID.
- [ ] Verify isolated Preview database/indexes, provider configuration, app URL and Turnstile hostname; keep Stripe test-mode and paid price IDs unset.
- [x] Validate stale-form rejection while registration is disabled, unchanged database counts, and immediate admission after re-enabling (user-reported manual pass; raw evidence not supplied).
- [ ] Record sanitized deployment, database-count and log evidence; update only verified readiness gates.
- [x] Review the documentation diff and record verification or concrete blockers.

No commit, push, deployment or Production change is authorized by this plan.

## Review — October 3 validation attempt

- Confirmed the local candidate SHA; preserved the pre-existing readiness checklist additions.
- Live validation is blocked: Chrome returned “Computer Use permissions are not granted”; neither Vercel nor GitHub CLI is installed. An available, uninstalled Vercel connector was suggested but is not yet connected.
- Initial access attempt was blocked; subsequent manual handoff confirmed the Ready candidate URL, dashboard access and branch-specific Preview database configuration. The user confirmed live registration and quota scenarios passed; these gates are now recorded as user-reported passes in [the October 3 validation report](../reports/beta-preview-validation-2026-10-03.md). Raw counts/logs and deployment ID were not supplied; remaining provider/index checks stay open. No external state was changed by the agent.
- Verification: documentation diff reviewed and `git diff --check` passed. No application tests rerun for this documentation-only update.

# Production readiness — next steps

This is the current checklist for continuing Production readiness. Existing application fixes and their automated verification are recorded in the [remediation report](../reports/release-blocker-remediation-2026-10-02.md). Complete each remaining item with dated evidence against the candidate source revision and environment; earlier local tests do not establish live provider or Production readiness.

## Checklist

- [x] Preview database connectivity, restricted application-user access and required indexes — September 30 report; Preview database isolation reconfirmed October 3.
- [ ] Record the exact Preview deployment URL/ID and source revision; confirm its isolated database and provider settings before testing.
- [x] Validate live Preview registration: stale-form rejection, unchanged registration/counter values and immediate admission after re-enabling — user-confirmed manual pass on `84af0d0`; see October 3 report.
- [x] Validate the live quota boundary: cap 100 rejects entry 101, cap 250 admits immediately, restored cap 100 rejects further admissions and preserves entries — user-confirmed manual pass on `84af0d0`; see October 3 report.
- [ ] Verify cross-organization ticket lookup/redemption rejection, staff permissions, filtered participant pagination, and participant-history pagination.
- [ ] Verify email delivery across multiple batches, including early failed/uncertain recipients, recovery, and manual retry; accepted recipients must not be resent and uncertain recipients must require reconciliation.
- [ ] Verify signed delivered, bounced, failed, and test-mode Stripe webhook events against stored outcomes and participant displays; confirm paid checkout remains disabled.
- [ ] Verify Production database indexes, provider settings, hostname restrictions, application URL, platform-admin allowlist, and the Resend webhook secret using the [deployment checklist](../BETA_DEPLOY_CHECKLIST.md).
- [ ] Enforce the automated release checks in CI using a disposable MongoDB replica set; verify required branch checks. Use [release verification](../RELEASE_CHECKS.md) and require integration suites to execute without skips.
- [ ] Measure performance at 100 and 250 registrations and with simultaneous organizations: admission errors, transaction latency, database connections, and email backlog. Fix demonstrated bottlenecks and record supported limits before enabling larger or unlimited quotas.
- [ ] Establish primary/backup monitoring ownership and alerts for failed jobs, unresolved emails, webhook failures, and database outages; record attended pilot hours or independent outage coverage for unattended operation.
- [ ] Verify backup retention, agree recovery targets, perform an isolated restore without sending email, and record recovery results and a compatible rollback target.
- [ ] Demonstrate synthetic organization shutdown and participant deletion, including queued jobs, provider records, backup handling, and preservation of unrelated organizations/participants. Follow the [operations procedures](../BETA_OPERATIONS.md).
- [ ] Fix failures discovered during these checks, repeat affected verification, and record results against the final candidate revision. After an authorized Production release, complete the environment-dependent smoke/log checks and temporary QA-access cleanup.

Paid billing remains disabled. Stripe customer-creation concurrency and paid billing lifecycle tests remain prerequisites for enabling payments.

## Review — readiness checklist documentation

- Saved the remaining Production readiness work as a referenceable checklist and linked the existing evidence, deployment, verification, and operations documents.
- Preserved prior task history; readiness checks remain unchecked until executed and documented.
- Verification: documentation diff reviewed and `git diff --check` passed. Application tests were not rerun for this documentation-only update.

# Resolve free-beta release blockers

## Plan — authorized by user request to resolve blockers

- [x] Inspect the audit, dispatch worker, recovery flow, delivery projections, and existing test coverage; preserve existing documentation changes.
- [x] Fix R2 so unresolved recipients do not block later batches, while preserving retries, provider idempotency, and a visible unresolved-outcome signal.
- [x] Fix R3 so overlapping webhook and worker updates cannot regress winner or non-winner delivery status; reuse the existing delivery ordering rule.
- [x] Add focused regression coverage for multi-batch dispatch, recovery/manual retry, transient failures, and concurrent delivery projections.
- [x] Run targeted checks, relevant MongoDB integration tests using a disposable local database, lint, type checking, and build; document any blocked checks.
- [x] Review the final diff and record changes, verification, and remaining release gates.
- [x] Refresh vulnerable production dependency trees and verify the production audit.
- [x] Add a release verification command that requires a ready local replica set; document reproducible setup.
- [x] Document shutdown, data-request, monitoring, restore, and rollback procedures; record actual external evidence separately.
- [x] Inspect available Preview/Production access; identify missing access and operator decisions.
- [ ] Complete the live Preview/Production gates, restore/capacity evidence, operator assignment, and shutdown/deletion drill listed in the remediation report; browser permissions are currently unavailable.

Scope: free-beta blockers R1–R7. R8 and paid billing remain deferred with paid price IDs unset. No branch, commit, push, merge, or Production deployment is requested.

## Review — October 2 remediation

- Fixed email traversal/retries and atomic delivery projections; removed cleartext recipient information from routine send-error logs.
- Patched production dependencies with a reproducible lockfile; added mandatory replica-set release checks and attended operations procedures; updated privacy handling text.
- Added real MongoDB concurrency, recovery/manual-retry, 100/250 quota-boundary and re-enable checks, plus actual Resend signature compatibility coverage.
- `pnpm install --frozen-lockfile` passed. Full `pnpm check:release` passed: lint, types, 36 files / 255 tests / no skips, no known production vulnerabilities, and build. Missing-URI/unavailable-DB preflight correctly fails.
- Final diff reviewed and `git diff --check` passed. Existing audit documentation was preserved. No external provider, Production data, branch, commit, push, merge or deployment changed.
- Detailed evidence and remaining release blockers: [October 2 remediation report](../reports/release-blocker-remediation-2026-10-02.md). Application gates pass; Production sign-off still needs external R5–R7 checks and the committed candidate revision.

# Production audit — separate branch handoff

## Plan

- [x] Review authorization, tenant isolation, registration/draw/redemption integrity, email delivery, billing, and operational safeguards.
- [x] Run available automated checks and identify any verification limits.
- [x] Create `reports/production-release-audit-2026-09-30.md` with evidence, prioritized work, and acceptance criteria for a separate branch.
- [x] Review the documentation diff and record verification. Audit only; application fixes and deployment are outside this task.

## Review

- Standalone handoff: [Production Release Audit and Remediation Backlog](../reports/production-release-audit-2026-09-30.md). Production sign-off is not recommended; implementation work remains in that document.
- Lint, type checking, and production build passed. Default tests: 217 passed / 29 integration tests skipped. Explicit local-replica-set runs timed out in connection setup, including the retry outside the sandbox.
- Production dependency audit failed: 1 critical, 3 high, 2 moderate, 1 low advisory. Application exploitability is distinguished from dependency severity in the report.
- Two temporary local diagnostic tests reproduced blocked later email batches and delivery-status regression under concurrent webhooks; both were removed after execution. No application fix was applied.
- Documentation diff reviewed and `git diff --check` passed. No branch, commit, deployment, dependency, or external configuration changes.

# Beta launch readiness

## Plan

- [x] Confirm the new branch starts at the reviewed main commit and inspect local deployment prerequisites without exposing secrets.
- [x] Update the launch checklist for the current branch workflow, preview environment, private results, and redemption checks.
- [x] Identify the Vercel project and inspect its production/preview deployments, domain attachment, and environment-variable coverage without reading secret values.
- [x] Configure distinct Preview database and provider values for MongoDB, Clerk, Turnstile, Resend, and Inngest.
- [x] Verify Preview database connectivity and required indexes, then run the core registration, draw, delivered-email, redemption, authorization, settings, billing, and public-page smoke tests.
- [x] Add a dated, sanitized Preview validation report and link it from the reusable deployment checklist.
- [x] Record deferred Preview scenarios and remaining Production configuration, promotion, and post-deployment checks.
- [x] Run documentation checks and review the final diff.

## Next steps — execute in order

These are outstanding launch gates. The completed checklist above records preparation and documentation, not approval to launch.

- [ ] Identify the Ready Preview deployment to test; record its immutable deployment URL/ID and source commit in the validation report. Confirm it still uses the isolated Preview database and providers.
- [ ] Verify public registration enforcement on a fresh, undrawn test organization/date: keep a registration form open, disable the public page, then submit from that form and repeat fresh page/admission requests. Confirm rejection with no new registration or counter increment. Re-enable and confirm a new admission succeeds immediately.
- [ ] Verify the quota boundary on an undrawn test organization/date with 100 admitted registrations: confirm a new unique entry is rejected at cap 100, raise the cap to 250 in Atlas, and confirm the next unique entry succeeds as entry 101 without waiting for a cache TTL. Restore cap 100; confirm another unique entry is rejected and the 101 admitted entries remain intact.
- [ ] Create a second Preview organization; confirm its staff cannot look up or redeem the first organization's winning Reference and the original ticket remains unchanged.
- [ ] Exercise multiple participant-directory and selected-history pages; confirm email-prefix filtering persists across pages, name search works, and history pagination has no missing or repeated entries.
- [ ] Run the bounced-email scenario; confirm the signed Resend event updates the stored recipient/ticket delivery outcome and the participant display.
- [ ] Confirm Stripe credentials are test-mode before configuring its Preview webhook. Send a signed test event and verify HTTP 200; keep paid price IDs unset.
- [ ] Update the dated report with each result and remaining failure; complete all required Preview checks in `BETA_DEPLOY_CHECKLIST.md` before promotion.
- [ ] Verify Production database/indexes, `APP_URL`, Clerk, Turnstile hostname/key pair, Inngest, Resend API/webhook secret, test-mode Stripe, and platform-admin allowlist. Configure and verify the missing Production Resend webhook; keep paid price IDs unset.
- [ ] Confirm automated release gates apply to the exact application revision being released; rerun them if application code changed. Promote the verified source only after Preview and Production configuration gates pass.
- [ ] Verify the Production build and `ticketfarm.ca`: onboarding, registration, draw/email, ticket redemption, authorization, provider webhooks, and error logs. Record results before declaring launch complete.
- [ ] After QA, revoke temporary share access and remove or rotate temporary automation bypasses, accounting for any Preview webhook integrations that still need protected access; retain normal Preview protection.

## Current evidence

- `chore/beta-launch-readiness` produced a Ready protected Preview at the stable branch URL recorded in `reports/beta-preview-validation-2026-09-30.md`.
- Branch-specific Preview settings are configured for the isolated MongoDB database, Clerk Development instance, Turnstile widget, Resend key/webhook, Inngest environment, app URL, and platform-admin allowlist. No secret values are recorded in the repository.
- MongoDB connectivity and all required deployment indexes passed for `ticket_farm_preview`.
- The core free-beta workflow passed end to end: onboarding, registration and duplicate handling, draw, Inngest dispatch/recovery, delivered-email webhook, ticket lookup, exactly-once redemption, participant state, settings, billing beta state, authorization, private routes, and immediate public-page disable/re-enable behavior.
- Stripe, bounced-email handling, cross-organization Reference rejection, live pagination, the Atlas quota-change dry run, disabled-page admission enforcement, Production configuration/promotion, and post-deployment smoke remain outstanding. Public-page visibility was verified; rejection of submissions while disabled was not recorded. The dated report is the authoritative detailed record.

## Review — launch plan clarification

- Added ordered outstanding launch gates with explicit pass conditions for quota changes and disabled-page submissions.
- Aligned the report and reusable quota checklist; marked the older Production Beta Readiness section as historical and superseded.
- Verification: documentation diff reviewed; `git diff --check` passed. No application code or external configuration changed; live scenarios remain unchecked until executed.

## Review — Preview validation documentation

### Changes

- Added `reports/beta-preview-validation-2026-09-30.md` with sanitized evidence for the isolated Preview configuration and every completed end-to-end smoke scenario.
- Recorded the deferred Stripe, bounced-email, cross-organization Reference, pagination, quota-change, Production configuration, promotion, post-deployment, and temporary-access cleanup work.
- Linked the dated evidence report from the reusable beta deployment checklist without marking the generic checklist as universally complete.

### Verification

- `git diff --check` — passed.
- Sensitive-pattern review — the new report contains no provider keys, connection strings, test email addresses, Clerk user IDs, or private ticket References.
- Final documentation diff and repository status reviewed; only the intended Markdown files changed.

### Notes

- The core free-beta Preview workflow is validated. This documentation does not claim Production readiness or completion of Stripe testing.
- No application code, dependency, database, provider configuration, commit, deployment, or Production data was changed by this documentation update.

## Review — local launch preparation

- Updated `BETA_DEPLOY_CHECKLIST.md` to identify the actual production branch/settings, configure preview separately, record its commit/URL, include participant-summary indexes, and verify private-result routes, staff permissions, redemption, and paginated search.
- Added separate production configuration/build verification at promotion, with the official Vercel promotion reference.
- Reviewed the documentation diff and ran `git diff --check` successfully. Application code is unchanged; the previously passing code checks were not repeated for this documentation-only change.
- At that earlier preparation stage, remote configuration, database/index setup, deployment, and Preview smoke were still pending; the current evidence and dated validation report above supersede that point-in-time status.

# Fix merge-review findings

## Plan

- [x] Inspect both findings, callers, and existing tests; user approved the proposed fixes.
- [x] Preserve the email prefix when applying a participant pagination cursor.
- [x] Distinguish failed registrant/winner queries from successful empty results and render the dashboard unavailable state.
- [x] Add regression coverage, run the full replica-set suite and static/build gates, and review the final diff.

## Review

- Combined the email prefix and cursor predicates so subsequent search pages stay within the requested prefix.
- Registrant and winner query failures now return `null`, distinct from successful empty arrays. The dashboard displays its unavailable state when either query fails; registrant cursor execution is awaited so asynchronous failures reach the handler.
- Added nine regression cases covering filtered pagination, database failures, partial dashboard failures, and successful empty results.
- Targeted tests: 3 files / 17 tests passed. Full localhost replica-set suite: 35 files / 246 tests passed with no skips.
- `pnpm lint`, `pnpm exec tsc --noEmit --incremental false`, `pnpm build`, and `git diff --check` passed; final diff reviewed.
- Both merge-review findings are resolved. Changes are uncommitted; no merge or deployment performed.

# Complete `fix/prod-ready` verification

## Plan

- [x] Inspect the participant-summary write paths, backfill, integration fixtures, and existing readiness checklist.
- [x] Add real-MongoDB summary coverage for successful/failed registration, successful/failed draw, and exactly-once redemption.
- [x] Make the backfill callable from tests without changing its command-line behavior, and cover replacement, tenant isolation, ticket states, changing names, and idempotency.
- [x] Run the targeted replica-set tests and the full replica-set suite.
- [x] Run lint, type checking, production build, and `git diff --check`.
- [x] Review the final diff and worktree, close findings #15 and #16, and record final verification evidence.

## Review

### Changes

- Added disposable-replica-set assertions for registration, draw rollback/counters, exactly-once redemption counters, and backfill replacement/idempotency across organizations.
- Exported the database-scoped backfill operation while preserving the existing environment-driven command-line entry point.

### Verification

- Targeted real-MongoDB integration tests — 3 files / 19 tests passed; focused participant, registration, draw, and redemption unit tests — 4 files / 76 tests passed.
- Full replica-set suite — 34 files / 237 tests passed with no integration skips.
- `pnpm lint`, `pnpm exec tsc --noEmit --incremental false`, `pnpm build`, and `git diff --check` — passed.

### Notes

- Verification used only the localhost disposable replica set and randomly named test databases. No production database, dependency, public API, schema, commit, push, or deployment was changed.

# Operational integrity controls (finding #16)

## Plan

- [x] Inspect the audit finding, index setup/verifier, lottery query callers, and existing test coverage; retain finding #15's replica-set verification as an explicit release-blocking reminder.
- [x] Expand the read-only required-index verifier to cover all foundational unique invariants created by `setupIndexes`.
- [x] Keep the winner lookup tenant-scoped and return explicit unavailable results from lottery dashboard queries instead of fabricated empty/open data; update the dashboard to render that state safely.
- [x] Add focused unavailable-state coverage; the winner lookup was already tenant-scoped in the current revision.
- [x] Run the broader suite and production build; the complete replica-set suite and all static/build checks passed.

## Final review

- Required-index verification now covers registrant, lottery, ticket, and organization uniqueness invariants alongside the existing operational indexes.
- A failed dashboard stats query now carries an explicit unavailable marker and renders a retry-safe staff message instead of healthy-looking empty data.
- The final replica-set suite passed all 34 files / 237 tests; `pnpm lint`, `pnpm exec tsc --noEmit --incremental false`, `pnpm build`, and `git diff --check` also passed.

## Deferred follow-up

- Repository CI and an application audit trail are separate delivery/retention design tasks. They require decisions on provider, audit-event schema, retention, and actor-data policy, so they are not bundled into this corrective pass.

# Indexed participant summaries and bounded history (finding #15, part A)

## Plan

- [x] Inspect finding #15, the participant, lottery-dashboard, redemption, draw, and platform query/write paths, indexes, types, tests, and working tree; split the unrelated platform-directory work into part B.
- [x] Add a `participant_summaries` collection, typed helper, and verified indexes: unique `{ orgId, email}`, email-order pagination, and normalized-name-order pagination. Store display `latestName` separately from its lowercased search key.
- [x] In the existing registration and draw transactions, atomically upsert/increment each participant summary. Update redemption to use the existing conditional ticket update and its matching summary-counter update in one transaction, retaining every existing user-visible outcome.
- [x] Replace the all-history participant aggregation with bounded indexed summary queries. Use explicit email and name prefix search modes with matching sort/cursor keys, rather than an unindexable `$or` query; preserve the page's list result contract.
- [x] Cursor-paginate selected participant history by the stable registration date and fetch only tickets for that page. Bound the lottery dashboard's daily registrant display with a visible truncated-result indication rather than silently omitting rows.
- [x] Add an idempotent backfill script that derives summaries from registrants and tickets. Document a maintenance-window deployment sequence: create indexes, pause registration/draw/redemption writes, run and validate the backfill, deploy the readers/writers, then resume writes. Do not run a live rebuild alongside unsynchronized writers.
- [x] Add disposable-replica-set coverage for summary correctness across registration/draw/redemption and the backfill script; focused unit coverage for read and redemption contracts is complete.
- [x] Re-run full local replica-set verification; all integration, static, and production-build checks passed.

## Final review

### Changes

- Added transactionally maintained participant summaries and indexed, cursor-bounded participant reads/history.
- Added a 250-row daily dashboard display cap with a visible truncation message, index verification, and a maintenance-only summary rebuild script.

### Verification

- Focused participant, registration, draw, and redemption unit tests — 4 files / 76 tests passed.
- Targeted summary integration tests — 3 files / 19 tests passed against the disposable replica set.
- Full replica-set suite — 34 files / 237 tests passed with no integration skips.
- `pnpm lint`, `pnpm exec tsc --noEmit --incremental false`, `pnpm build`, and `git diff --check` — passed.

### Verification environment

- Recreated the stopped localhost-only disposable replica set and used randomly named databases that each test suite dropped afterward. No production database was accessed.

## Platform directory batching (finding #15, part B)

### Plan

- [x] Inspect the directory action, page, mocks, supporting indexes, and the timezone-specific daily-count constraint.
- [x] Add and verify a `{ createdAt: -1, _id: -1 }` organization cursor index; page organizations at 50 records with a stable opaque cursor.
- [x] Replace the five-per-organization fan-out with set-based aggregations scoped to the current page: total registrants, total tickets, last activity, and daily counts bucketed by each organization's local date.
- [x] Preserve the existing row fields, add a directory result cursor, and add a Next-page control to the platform page.
- [x] Update directory unit tests for authorization, bounded organization reads, timezone buckets, and aggregation-based metrics.
- [x] Run targeted tests, lint, type check, production build, and diff checks; final local replica-set verification completed in the finding #15 gate above.

### Review

- Replaced the unbounded organization read and 1 + 5N fan-out with a 50-row `{ createdAt, _id }` cursor page plus one registrant and one ticket aggregation for that page.
- Daily registrant metrics retain each organization’s own local date; the platform page exposes a Next control without changing row fields.
- `pnpm test tests/platform-orgs.test.ts`, `pnpm lint`, `pnpm exec tsc --noEmit --incremental false`, `pnpm build`, and `git diff --check` passed.

# Self-healing MongoDB connection cache (finding #14)

## Plan

- [x] Inspect the MongoDB connection cache, test conventions, deployment checklist, and working tree.
- [x] Add fixed beta pool/timeout options and clear only a failed cached connection attempt.
- [x] Add isolated cache tests for recovery, concurrent sharing, successful reuse, and exact driver options.
- [x] Document the Atlas connection limits and next-request recovery behavior.
- [x] Run targeted and full test suites, lint, type check, production build, and diff checks; review the final diff.

## Review

### Changes

- Added a fixed 10-connection maximum pool, zero minimum pool, and 5-second MongoDB connect/server-selection timeouts.
- Clear a rejected cached connection promise only when it is still the active attempt, allowing the next request to reconnect without changing successful reuse or concurrent sharing.
- Added isolated cache coverage and an Atlas operational checklist note. No dependencies or lifecycle APIs were added.

### Verification

- `pnpm test tests/mongodb.test.ts` — 4 tests passed.
- `TICKET_FARM_TEST_MONGODB_URI='mongodb://127.0.0.1:27187/?replicaSet=ticketfarmtest' pnpm test` — 33 files, 234 tests passed.
- `pnpm lint`, `pnpm exec tsc --noEmit --incremental false`, `pnpm build`, and `git diff --check` — passed.

### Notes

- The first full-suite attempt found the disposable localhost replica set stopped; after starting the existing `/private/tmp` test replica set, the full suite passed. No production database was accessed.
- Reviewed scope: only the MongoDB cache, dedicated tests, Atlas checklist, and finding #14 task record changed.

# Harden public registration abuse controls (finding #6)

## Approved plan

- [x] Replace loose registration parsing with bounded Zod validation: trimmed name (1–120), normalized valid email (maximum 254), consent, and a Turnstile token no longer than 2,048 characters; mirror field limits in the form.
- [x] Replace refundable success counters with non-refundable attempt budgets applied before organization lookup, duplicate lookup, Turnstile verification, and admission: a global hashed-IP one-hour budget (default 500, configurable with `PUBLIC_REGISTRATION_IP_ATTEMPT_LIMIT`) and a hashed email-plus-org-slug budget of 10/hour.
- [x] Prefer Vercel's `x-vercel-forwarded-for` client-IP header and use `x-forwarded-for` only when absent; validate the selected value as one IP, fail closed on malformed values, and allow missing headers only in development.
- [x] Add a dependency-free Cloudflare Turnstile managed widget and server-side Siteverify helper. Verify the client IP, action `public_registration`, and an exact hostname allowlist; retry one transient failure with the same UUID idempotency key and a three-second timeout per attempt.
- [x] Fail closed when Turnstile is unavailable or misconfigured; reject missing, invalid, expired, replayed, wrong-action, and wrong-host tokens; reset the single-use widget after every unsuccessful submission.
- [x] Require `NEXT_PUBLIC_TURNSTILE_SITE_KEY`, `TURNSTILE_SECRET_KEY`, and comma-separated `TURNSTILE_ALLOWED_HOSTNAMES`; document the optional IP-budget override and preview hostname setup.
- [x] Move duplicate detection behind the budgets and challenge, return the ordinary success result without inserting or consuming quota, and keep `enterLottery`'s existing result type.
- [x] Update the privacy notice and operational documentation for Cloudflare, Turnstile configuration/test keys, shared-network override policy, and preview smoke scenarios; remove stale claims that registration has no rate limiting.
- [x] Add unit coverage for validation, trusted-IP handling, durable attempt budgets, Turnstile response/retry cases, uniform duplicate success, and ordering before expensive work.
- [x] Update the real MongoDB admission suite to use verified challenges and confirm quota, draw concurrency, duplicate, rollback, and rate-limit invariants remain intact.
- [x] Run the full local replica-set suite, lint, type checking, production build, and `git diff --check`; review the final diff and record changes, verification, and limitations below.

## Decisions and assumptions

- Cloudflare Turnstile Managed mode plus attempt budgets is the private-beta anti-abuse strategy. It raises the cost of distributed abuse but does not prove ownership of the supplied email; email confirmation remains a future escalation if beta abuse warrants it.
- Duplicate submissions receive the same success UI as new registrations but create no record and consume no lottery quota.
- Challenge/provider/configuration failures fail closed.
- The shared-network IP budget defaults to 500 attempts/hour and can be raised deliberately for a supervised event through configuration.
- The pre-challenge email-plus-slug budget can temporarily lock out a targeted email. Accept this tradeoff for the supervised pilot.
- Turnstile hostnames are checked against an explicit server-side allowlist for preview and production.
- Ticket Farm is assumed to run directly behind standard Vercel ingress without a custom trusted proxy.
- Cloudflare's passing test secret currently returns a dummy hostname and no action, so strict Siteverify checks reject it. Use test keys to check rejection and real preview keys for successful end-to-end registration.
- Vercel documents `x-vercel-forwarded-for` as its stable copy of `x-forwarded-for`, with incoming `x-forwarded-for` overwritten on standard ingress. Verified Proxy Lite is available on Hobby/Pro for supported providers, while custom trusted proxy support differs; any proxy change requires a new IP-policy review. See https://vercel.com/docs/headers/request-headers and https://vercel.com/docs/security/reverse-proxy.
- Finding #7 and later production-readiness findings are out of scope for this task.

## Review

### Changes

- Added global IP and email-plus-canonical-slug attempt budgets, bounded input validation, trusted Vercel IP handling, and server-side Turnstile verification. Removed rate-limit refunds.
- Added the Managed widget and uniform duplicate success while preserving transactional admission and quota behavior.
- Updated environment, privacy, project, and beta deployment documentation; no dependencies added.

### Verification

- `TICKET_FARM_TEST_MONGODB_URI='mongodb://127.0.0.1:27187/?replicaSet=ticketfarmtest' pnpm test` — 25 files, 189 tests passed, including real local MongoDB admission tests.
- `pnpm lint`, `pnpm exec tsc --noEmit --incremental false`, `pnpm build`, and `git diff --check` — passed. The public organization route remains dynamic.
- Live Cloudflare passing test secret returned a dummy hostname and no action; the failing test secret returned `success: false`. These provider probes confirm why the application requires real preview keys for successful end-to-end smoke.

### Limits

- Preview smoke with real Turnstile keys and configured preview hostname remains a deployment step; no preview credentials or deployment were available in this workspace.
- The pre-challenge email budget can temporarily block a targeted email, and shared networks can reach the global IP budget. Neither control proves email ownership.
- The disposable replica set was bound to localhost and used random test databases. No production database, dependencies, commits, or deployment were changed.

# Authoritative public-page and quota state (finding #5)

## Root cause

`lib/org-cache.ts` caches the whole organization document per process for 5 minutes and
is the only source for both public boundaries (`app/[orgSlug]/page.tsx`,
`enterLottery`). `publicPageEnabled`, `timezone` and `maxRegistrantsPerDay` are therefore
served stale. `updateOrganizationSettings` invalidates only on slug change, and only on the
instance that handled the request; the Stripe path (`updateSubscriptionStatus`) invalidates
nothing. Caching cannot be made authoritative here: a fresh read of these fields is the same
single indexed `findOne` the cache was avoiding.

## Plan

- [x] Move `getOrgBySlug` into `lib/orgs.ts` as an uncached `findOne({ slug, publicPageEnabled: true })`; delete `lib/org-cache.ts`.
- [x] Update the two callers (`app/[orgSlug]/page.tsx`, `lib/actions/lottery.actions.ts`) and drop `invalidateOrgCache` from `lib/actions/org.actions.ts`.
- [x] Remove the "5 minutes to propagate" notice in `components/org-settings-form.tsx`.
- [x] Document the effective-time rule in `BETA_DEPLOY_CHECKLIST.md` and `PROJECT_SUMMARY.md`: settings and quota changes apply to the next request on every instance; admitted registrations are never revoked; a cap below the day's count stops further admission that day.
- [x] Tests: replace `tests/org-cache.test.ts` with `tests/orgs.test.ts` coverage (DB read per call, `publicPageEnabled` filter); repoint mocks in `tests/public-registration.test.ts`; make the registration integration suite seed/read the real organization collection; drop invalidation assertions in `tests/org-actions.test.ts`; add real-database regressions showing a disable refuses the next admission and a quota change affects the next attempt.
- [x] Verify: targeted tests, full suite against the local replica set, `pnpm lint`, `tsc --noEmit`, `pnpm build` (confirm `/[orgSlug]` stays dynamic, not prerendered).
- [x] Add a preview smoke step for the acceptance boundary: after disabling a page, repeat page and admission requests across fresh requests/instances and confirm immediate refusal; change the quota and confirm the next admission observes it without a TTL wait.
- [x] Review the final diff and record verification and limits.

## Scope notes

- Leave `APP_SCALE_PLAN.md` and `SAAS_PLAN.md` unchanged because their cache references describe historical design intent; update the current operational sources `BETA_DEPLOY_CHECKLIST.md` and `PROJECT_SUMMARY.md`.
- Removing the negative cache means unknown-slug traffic performs an indexed MongoDB lookup per request. Keep request-budget and bot mitigation changes in finding #6 rather than coupling them to authority correctness.
- Define "next request" as a request whose authoritative organization lookup begins after the settings or quota write completes. An already in-flight request is not revoked; admitted registrations remain valid.

## Review — authoritative public state

### Changes

- `getOrgBySlug` now lives in `lib/orgs.ts` and reads `{ slug, publicPageEnabled: true }` on
  every call; `lib/org-cache.ts` and its test are deleted. Both public boundaries — the page
  render and `enterLottery` — resolve the organization from MongoDB per request, so
  `publicPageEnabled`, `timezone` and `maxRegistrantsPerDay` are authoritative on every
  instance.
- `updateOrganizationSettings` no longer invalidates a cache, and the settings form no longer
  promises a 5-minute slug propagation delay.
- `BETA_DEPLOY_CHECKLIST.md` and `PROJECT_SUMMARY.md` state the effective-time rule and replace
  the TTL wait in the Atlas escalation dry-run; a disable/re-enable smoke step was added to the
  preview walkthrough.
- The registration integration suite seeds a real `organizations` document instead of mocking
  the lookup, and drives capacity cases through that document. Added regressions: a disable
  refuses the next admission, and a quota lowered then raised is observed on the next attempt.

### Verification

- `TICKET_FARM_TEST_MONGODB_URI='mongodb://127.0.0.1:27187/?replicaSet=ticketfarmtest' pnpm test`
  — **24 files, 166 tests passed**, no skips; both integration suites ran.
- `pnpm lint`, `pnpm exec tsc --noEmit --incremental false`, `pnpm build` — passed.
- `pnpm build` route table shows `ƒ /[orgSlug]` (server-rendered on demand), so no
  `force-dynamic` directive was needed and no full-route cache can serve a disabled page.
- `git diff --check` clean; final diff reviewed.
- The first suite run failed in `beforeAll` because the local disposable mongod was running
  without an initiated replica set; initiated it on 127.0.0.1:27187 and re-ran. No application
  database was used.

### Limits

- Multi-instance behavior is argued from the removal of all process-local state and verified
  against a real database in-process; the preview disable/re-enable smoke across Vercel
  instances remains an unchecked deployment step.
- Unknown-slug traffic now performs an indexed lookup per request. A request budget belongs to
  finding #6.
- `APP_SCALE_PLAN.md` and `SAAS_PLAN.md` still describe the cache as historical design intent
  and were intentionally left unchanged.
- Editor formatting (Prettier) reflowed unrelated lines in `lib/actions/org.actions.ts`,
  `lib/actions/lottery.actions.ts`, the touched tests, and the `PROJECT_SUMMARY.md` tables.
  Those hunks are formatting only and were preserved, not reverted.

# Transactional registration admission

## Approved plan

- [x] Inspect registration, draw transaction, indexes, and disposable database tests.
- [x] Commit quota and registration together; preserve limiter policy and refund definitive failures once.
- [x] Handle full/closed, missing counters, duplicate races, retries, and uncertain commits.
- [x] Update unit tests and add local replica-set concurrency/rollback coverage.
- [x] Run full local replica-set suite, lint, type checking, production build, and review diff.

Pre-launch assumption: no historical counter reconciliation or production migration. Deployment must verify unique registration `(orgId, email, date)` and lottery `(orgId, date)` indexes. Production deployment/index status remains unverified.

## Review — transactional admission

### Changes

- Registration and quota increment commit together on the lottery document used by the draw; callbacks allow driver retries and retain one registrant ID.
- Initialization cannot reopen/reset a lottery. Legacy missing counters count scoped registrations within the transaction. Full, zero-cap, closed, and unavailable responses are distinct.
- Both limiter outcomes settle before admission. Confirmed consumptions are refunded once on definitive failure, including partial limiter failure; refund errors cannot replace the response. No quota compensation remains.
- Uncertain commits use the attempt ID for primary/majority confirmation. Unconfirmed outcomes retain rate-limit consumption and return an explicit uncertainty response.
- Added 11 disposable local replica-set tests and updated 32 registration unit tests. Both controlled draw orderings and competing admissions assert the committed outbox recipient snapshot.

### Verification

- `TICKET_FARM_TEST_MONGODB_URI='mongodb://127.0.0.1:27187/?replicaSet=ticketfarmtest' pnpm test` — **25 files, 164 tests passed**, including all integration tests.
- `pnpm lint` — passed.
- `pnpm exec tsc --noEmit --incremental false` — passed.
- `pnpm build` — passed.
- `git diff --check` — passed; final code/test diff reviewed.
- Initial integration connection attempts timed out because no local server was running. Started a fresh localhost-only disposable replica set; successful tests created/dropped random test databases. No application database was used.

### Deployment requirements and limits

- Before deployment, inspect installed indexes directly (`registrants.listIndexes()` and `lotteries.listIndexes()`) and require unique `{ orgId: 1, email: 1, date: 1 }` and `{ orgId: 1, date: 1 }`, respectively. Integration setup creates both. The existing index verifier alone does not verify these foundational constraints; also verify the existing global unique ticket reference index at deployment.
- Deployment and installed production indexes remain unverified. No production migration or historical counter reconciliation performed; the pre-launch assumption remains explicit.
- Commit uncertainty is covered with driver-error mocks; real replica-set tests cover transaction conflict retries and rollback, not network-failure injection. Network failure can still prevent a definitive client answer even though quota and registration remain atomic.
- Existing rate-limit policy, response shape, organization/date scoping, and `CLAUDE.md` user changes preserved. No dependencies added, commits made, or deployment performed.
- This resolves the registration/draw admission and separate quota/insert findings (#3 and #4); earlier task reviews below are historical. Other readiness findings remain out of scope.

# Private draw results and redemption

## Approved implementation

- [x] Inspect draw snapshot, references, email/outbox, authorization, pickup model, and public routes.
- [x] Persist non-winner notification work in the draw transaction and extend delivery/retry tracking.
- [x] Remove public results and update email/privacy wording; retain existing pickup fields.
- [x] Add organization-scoped reference lookup and atomic check-in in the Lottery dashboard.
- [x] Verify notifications, authorization, public access, and concurrent redemption; run project checks.
- [x] Review final diff and record verification/limitations.

## Results/redemption review — September 14, 2026

### Changes

- Removed `/{orgSlug}/winners` and its registration link. Legacy `/winners` remains an explicit 404.
- Reused the cryptographically generated 12-character reference and existing unique-index definition. No additional credentials or registrant lookup flow.
- Saved non-winner recipient IDs and email payloads in the draw outbox transaction alongside winner tickets. Existing `(orgId, date)` identifies the single daily draw. No invented eligibility statuses; only the transaction's actual entrant snapshot is notified.
- Added non-winner notification acceptance/error tracking and extended the existing current-day retry action. Successful writes cannot be overwritten by concurrent failure writes; both templates use stable provider idempotency keys.
- Added a staff reference panel with explicit confirmation. Atomic `ACTIVE` to `CHECKED_IN` update records `checkedInAt`; cross-organization references behave as invalid. Participant history exposes check-in time and non-winner email acceptance/error state.
- Tightened member-role authorization and the winner query's organization scope. Updated registration, privacy, and pickup-proof copy.
- Preserved existing pickup time/location. Existing date is explicitly labeled lottery date. No pickup-date setting or resend-management feature was added.

### Verification

- Full suite with disposable local MongoDB replica set: **24 files, 131 tests passed**, including real transaction rollback, snapshot/retry exclusion of late registrations, tenant isolation, and concurrent redemption (exactly one success and stable timestamp).
- Reproduce database integration tests using `TICKET_FARM_TEST_MONGODB_URI='mongodb://127.0.0.1:<port>/?replicaSet=<name>' pnpm test`. Tests create and drop only a randomly named local test database. Without this variable, four integration tests are explicitly skipped.
- `pnpm lint`, `pnpm exec tsc --noEmit --incremental false`, `pnpm build`, and `git diff --check` passed.
- Production-server HTTP checks: `/example-org/winners` and `/winners` returned **404**; anonymous `/dashboard/lottery` returned **307** to authentication.
- Inspected public routes/actions/API entry points and retained authenticated dashboard queries. Email markup and provider-call tests verify recipient, reference, instructions, and idempotency keys. No real notification emails were sent.

### Limitations / remaining readiness work

- Configured database read-only count/index check failed with DNS `ENOTFOUND`, including outside the sandbox. Existing production data and installed production indexes could not be verified. The user's pre-launch assumption remains explicit; no production data was modified.
- Report issues #3 (registration/draw admission race), #8 (stuck dispatch leases), and remaining #9 concerns (provider pacing, large event payloads, recovery after provider idempotency expires) are not resolved by this focused change. Snapshot-based notifications exclude late entrants but do not repair admission fairness. Provider acceptance is not guaranteed inbox delivery.
- No authenticated browser or live Inngest/Resend delivery walkthrough was performed. Deployment/provider checks remain necessary before launch.
- No dependencies added. Existing untracked `AGENTS.md` and previous task history preserved. Final diff reviewed; no commits or deployment performed.

# Production Beta Readiness — todo.md

> Historical record — superseded by the current Beta launch readiness plan at the top of this file, the dated Preview validation report, and `BETA_DEPLOY_CHECKLIST.md`. Do not execute the older smoke/release instructions below: duplicate entries now return ordinary success, private winners routes return 404, and quota changes must take effect on the next admission without a cache-TTL wait. Unchecked historical items do not represent current execution status.

## Summary

Prepare Ticket Farm for a Vercel-hosted private beta on ticketfarm.ca with open
organization signup, a fresh production MongoDB database, shared production sender
hello@ticketfarm.ca, Stripe kept in test mode, paid checkout hidden, and beta orgs
that need more than the free 100/day limit granted manually by a platform admin.

## Current blockers (verified)

- [x] `pnpm lint` fails on `scripts/ensure-next-dev-manifests.cjs` (3 `@typescript-eslint/no-require-imports` errors). — Resolved: added the file to `globalIgnores` in `eslint.config.mjs`.
- [x] `pnpm build` reportedly hangs locally at "Creating an optimized production build…". — Not reproduced after `pnpm clean && pnpm build`. Build now completes cleanly (compile ~2s, 13 static pages generated, exit 0). Suspected cause: stale `.next` cache. Re-verify on Vercel preview before promoting.
- [x] `middleware.ts` uses the legacy convention. Next 16 warns to migrate to `proxy.ts`. — Resolved: `git mv middleware.ts proxy.ts`, updated `tests/middleware.test.ts` imports from `@/middleware` → `@/proxy`. All 36 tests pass; build no longer warns.

## Key changes

### 1. Fix release blockers

- [x] Lint: ignored `scripts/ensure-next-dev-manifests.cjs` in `eslint.config.mjs`. `pnpm lint` now exits 0.
- [x] Build hang: `pnpm clean && pnpm build` resolved it on first try. Build output shows Turbopack compile ~2s, TS check 2.5s, 13 static pages generated, exit 0. Still need to confirm green build on Vercel preview before promotion.
- [x] Migrate `middleware.ts` → `proxy.ts` per Next 16. Done via `git mv` (history preserved). `clerkMiddleware` wrapper, route matchers, and onboarding redirect logic all preserved as-is — Clerk 6.37.3 still only exports `clerkMiddleware`, no `clerkProxy` needed. Build clean, tests green.

### 2. Configure production infrastructure

- [ ] (Vercel/Atlas dashboard work) Create a fresh MongoDB Atlas production database. Run `pnpm setup-db` once against prod env vars to create indexes.
- [ ] (Vercel dashboard work) Configure Vercel production env vars:
  - MongoDB: `MONGODB_URI`, `MONGODB_DB_NAME`
  - Clerk: `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY`, `CLERK_SECRET_KEY`, sign-in/up/after-\* URLs
  - Resend: `RESEND_API_KEY`
  - Stripe (test mode): `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`, `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY`
  - **Intentionally leave unset:** `STRIPE_STARTER_PRICE_ID`, `STRIPE_GROWTH_PRICE_ID`, `STRIPE_SCALE_PRICE_ID` (see §3)
  - Platform: `PLATFORM_ADMIN_USER_IDS`
  - Inngest production: `INNGEST_EVENT_KEY`, `INNGEST_SIGNING_KEY` — provider-side wiring only; app code does not currently read these and does not need to.
- [ ] (Vercel/Clerk dashboard work) Connect `ticketfarm.ca` to the Vercel project; add the domain to Clerk allowed redirect/origin URLs.
- [x] Do NOT add Clerk webhooks or `CLERK_WEBHOOK_SECRET` for beta. Org creation stays owned by the in-app onboarding flow. Decision recorded; no code change needed.
- [x] Audited `.env.example` vs every `process.env.*` reference in the codebase. Only gap was `SEED_ORG_ID`, which is read only by the one-shot `scripts/migrate-add-orgid.ts` migration; not relevant for a fresh prod DB, intentionally left out. Added a comment on the `STRIPE_*_PRICE_ID` block documenting the unset-in-beta decision.

### 3. Beta billing behavior (decision: option C — env-driven, zero code change)

- [x] In Vercel production, leave `STRIPE_*_PRICE_ID` unset. Verified code path: `getPriceIdForPlan` (`lib/plan-limits.ts:32`) returns `undefined`, billing page falls through to the "Available after beta." fallback. (Dashboard step remains — must be set as unset in Vercel during §2.)
- [x] Verified `BillingActionButton action="portal"` (`app/(dashboard)/billing/page.tsx:118`) is gated by `org.stripeCustomerId`. Beta orgs in test mode without a customer ID will not see it.
- [x] Bonus: changed the no-priceId fallback copy from operator-style "Price ID not configured." to customer-facing "Available after beta." (`app/(dashboard)/billing/page.tsx:180`).
- [x] Document the manual escalation path for beta orgs that need >100/day. Landed in `BETA_DEPLOY_CHECKLIST.md` §6 (lines 120–132). Operator note covers `clerkOrgId` lookup, `planName` / `maxRegistrantsPerDay` / `updatedAt` fields, and explicit "do not touch" guard on `subscriptionStatus` and `stripeCustomerId`.

### 4. Public trust pages (concrete checklist, no design pass)

- [x] Home (`app/page.tsx`): added "· Private Beta" to the eyebrow line and a footer row with Privacy / Terms / hello@ticketfarm.ca links. Hero copy and primary CTA preserved.
- [x] About (`app/about`): replaced the placeholder `<div>About</div>` with minimal beta-appropriate copy and a contact link.
- [x] Added `app/privacy/page.tsx`: account data, lottery-registration data, email use, org isolation, subprocessor list, contact.
- [x] Added `app/terms/page.tsx`: beta status disclaimer, customer data ownership, acceptable use, beta billing note, limited-liability clause, contact.
- [ ] Out of beta scope: analytics, check-in scanner, member-management UI. Do not touch.

## Test plan

### Automated gates (must pass before deploy)

- [x] `pnpm lint` — clean (one advisory: baseline-browser-mapping data >2 months old, non-blocking).
- [x] `pnpm test` — 15 files, 72 tests, all pass (540ms).
- [x] `pnpm build` — compile 2.0s, TS 2.5s, 15 routes generated, `Proxy (Middleware)` confirmed.

### Test updates

- [x] Update `tests/middleware.test.ts` to import and exercise `proxy.ts` post-migration. Done — 4 `@/middleware` import paths swapped to `@/proxy`; existing mocks carried over unchanged. All 4 cases still pass.
- [ ] No new automated test for checkout hiding — the mechanism is "env var unset", and a unit test for that is brittle. Cover it in the manual smoke instead.

### Manual smoke test on Vercel preview

- [ ] Sign up a new user; create an org via onboarding; land on lottery dashboard.
- [ ] Public registration at `https://<preview>/{orgSlug}` works; duplicate same-day entry shows the duplicate message.
- [ ] Draw winners; Inngest enqueues `send-winner-emails`; Resend dispatches.
- [ ] `/winners`, org settings, billing page (no checkout buttons visible), and `/platform` access (admin only) all render.
- [ ] Stripe webhook endpoint returns 200 on a test-mode event.
- [ ] Atlas escalation dry-run: pick one beta test org, bump `maxRegistrantsPerDay` from 100 → 250 directly in Atlas, wait for the org slug cache TTL (up to 5 min), verify public registration accepts the 101st entry that day, then reset the org.
- [ ] Production logs show no unhandled errors during smoke path.

## Release process

- [ ] Deploy branch to Vercel preview.
- [ ] Run full automated gate + manual smoke against preview.
- [ ] Confirm production MongoDB indexes exist post `pnpm setup-db`.
- [ ] Promote tested Vercel deployment to production; point `ticketfarm.ca` at it.

## Assumptions

- Vercel is the production host.
- Production starts with a fresh database (no migration of staging data).
- Stripe stays in test mode for the duration of beta.
- Paid checkout is hidden by unsetting price IDs.
- Platform admins have Atlas read/write access to the production cluster. `/platform/orgs` remains view-only during beta; Atlas is the only operator path for beta limit bumps.
- Monitoring uses Vercel, Clerk, Stripe, Resend, Inngest, and MongoDB dashboards only. No Sentry or custom alerting in beta.
- Shared sender is `hello@ticketfarm.ca`; per-org sender domains are deferred.

## Review

Code-side beta-readiness work is complete:

- **Blockers cleared:** lint (`scripts/ensure-next-dev-manifests.cjs` ignored), build (stale `.next` was the cause), Next 16 `middleware.ts` → `proxy.ts` migration.
- **Billing:** `STRIPE_*_PRICE_ID` left unset; fallback copy switched to customer-facing "Available after beta."
- **Trust pages:** Home eyebrow/footer, About, Privacy, Terms all landed.
- **Env audit:** `.env.example` reconciled against every `process.env.*` reference.
- **Atlas runbook:** documented in `BETA_DEPLOY_CHECKLIST.md` §6.

### BETA_DEPLOY_CHECKLIST §0 — code-readiness gates (verified 2026-06-19)

All seven gates pass:

| Gate                                                 | Evidence                                                                                                                                                                                                                                 |
| ---------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `pnpm lint`                                          | Clean.                                                                                                                                                                                                                                   |
| `pnpm exec tsc --noEmit`                             | No errors.                                                                                                                                                                                                                               |
| `pnpm test`                                          | 15 files / 72 tests pass.                                                                                                                                                                                                                |
| `pnpm build`                                         | Compile 2.0s, TS 2.5s, 15 routes, `Proxy (Middleware)` confirmed.                                                                                                                                                                        |
| Font loading prod-safe                               | `app/layout.tsx` uses `next/font/google` (Geist + Geist_Mono), build-time self-hosted.                                                                                                                                                   |
| Participant history uses DB aggregation + pagination | `lib/actions/participants.actions.ts:39` — `$match`/`$group`/`$lookup` pipeline, cursor by `email: { $gt: cursor }`, `$limit: limit + 1`.                                                                                                |
| Checkout server-side plan-based                      | `app/api/billing/create-checkout/route.ts` — client sends `planName`, server `getPriceIdForPlan`, redirects use `getAppUrl()` (not request `Origin`), admin gate + plan allowlist.                                                       |
| Org onboarding rejects mass-assignment               | `lib/actions/org.actions.ts:50` — `createOrganizationSchema` accepts only `name`/`slug`/`timezone`; `orgSettingsSchema` (line 135) uses `.strict()`. `clerkOrgId`, `planName`, `subscriptionStatus`, `stripeCustomerId` are server-only. |
| Sender restricted to `ticketfarm.ca`                 | `lib/actions/org.actions.ts:37` — `isTicketFarmSender` refines `emailFromAddress` on update; default is `hello@ticketfarm.ca`.                                                                                                           |
| Lottery draw uses crypto-grade randomness            | `lib/actions/lottery-draw.actions.ts:3` — `randomInt` from `crypto`; Fisher-Yates shuffle; duplicate `ticketId` aborts via `DrawUserError`.                                                                                              |

Remaining work is all dashboard-driven and must be performed in Vercel/Atlas/Clerk/Stripe consoles:

1. Provision prod MongoDB; run `pnpm setup-db` against prod env.
2. Set Vercel prod env vars (block in `BETA_DEPLOY_CHECKLIST.md` §2).
3. Wire `ticketfarm.ca` in Vercel + Clerk allowed URLs.
4. Deploy to preview, run manual smoke (§5), promote.

# Close finding #7 and align dashboard permissions

## Approved plan

- [x] Inspect organization setup, dashboard controls, action guards, tests, and role documentation.
- [x] Require an organization admin before initial settings are parsed or stored.
- [x] Show unprovisioned members an admin setup message while preserving admin auto-setup and provisioned member access.
- [x] Keep member lottery information, References, and ticket check-in visible; hide draw, email-retry, settings, and billing controls.
- [x] Update focused permission tests and role documentation.
- [x] Run targeted tests, full suite, lint, type check, build, and diff check; review the final diff.

## Review

### Changes

- Required `org:admin` before initial organization validation or database access, while preserving the action result shape.
- Added a member waiting state during setup and kept admin auto-provisioning and provisioned member access.
- Kept lottery data, winner References, and ticket pickup available to members; limited draw, email retry, settings, and billing controls to admins.
- Updated role documentation and focused permission tests. No dependencies added.

### Verification

- Targeted permission tests passed.
- Local replica-set suite: 28 files, 202 tests passed.
- `pnpm lint`, `pnpm exec tsc --noEmit --incremental false`, `pnpm build`, and `git diff --check` passed.

### Notes

- The first full-suite attempt timed out because the disposable local MongoDB replica set was stopped. It passed after restarting that local server.
- Real-key Turnstile preview smoke and winner-email recovery findings #8 and #9 remain follow-on work.

# Recover interrupted winner email dispatches (finding #8)

## Approved plan

- [x] Inspect the outbox claim, recovery cron, indexes, tests, and deployment monitoring notes.
- [x] Reclaim stale `dispatching` rows using the existing status/updated-time index and fence writes with a per-claim token.
- [x] Continue recovery after a row-level dispatch error, surface exhausted rows in Inngest failed runs, and document the operator check.
- [x] Add regression coverage for crash/reclaim, overlapping workers, failed-row isolation, and attempt exhaustion.
- [x] Run targeted and full tests, lint, type check, build, diff check, and review the final changes.

## Review

### Changes

- Recovery reclaims `dispatching` rows whose claim is over five minutes old, including legacy rows without a token; each claim gets a new token and stale workers cannot overwrite its result.
- Recovery continues after individual send errors, moves stale ten-attempt claims to `failed`, and marks runs failed when rows error or exhaust attempts.
- Added focused and real local MongoDB overlap tests, plus an Inngest dashboard check to the beta checklist. No new dependency or index is needed.

### Verification

- Targeted recovery tests passed, including the local MongoDB claim race.
- Full local replica-set suite: 30 files, 208 tests passed.
- `pnpm lint`, `pnpm exec tsc --noEmit --incremental false`, `pnpm build`, and `git diff --check` passed.

### Limits

- Operators must check Inngest runs during the pilot; an independent external heartbeat monitor was excluded by request. A completely stopped Inngest integration cannot report its own outage.
- Bounded delivery and historical retry tooling remain finding #9.

# Reliable result-email delivery (finding #9)

## Approved plan

- [x] Confirm the current Resend team rate and deployment limits; set a conservative shared send pace and document the supported draw size and delivery target for beta.
- [x] Replace new draw and retry outbox payloads with a small dispatch reference. Persist the exact winner and non-winner recipient snapshot in bounded records within the draw transaction, and continue accepting already-queued legacy payloads.
- [x] Send bounded, paced recipient batches with durable Inngest checkpoints. Coordinate original and manual runs per recipient, retain stable provider idempotency keys, and prevent late failures from erasing a successful state.
- [x] Save Resend message IDs and handle signed delivery/bounce/failure webhooks with idempotent, ordered updates; document the required webhook secret and endpoint setup.
- [x] Add an admin-only historical-date retry path that uses the committed draw snapshot and cannot select later or unrelated registrations.
- [x] Test provider 429/timeout, database failure, overlapping retries, batch boundaries, legacy events, webhook replay/order, and historical retry. Run targeted and full tests, lint, type check, build, and diff check; review the final changes.

## Scope notes

- Resend's documented default is 10 requests/second per team, but the account's actual limit must be checked before claiming a delivery deadline. Its idempotency keys expire after 24 hours, so ambiguous sends older than that must be surfaced for operator reconciliation instead of blindly resent.
- The new dispatch format must coexist with rows and Inngest events created before deployment; no production data migration is assumed.
- Webhook delivery tracking reports provider outcomes, not guaranteed inbox receipt.

## Review — reliable result-email delivery

### Changes

- Each completed draw now stores a compact dispatch reference and a durable, committed recipient snapshot. Workers process five recipients per checkpoint with a shared one-email-per-second pace, leases, retry limits, and Resend idempotency keys.
- Retry work uses the original committed snapshot, including historical draws; legacy queued events remain supported. Records whose outcome is still unknown after Resend's idempotency window are marked for operator reconciliation and make the recovery job fail visibly.
- Result email message IDs and ordered delivery outcomes are recorded from verified Resend webhooks. Webhook replays repair a failed dashboard-status write, and a later bounce or failure cannot be replaced by an older delivery event.
- Dashboard admins can retry a selected historical draw. The checklist documents the `RESEND_WEBHOOK_SECRET`, webhook endpoint, Atlas indexes, 60-second function duration, and the 100-recipient/10-minute beta target.

### Verification

- Read-only Resend API check using the configured local key reported a 10 requests/second account limit; application pacing remains deliberately capped at one request per second.
- Focused webhook, Inngest, recovery, and real local MongoDB recipient tests — 23 tests passed.
- `TICKET_FARM_TEST_MONGODB_URI='mongodb://127.0.0.1:27187/?replicaSet=ticketfarmtest' pnpm test` — 32 files, 230 tests passed.
- `pnpm lint`, `pnpm exec tsc --noEmit --incremental false`, and `pnpm build` — passed. The build includes `ƒ /api/webhooks/resend`.
- `git diff --check` — passed; final diff reviewed.

### Limits

- Production setup remains required: run the index setup, configure Resend to send signed events to `/api/webhooks/resend`, and set `RESEND_WEBHOOK_SECRET` in the deployment environment.
- Delivery status reflects Resend's provider events. It does not establish that an email was read or reached the recipient's inbox.

## Result-email review follow-up

- [x] Recover live leases after traversal and count distinct recipient outcomes.
- [x] Share localhost URI validation across release checks and integration tests.
- [x] Correct message ordering, carousel cleanup, chart defaults and draw-panel refresh.
- [x] Exercise regression scenarios, run release checks and review the diff.

### Review of the seven findings

- Added durable lease recovery and retry accounting based on recipient states before and after the run. Newer sends supersede older delivery outcomes for both winners and non-winners.
- Shared localhost URI validation across preflight and all five database suites. Fixed carousel subscription cleanup, mobile chart initialization and draw-panel prop synchronization.
- Lint and TypeScript passed. The slashless replica-set URI passed preflight and all 260 tests in 36 suites. The recovery tests used real MongoDB, simulated step replay and a mocked provider.
- Fourteen URI checks passed. A temporary headless Chrome fixture verified client mount, hydration, manual chart selection, carousel effect replay and cleanup, and draw-panel refresh after a mocked draw.
- The release gate stopped at the production audit with 15 advisories (2 critical, 3 high, 9 moderate, 1 low). A separate default build failed when Turbopack could not bind a worker port. The Webpack production build passed.
- Reviewed the final diff and ran `git diff --check`. The existing readiness report and earlier checklist edits were preserved.

# Blank production sign-in — proposed configuration fix review

## Investigation

- [x] Inspect middleware, sign-in, onboarding, organization provisioning and authorization.
- [x] Read public production Clerk environment: force_organization_selection is true.
- [x] Run targeted tests: 3 files, 26 tests passed.

## Proposed implementation — awaiting approval

- [ ] Disable Production Membership required (allow personal accounts).
- [ ] Verify fresh signup → onboarding → org creation → dashboard, then sign-out/sign-in, and recovery for an already affected session.
- [ ] Record the verified setting and result in BETA_DEPLOY_CHECKLIST.md.

## Review

- Configuration-only fix is consistent with existing app guards and provisioning. No application code or production settings changed during review.
- Clerk documents pending sessions as signed out by default; the exact browser blank-screen mechanism has not been reproduced.
- Middleware and org-setup tests cover no-org behavior; onboarding-page tests cover only needs-admin and ok, and mock CreateOrganization. These tests do not verify Clerk session-task behavior.
- Production end-to-end verification remains required. Existing unrelated working-tree changes preserved.

# Durable authentication and organization onboarding — renewed review

## Findings (2026-11-25)

- Production public Clerk environment still reports force_organization_selection=true.
- Installed @clerk/nextjs is 6.39.6. Current Clerk docs describe built-in SignIn/SignUp session-task handling; the setting alone does not establish a blank-screen root cause.
- App onboarding is protected by auth.protect(), so a pending session cannot reach its no-org branch.
- No active org currently always renders CreateOrganization; existing memberships are not offered for selection on that page.
- Targeted middleware, onboarding, org-setup, sign-up and authz tests: 5 files / 35 tests passed. They mock authentication and do not reproduce production session transitions.

## Proposed plan — awaiting approval; supersedes configuration-only plan

- [ ] Reproduce with a controlled account and production-equivalent Clerk configuration. Capture sanitized redirect chain, session status/task keys, active org, browser errors and deployed SDK/redirect settings. Verify whether the failure occurs before creation, after creation but before activation, or during app provisioning.
- [ ] Adopt app-owned organization onboarding: Clerk owns authentication and other required session tasks; the app owns org selection/creation and Mongo readiness. Allow personal accounts in Clerk once this flow has passed staging acceptance. Keep org authorization enforced on the server.
- [ ] Extend existing onboarding to offer existing memberships for selection, with creation available when allowed. Await successful Clerk org activation before proceeding to provisioning. Preserve existing admin-only/idempotent provisioning and member waiting state.
- [ ] Align sign-in/sign-up redirect configuration with supported fallback/force options. Preserve valid protected-route return destinations and send no-org users through onboarding. Use installed-SDK-supported task handling if reproduction exposes a pending-session handling defect; do not globally treat pending sessions as authenticated.
- [ ] Provide visible loading, retry and sign-out recovery for auth/onboarding failures; log sanitized transition/failure details without tokens or personal data.
- [ ] Add focused regression tests for sign-in state routing and onboarding creation/selection. Run real Clerk browser acceptance for fresh signup, returning member without active org, multiple orgs, invited non-admin, stale session, reload, provisioning failure and unauthorized direct route/action access.
- [ ] Roll out the verified setting and code together, verify an already affected session and fresh production signup/sign-in, and document expected settings plus a configuration check in BETA_DEPLOY_CHECKLIST.md.
- [ ] Run relevant checks and review the final diff.

## Review

- Investigation and plan only; no production settings or application code changed. Existing work preserved.
- Blank-screen symptom has not been independently reproduced with an authenticated account. Root cause remains a hypothesis pending browser/session evidence.
- A Clerk-owned required-org flow is also valid, but would require adapting onboarding to that ownership model. App-owned onboarding best matches the existing implementation and platform-admin access without an org.

# Production dependency audit fix

## Plan

- [x] Create an isolated worktree from `main` on `fix/dependency-audit`.
- [x] Upgrade the MongoDB driver and resolve the vulnerable transitive `cross-spawn` version.
- [x] Run the production audit and full release checks against a disposable replica set.
- [x] Review the dependency diff and record the verification results.

## Review

- Upgraded the MongoDB Node.js driver from 7.0.0 to 7.10.0. Updated the transitive cross-spawn resolution from 7.0.6 to 7.1.2 through the existing dependency ranges, with no override.
- The frozen-lockfile install and `git diff --check` passed.
- `pnpm check:release` passed against the disposable MongoDB 8.2.12 replica set at 127.0.0.1:27187 using the CI placeholder environment. Lint, TypeScript, 36 test files and 289 tests with no skips, the production audit, and the Turbopack build passed.
- The production audit reported zero critical or high findings and four moderate findings.
- After this fix merges into main, bring main into the History branch and rerun its release check. The History production index and read-only P0 checks remain operator tasks.
