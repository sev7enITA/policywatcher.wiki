# PolicyWatcher documentation

Updated 2 November 2026. The public service remains **5.2.0**. Engine **6.0.0-preview.1** is integrated into `main` through [PR #37](https://github.com/sev7enITA/policywatcher/pull/37), merge commit [`d2525bf`](https://github.com/sev7enITA/policywatcher/commit/d2525bf). The separate [private Preview](https://staging.policywatcher.online/admin/engine) is online behind administrator authentication. Its original 47 hosted checks passed on 1 November; the exact artifact was restored and verified on 2 November after the public content promotion.

## Start here

Latest code follow-up: [PR #39](https://github.com/sev7enITA/policywatcher/pull/39) is integrated into main and corrects table-cell escaping. All six GitHub checks passed, including CodeQL with zero findings. Its corrected candidate passes 1,569 local tests with 14 skipped; offline replay preserves all 12 saved source text hashes. It is separate from the deployed Preview; see [[Engine 6 Preview]] for the initial CI failure and new daily cohort, initialized with zero live observations.

| What you need | Where to go | Current availability |
| --- | --- | --- |
| Use the public service | [PolicyWatcher](https://policywatcher.online) | Stable 5.2.0 |
| Understand the new engine | [[Engine 6 Preview]] | Implementation, architecture and qualification limits |
| Find the new code | [Source on main](https://github.com/sev7enITA/policywatcher/tree/main) | PR #37 integrated; source publication is distinct from hosting |
| Use the private Preview | [Engine 6 admin console](https://staging.policywatcher.online/admin/engine) | Online, administrator authentication required |
| Inspect measured progress | [[Validation and Release Status]] | Candidate-specific tests, live windows and receipts |
| Run and review scans | [[Admin Console]] | Stable on the main site; private Preview/Compare on staging |
| Follow implementation | [[Roadmap]] and [[Release Notes]] | Delivered, locally verified and pending work distinguished |

The public [Engine 6 notebook](https://policywatcher.online/engine-6-preview?lang=it) contains architecture, decision-flow and entity diagrams in Italian and English. The current homepage banner and diary update were published on 2 November at 03:24 Europe/Rome. This content-only update retained the stable runtime and is distinct from the private interactive Preview deployment.

On 2 November the public homepage access banner and bilingual notebook were published through staging and an identical production archive, retaining runtime **5.2.0**. Staging passed 11 required checks plus 22 content checks; production passed 22 content checks and nine internal runtime checks. The independent security test remains external. The same private Preview was restored at 03:28 Europe/Rome: 12 restoration checks passed and full-row digests across 12 observed tables stayed unchanged. The existing report was exported in the browser: its 22,649-byte JSON file equals the saved API response. No new capture or daily window was counted. [Publication and restoration receipt](https://github.com/sev7enITA/policywatcher/blob/main/docs/reports/engine-v6-public-access-rollout-2026-11-02.md).

The hosted Preview passed **47 live checks**, including an actual private Apple comparison, three explicit missing-contract holds and unchanged official-state digests. [Deployment evidence](https://github.com/sev7enITA/policywatcher/blob/main/docs/reports/engine-v6-hosted-deployment-2026-11-01.md). The local checkpoint passed **1,565 tests, with 14 skipped**, and **22 checks against the actual generated standalone server**. Earlier candidate 2 passed **44 HTTP/worker checks**, including a real capture and process-crash recovery. These are separate executions. See [[Validation and Release Status]] for their scope.

## What the product does

PolicyWatcher monitors configured public policy sources, preserves acquisition evidence and presents AI-assisted explanations linked to that evidence. Source coverage is finite and changes over time. A first verified baseline does not establish a historical change. Missing or uncertain evidence remains visible as a limitation.

The 5.x line added the citizen journey, evidence traceability and optional adaptive-acquisition observation. Engine 6 introduces durable tasks, resumable work, source contracts, frozen evidence, separate claim verification and private scan-channel comparisons. The hosted implementation starts its guarded worker automatically beside a dedicated database. Preview and Compare are observation-only, silent and limited to 50 policies per request. See [[Project Overview]] and [[Policy Ingestion Pipeline]].

PolicyWatcher does not provide legal advice, certify organisations or establish compliance. Model-assisted reviews are distinct from executed tests and independent audits.

## Documentation map

- [[Project Overview]]
- [[Engine 6 Preview]]
- [[Validation and Release Status]]
- [[System Architecture]]
- [[Policy Ingestion Pipeline]]
- [[Confidence Methodology]]
- [[Dataset QA]]
- [[Admin Console]]
- [[Deployment Guide]]
- [[VPS Services]]
- [[API Reference]]
- [[Security Model]]
- [[Browser Extension Beta]]
- [[Roadmap]]
- [[Release Notes]]
