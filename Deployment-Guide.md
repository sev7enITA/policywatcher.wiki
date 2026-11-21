# Deployment Guide

## Remote holds follow-up, 21 November 2026

The 21 November stable diary source and artifact are prepared. The website update is not published. The browser integration points to an obsolete Browser service path and failed to reconnect after reinitialization. No public deployment or hosted private-engine update was attempted. Existing stable and private-r3 release receipts remain historical evidence. [Evidence and limits](https://github.com/sev7enITA/policywatcher/blob/main/docs/reports/engine-v6-remote133-2026-11-21.md).

## Assessment of 120 held scopes and target execution, 16 November 2026

The target-account trial used a pinned, checksummed candidate bundle, an isolated database URL and publication/notifications disabled. It exited with code zero. The old harness Mac label is preserved in the raw report and corrected in execution context. Future reports emit actual runtime fields. Public diary delivery uses the stable 5.5 line with separate exact-r3 restoration receipts. [Evidence and limitations](https://github.com/sev7enITA/policywatcher/blob/main/docs/reports/engine-v6-failed120-2026-11-16.md).

The new diary is published after 12 staging gates, 516 matched source hashes in both stable environments and actual EN/IT browser navigation at 390 and 1,366 pixels. Private r3 passed 14 checks with all three saved reports and 14 evidence table hashes preserved. Only operational EngineOrigin changed among the 48 compared tables. [Delivery receipt](https://github.com/sev7enITA/policywatcher/blob/main/docs/reports/engine-v6-failed120-2026-11-16/delivery.json).

## Google table recovery and live acquisition, 16 November 2026

The public diary update uses stable 5.5.0. Compared with its preceding archive, only the Engine 6 diary page and release-manifest.json differ. The Google extractor candidate is separately qualified. The exact hosted private r3 requires restoration and data-hash checks after stable staging. [Evidence and limits](https://github.com/sev7enITA/policywatcher/blob/main/docs/reports/engine-v6-google-passages-2026-11-16.md).

The diary is published after 12 staging checks, 516 matched source hashes per stable environment and EN/IT browser verification at 390 and 1,366 pixels. Private r3 passed 14 checks with three reports and fourteen evidence-table hashes preserved. Prisma lock/fallback events are retained. [Delivery receipt](https://github.com/sev7enITA/policywatcher/blob/main/docs/reports/engine-v6-google-passages-2026-11-16/delivery.json).

## Evidence control fixes, 16 November 2026

Promotion now requires the bilingual diary navigation check. The Italian route fails when only the English link is present. The same stable ZIP passed staging and production. The separate private r3 instance passed 14 checks after restoration. Its three reports and all 14 monitored evidence tables matched the pre-deployment snapshot. Of 48 database tables, only the operational EngineOrigin digest changed. [Deployment and browser receipts](https://github.com/sev7enITA/policywatcher/blob/main/docs/reports/engine-v6-evidence-fixes-2026-11-16/delivery.json). [Fixes and verification receipts](https://github.com/sev7enITA/policywatcher/blob/main/docs/reports/engine-v6-evidence-fixes-2026-11-16.md).

## 16 November 2026

The stable staging package passed all eleven checks. The same archive then reached production. All 516 inspected source files matched in each stable environment. The restored private r3 passed fourteen checks. Its 14 monitored evidence table hashes matched. Forty-seven of its 48 total table hashes matched. EngineOrigin retained three rows with a different digest. [Delivery receipt](https://github.com/sev7enITA/policywatcher/blob/34b0fc53aa0b6cf30ff27aa14ff71cee8a12b4e6/docs/reports/engine-v6-reconciliation-2026-11-16-delivery.json).

The stable release source produced a complete content archive. The archive comparison covers 1,047 regular files. Three site files and the release manifest differ from the preceding delivery. The 16 November delivery supersedes the previous public diary. [Report and evidence tables](https://github.com/sev7enITA/policywatcher/blob/3a94bd7c97d76c829834853c804cc987ea661e50/docs/reports/engine-v6-reconciliation-2026-11-16.md).

Updated 2 November 2026. The public product release is **5.5.0**, with access to the separate experimental **Engine 6.0 Preview**. Engine **6.0.0-preview.1** is integrated into `main` through [PR #37](https://github.com/sev7enITA/policywatcher/pull/37), merge commit [`d2525bf`](https://github.com/sev7enITA/policywatcher/commit/d2525bf). The separate [private Preview](https://staging.policywatcher.online/admin/engine) is online behind administrator authentication: Hostinger Completed / Current at 23:17 Europe/Rome, with 47 live checks passed.

## PolicyWatcher 5.5 and Engine 6.0

The [5.5 release announcement](https://policywatcher.online/press-kit/releases/engine-six-preview-5-5-0) links the private engine workspace, source-contract review, extraction comparison and JSON reports. Homepage, changelog, roadmap, both atlases, newsroom feeds and current EN/IT fact sheets identify product 5.5.0. Engine 6.0 is its experimental engine track, hosted separately with administrator authentication and private results.

The public artifact uses the established scanner. The Engine 6 source distribution on `main` stays restricted to private staging independently of the product number; neither a release label nor a selector enables public policy changes or notifications. Historical package versions and dated receipts below remain unchanged. [Release validation and deployment receipt](https://github.com/sev7enITA/policywatcher/blob/main/docs/reports/policywatcher-5.5.0-publication-2026-11-02.md).

## Stable-site release sequence

1. Freeze committed source for the stable release and generate an immutable package with `scripts/package-release.sh`.
2. Confirm that databases, private environment files, captures and local artifacts are excluded.
3. Create and verify an online SQLite backup using the database backup API.
4. Upload the stable package to staging and wait for Hostinger **Completed / Current**.
5. Run the staging operational checks and feature-specific browser/HTTP checks.
6. Promote the exact verified SHA-256 with the owner's release authorization.
7. Wait for production **Completed / Current**, then verify runtime, schema, public pages and the actual changed feature.
8. Preserve receipts, hashes and rollback information. If staging hosted the private trial, explicitly restore and verify it after stable-site validation.

See the canonical [staging/promotion runbook](https://github.com/sev7enITA/policywatcher/blob/main/docs/hostinger-staging-promotion.md). **Never promote the 6.0 Preview archive to the main public domain.** Source on `main` is not the version currently deployed on that domain.

**Since main `7347297` (7 November):** a Preview build from main applies migration `20261106120000_engine_claim_ledger` to `preview.db` after the automatic SQLite backup. Expect Database Readiness at 47 tables and 22 SQLite migrations, and encrypted exports labelled `engine-v6-claim-ledger`. Main carries the `private-preview` distribution identity and its preflight refuses production, so stable releases (built from the separate release branch) are unaffected. Rolling back to r2 leaves the additive tables in `preview.db`; that path still needs a drill. [Integration and impact receipt](https://github.com/sev7enITA/policywatcher/blob/codex/claim-ledger-operationalization/docs/reports/engine-v6-claim-ledger-integration-2026-11-07.md).

## Runtime configuration

Use the current committed `.env.example`, never copy historical variable names blindly. Admin and investor sessions use separate `ADMIN_SESSION_HMAC_SECRET` and `INVESTOR_SESSION_HMAC_SECRET`, with `ADMIN_SESSION_VERSION` controlling administrative-session revocation. `API_SECRET` protects operational routes and must remain distinct.

The database is stored outside extracted application files. Trusted proxy identity and explicit application origin must match the deployment. Secrets are configured privately. Do not run a seed endpoint against production or enable public seeded data.

## Hosted Preview boundary and worker

The target is the existing `https://staging.policywatcher.online`, with an independent, allowlist-bootstrapped SQLite database and authenticated access. This is logical separation within the existing hosting account, not separate infrastructure. Public production and its database are not test targets.

The hosted guard requires production mode, the staging deployment target, exact matching staging origins, the canonical dedicated database path, an existing regular file with a single filesystem link, and the explicit hosted/Engine 6/channel flags. Publication and notifications must both be `0`. Missing execution opt-in disables the worker while immutable preview identity keeps the surface private. See the [exact guard and operating runbook](https://github.com/sev7enITA/policywatcher/blob/main/docs/architecture/engine-v6-hosted-preview.md).

Node instrumentation starts the worker automatically beside the database after validation. Builds do not consume queued work. Do not launch the legacy CLI worker for hosted execution. The worker accepts only observation/silent Preview or Compare runs, at most 50 policies per request, with one active task and fenced leadership. No outbox delivery is imported.

Generate the immutable implementation manifest before packaging and check it during managed preflight. HTTP and worker use the same bundled identity even when engine source files are absent from the standalone runtime. Do not regenerate the manifest during a managed build.

## Original private Preview deployment checkpoint

The first Preview upload failed before migrations when Hostinger added a wrapper around `next.config.ts`; the previous staging build was retained. Candidate 3 declares standalone output explicitly and accepts only the observed byte-exact wrapper with an unchanged manifest-verified base. Unknown transformations and linked files fail closed. The second upload reached **Completed / Current at 23:17 Europe/Rome**. Subsequent authenticated hosted verification passed **47 checks**, including a real private run and unchanged official-state digests.

The remediation passed 1,565 automated tests with 14 skipped, an optimized build and 22 checks against the actual generated standalone server with a fresh isolated database. The earlier 44 HTTP/worker checks belong to candidate 2. [Remediation report and receipt](https://github.com/sev7enITA/policywatcher/blob/main/docs/reports/engine-v6-hosted-build-remediation-2026-11-01.md).

The [private Preview](https://staging.policywatcher.online/admin/engine) is online with verified anonymous isolation, authenticated login, matching HTTP/worker identity and a completed private comparison. The deployed archive SHA-256 is `c887cd49959f38ab4137c235349c1f2e5785fed97848a4a42daf4410ef24bf26`, source revision `34c188c0d54ec24d61469ca1683dec8988252c6f`, implementation hash `d9d5dde4f1c8d22c03c80ae200bc3e44734ef6a430c7e7bd037719ee30614e88`. Hostinger deployment: `01a1992e-99e7-712f-bbfc-3bf04cb30890`. [Deployment receipt](https://github.com/sev7enITA/policywatcher/blob/main/docs/reports/engine-v6-hosted-deployment-2026-11-01.md).

A prior initial GET timed out after 30 seconds; the subsequent GET returned the expected 307 in 576 ms. The timeout remains recorded. Only one complete 47-check hosted suite is counted. Browser login, the hydrated selector and the saved comparison report were verified separately, with one different result and three unavailable comparisons. Browser JSON export is still unverified: the attempt timed out while the Mac was locked and requires a manually unlocked session. A working authenticated report API is not a verified file download.

A temporary content-only public diary promotion may use staging. Restore this private Preview and verify its identity and private access afterwards. Public production uses product 5.5.0 with the established scanner.

The historical public notebook revision 03 was a separate content-only release retaining runtime 5.2.0. Its source revision, artifact hash, staging checks and production checks are recorded in [[Validation and Release Status]].

## Rollback

Keep the last known-good staging artifact, configuration and database backup. Pause new experimental assignments before changing worker/runtime identity. Preserve the dedicated preview database, failed attempts, held observations and artifacts outside extracted releases. Additive schema changes and public delivery effects require their own recovery assessment. A backup integrity check is not a completed operational restore drill.
