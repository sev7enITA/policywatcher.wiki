# Admin Console

Updated 1 November 2026. Existing operational controls are on the stable service. Engine 6 controls are implemented in the development branch and are being prepared for a separate hosted Preview.

## Stable operations

| Area | Purpose |
| --- | --- |
| `/admin/cron` | Bounded scan batches, company scope, progress and retrieval diagnostics |
| `/admin/companies` | Configured companies and policy sources |
| `/admin/dataset-quality` | QA findings and recorded decisions |
| `/admin/evidence-quality` | Evidence and citation review with explicit denominators |
| `/admin/source-reliability` | Retrieval outcomes and missing historical metrics |
| `/admin/vps-services` | Renderer and operations-agent status |

Source intake starts with configured records. Public visibility depends on source-backed evidence; adding a URL is not publication approval.

## Engine 6 controls

`/admin/engine` exposes runs, task outcomes, review holds, source contracts and evidence. The scan manager adds Stable, Preview and optional same-capture extraction comparison when the isolated-channel guard permits them.

1. Choose the intended channel and a bounded policy scope.
2. Submit once. The request key makes a retry idempotent.
3. Inspect queued/running/completed state and per-policy outcomes.
4. Open the frozen comparison and missing-evidence reasons.
5. Export the private JSON report if needed.

A worker must be active for queued work to progress. Accepted means queued, not completed. Completed means the run reached its recorded outcomes, not that every source was complete or suitable for publication.

Stable can update baseline/history through its existing gates. Preview cannot update official baseline/history or send notifications. Conflicting Stable/Preview runs are rejected. Expired Stable leases do not prove that the old process stopped: verify the process state before recovery.

See [[Engine 6 Preview]] for availability and [[Validation and Release Status]] for executed tests. Production credentials must never be copied into reports or review prompts.
