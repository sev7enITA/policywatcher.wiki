# Admin Console

Updated 1 November 2026. The public service remains **5.2.0**. Engine **6.0.0-preview.1** is integrated into `main` through [PR #37](https://github.com/sev7enITA/policywatcher/pull/37), merge commit [`d2525bf`](https://github.com/sev7enITA/policywatcher/commit/d2525bf). The separate [private Preview](https://staging.policywatcher.online/admin/engine) is online behind administrator authentication: Hostinger Completed / Current at 23:17 Europe/Rome, with 47 live checks passed.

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

The implementation for the separate staging Preview exposes `/admin/engine` for runs, task outcomes, review holds, source contracts, evidence and worker status. Its scan manager permits **Preview** or **Compare extraction**, with at most **50 policies**, observation mode and silent notifications. Stable scans remain on the main site. [Open the private Preview](https://staging.policywatcher.online/admin/engine) with administrator authentication.

1. Authenticate in the separate Preview environment and inspect worker status.
2. Choose Preview or Compare and a bounded policy scope.
3. Submit once. The request key makes a retry idempotent.
4. Inspect queued/running/completed state and per-policy outcomes.
5. Open the frozen comparison and missing-evidence reasons; export the private JSON report if needed.

The hosted worker starts automatically through Node instrumentation when the deployment guard passes. It owns a durable leadership lease and processes one hosted task at a time. Check its heartbeat, implementation identity and oldest queued work. Accepted means queued, not completed. Completed means recorded outcomes exist, not that every source is complete or suitable for publication.

Preview cannot update official policy baselines/history or send notifications. Missing contracts remain holds. Invalid deployment context, lost leadership or a changed implementation identity stop execution. Do not start the legacy CLI worker alongside the hosted worker or infer that a stale lease proves a process has stopped.

The hosted runtime passed 47 live checks and completed a private comparison. Administrator login, the hydrated channel selector and the saved completed comparison report were verified separately in the browser. The report displayed one different result, three unavailable comparisons and 2,089 versus 28,124 characters for Apple. Browser JSON download remains unverified: the export attempt timed out while the Mac was locked and awaits a manually unlocked session. The earlier production-mode and generated-standalone tests remain recorded independently. See [[Engine 6 Preview]] for availability and [[Validation and Release Status]] for candidate-specific evidence. Production credentials must never be copied into reports or review prompts.
