# Admin Console

## 16 November 2026

An authenticated HTTP follow-up returned 200 for all six Italian admin paths that previously returned 403 in the browser. All six HTTP documents declared English. The original browser observations and their uncertain cause remain recorded. [Delivery receipt](https://github.com/sev7enITA/policywatcher/blob/34b0fc53aa0b6cf30ff27aa14ff71cee8a12b4e6/docs/reports/engine-v6-reconciliation-2026-11-16-delivery.json).

The stable console and private r3 workspace were checked with authentication. Stable returned 40 successful HTTPS responses across the 21 routes with EN/IT parameters, plus the two expected 404s for its private-only engine path. In the hosted Preview the engine workspace displayed coverage, saved runs and evidence reviews in English for both requested languages. The matrix records other access responses and browser timeouts. [Report and evidence tables](https://github.com/sev7enITA/policywatcher/blob/3a94bd7c97d76c829834853c804cc987ea661e50/docs/reports/engine-v6-reconciliation-2026-11-16.md).

Updated 2 November 2026. The public product release is **5.5.0**, with access to the separate experimental **Engine 6.0 Preview**. Engine **6.0.0-preview.1** is integrated into `main` through [PR #37](https://github.com/sev7enITA/policywatcher/pull/37), merge commit [`d2525bf`](https://github.com/sev7enITA/policywatcher/commit/d2525bf). The separate [private Preview](https://staging.policywatcher.online/admin/engine) is online behind administrator authentication: Hostinger Completed / Current at 23:17 Europe/Rome, with 47 live checks passed.

## PolicyWatcher 5.5 and Engine 6.0

The [5.5 release announcement](https://policywatcher.online/press-kit/releases/engine-six-preview-5-5-0) links the private engine workspace, source-contract review, extraction comparison and JSON reports. Homepage, changelog, roadmap, both atlases, newsroom feeds and current EN/IT fact sheets identify product 5.5.0. Engine 6.0 is its experimental engine track, hosted separately with administrator authentication and private results.

The public artifact uses the established scanner. The Engine 6 source distribution on `main` stays restricted to private staging independently of the product number; neither a release label nor a selector enables public policy changes or notifications. Historical package versions and dated receipts below remain unchanged. [Release validation and deployment receipt](https://github.com/sev7enITA/policywatcher/blob/main/docs/reports/policywatcher-5.5.0-publication-2026-11-02.md).

## Stable operations on the main site

| Area | Purpose |
| --- | --- |
| `/admin/cron` | Bounded scan batches, company scope, progress and retrieval diagnostics |
| `/admin/companies` | Configured companies and policy sources |
| `/admin/dataset-quality` | QA findings and recorded decisions |
| `/admin/evidence-quality` | Evidence and citation review with explicit denominators |
| `/admin/source-reliability` | Retrieval outcomes and missing historical metrics |
| `/admin/vps-services` | Renderer and operations-agent status |

Source intake starts with configured records. Public visibility depends on source-backed evidence; adding a URL is not publication approval.

## Private Engine 6 controls

**7 November, main only (not deployed):** the claim-evidence ledger stores each validated claim with its exact spans and verifier verdict. Approving a review in `/admin/engine` marks its claims `approved` with the role label `admin`; an `unsupported` claim cannot be approved. There is no ledger view in the console yet, so triage uses the review detail. The deployed Preview r2 does not contain the ledger. See the [operationalization model](https://github.com/sev7enITA/policywatcher/blob/98c5d5b/docs/architecture/engine-v6-operationalization.md).

The implementation for the separate staging Preview exposes `/admin/engine` for runs, task outcomes, review holds, source contracts, evidence and worker status. Its scan manager permits **Preview** or **Compare extraction**, with at most **50 policies**, observation mode and silent notifications. Stable scans remain on the main site. [Open the private Preview](https://staging.policywatcher.online/admin/engine) with administrator authentication.

1. Authenticate in the separate Preview environment and inspect worker status.
2. Choose Preview or Compare and a bounded policy scope.
3. Submit once. The request key makes a retry idempotent.
4. Inspect queued/running/completed state and per-policy outcomes.
5. Open the frozen comparison and missing-evidence reasons; export the private JSON report if needed.

The hosted worker starts automatically through Node instrumentation when the deployment guard passes. It owns a durable leadership lease and processes one hosted task at a time. Check its heartbeat, implementation identity and oldest queued work. Accepted means queued, not completed. Completed means recorded outcomes exist, not that every source is complete or suitable for publication.

Preview cannot update official policy baselines/history or send notifications. Missing contracts remain holds. Invalid deployment context, lost leadership or a changed implementation identity stop execution. Do not start the legacy CLI worker alongside the hosted worker or infer that a stale lease proves a process has stopped.

The hosted runtime passed 47 live checks and completed a private comparison. Administrator login, the hydrated channel selector and the saved completed comparison report were verified separately in the browser. The report displayed one different result, three unavailable comparisons and 2,089 versus 28,124 characters for Apple. Browser JSON download remains unverified: the export attempt timed out while the Mac was locked and awaits a manually unlocked session. The earlier production-mode and generated-standalone tests remain recorded independently. See [[Engine 6 Preview]] for availability and [[Validation and Release Status]] for candidate-specific evidence. Production credentials must never be copied into reports or review prompts.
