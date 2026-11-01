# Engine 6 Preview

Updated 1 November 2026. Stable web service: **5.2.0**. Engine 6: implemented and locally verified; separate hosted Preview is being prepared. Publication of the engineering diary does not deploy the experimental engine.

## What has been implemented

- Durable runs, tasks, attempts, leases and recovery after interruption.
- Frozen acquisition and derived evidence, with content hashes and source context.
- Source contracts covering document identity, scope, language, headings, anchors and terminal content.
- Structural extraction and clause comparison, exact old/new quotations and separate analysis/verification.
- Two-capture change confirmation; unresolved and high-impact cases remain held for review.
- Stable / Preview selection for administrators, with optional comparison of two extractors on the same decoded capture.
- Persistent private comparison reports and JSON export. Reading a report does not repeat retrieval or inference.

## Scan channels

| Channel | Result | Baselines and notifications |
| --- | --- | --- |
| Stable | Existing scanner and evidence gates | May update baseline/history; manual channel sends no notifications |
| Preview | Private observation, tasks and evidence | No official baseline/history updates; no notifications |
| Compare extraction | Preview acquisition with both extractors applied to the same capture | Private differences only |

The comparison is not two independent Internet retrievals and is not a comparison of AI models. Identical text does not establish complete source coverage. Pending, unavailable, not-requested and identical-but-unqualified outcomes remain distinct.

```mermaid
flowchart TD
  A[Authenticated administrator] --> B{Choose channel}
  B -->|Stable| C[Existing scanner and evidence gates]
  B -->|Preview| D[Durable observe run]
  D --> E[Acquire and freeze evidence]
  E --> F[Check source contract and document]
  F --> G[Private result or held review]
  E --> H{Compare extraction requested?}
  H -->|Yes| I[Two extractors on the same capture]
  I --> J[Frozen comparison and JSON report]
```

## What is usable today

The implementation checkpoint is in the [development branch](https://github.com/sev7enITA/policywatcher/tree/codex/engine-v6-local). Local setup and boundaries are documented in the [channel report](https://github.com/sev7enITA/policywatcher/blob/codex/engine-v6-local/docs/reports/engine-v6-channels-2026-11-01.md). The administrator selector currently requires an isolated SQLite workspace; the hosted 6.0 Preview requested by the owner is the next delivery step. Do not point this development setup at the production database or describe a queued run as complete.

The local configuration uses `POLICYWATCHER_ENGINE_CHANNELS=1`, `POLICYWATCHER_ENGINE_V6=1`, `POLICYWATCHER_ENGINE_PUBLICATION=0` and `POLICYWATCHER_ENGINE_NOTIFICATIONS=0`. A separate worker is required. Credentials are configured privately and are never part of documentation or exported reports.

## Qualification still open

Source-by-source completeness, the actual elapsed multi-day window, realistic 500-source capacity and operation on the intended infrastructure remain separate criteria. The current evidence does not establish improved legal interpretation, universal source completeness or production readiness.

See [[Validation and Release Status]], the [source-review runbook](https://github.com/sev7enITA/policywatcher/blob/codex/engine-v6-local/docs/architecture/engine-source-review-runbook.md) and the [major-engine design](https://github.com/sev7enITA/policywatcher/blob/codex/engine-v6-local/docs/architecture/engine-major-design-2026-10-31.md).
