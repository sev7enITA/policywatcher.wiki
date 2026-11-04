# PolicyWatcher documentation

Updated 4 November 2026. The public product release is **5.5.0**, with access to the separate experimental **Engine 6.0 Preview**. Engine **6.0.0-preview.1** is integrated into `main` through [PR #37](https://github.com/sev7enITA/policywatcher/pull/37), merge commit [`d2525bf`](https://github.com/sev7enITA/policywatcher/commit/d2525bf). The separate [private Preview](https://staging.policywatcher.online/admin/engine) is online behind administrator authentication. Its original 47 hosted checks passed on 1 November; the exact artifact was restored and verified on 4 November after temporary validation of the stable diary update.

## 3 November: failed window retained, still 1 valid date

The frozen candidate attempted a second daily window at 21:35 Europe/Rome. **11/12 sources** returned HTTP 200; Meta timed out on both direct transport and HTTP/2 fallback. All 13 attempts are retained. The final campaign assessment rejected the window, so the count remains **1 accepted day of 3**. A zero process exit and 12 processed source rows are not proof of 12 successful captures.

Ten comparable extracted-text hashes match the first window. AWS differs at its update date and section 83; the bounded snapshot comparison remains held, without completeness approval or a published policy-change notice. A third valid date cannot occur before **5 November**, subject to actual 20-hour and 48-hour checks. [Execution and failure receipt](https://github.com/sev7enITA/policywatcher/blob/82b99ef/docs/reports/engine-v6-daily-2026-11-03.md).

## 4 November: diary published and private Preview restored

The [bilingual public diary](https://policywatcher.online/engine-6-preview#validation) was published at **04:27 Europe/Rome on 4 November**, using the immutable stable 5.5 archive verified in staging. All **20 EN/IT page checks** and **30 source hashes** passed in each hosted environment; staging also passed 11 operational checks. The public runtime retained the established scanner, 35 application tables and 19 migrations. Nine internal checks passed; the independent security check remains external, so overall readiness stays `attention`. No pentest is claimed.

The exact private Preview r2 was restored at **04:20 Europe/Rome**, with **12 checks passed and all 12 monitored table hashes unchanged**. Its saved report remains completed, private and observe/silent. No hosted scan or extra accepted date was added. [Immutable publication and restoration receipt](https://github.com/sev7enITA/policywatcher/blob/806e5f6/docs/reports/engine-v6-diary-publication-2026-11-04.md).


## 2 November: first accepted live window

The 2 November live window recovered 12/12 sources in 35.287 seconds. Its [public diary](https://policywatcher.online/engine-6-preview#validation) was published at **22:32 Europe/Rome** from the stable 5.5 line, after staging. The exact private Preview was restored and verified at 22:25, with all 12 monitored table hashes unchanged. Completeness, 48 actual hours and real 500-source capacity remain unqualified. [Publication receipt](https://github.com/sev7enITA/policywatcher/blob/635940f/docs/reports/engine-v6-diary-publication-2026-11-02.md).

## PolicyWatcher 5.5 and Engine 6.0

Published at **04:33 Europe/Rome on 2 November** after staging verification. The exact same archive passed 49 production release checks, all 595 sitemap destinations and 30 source-file hash comparisons. The previous private Preview was restored at **04:38**, passed 12 restoration checks, and preserved the full-row hashes of all 12 observed tables. No new live capture or daily window was counted.

The [5.5 release announcement](https://policywatcher.online/press-kit/releases/engine-six-preview-5-5-0) links the private engine workspace, source-contract review, extraction comparison and JSON reports. Homepage, changelog, roadmap, both atlases, newsroom feeds and current EN/IT fact sheets identify product 5.5.0. Engine 6.0 is its experimental engine track, hosted separately with administrator authentication and private results.

The public artifact uses the established scanner. The Engine 6 source distribution on `main` stays restricted to private staging independently of the product number; neither a release label nor a selector enables public policy changes or notifications. Historical package versions and dated receipts below remain unchanged. [Release validation and deployment receipt](https://github.com/sev7enITA/policywatcher/blob/main/docs/reports/policywatcher-5.5.0-publication-2026-11-02.md).

## Start here

Current frozen parser qualification follow-up: [PR #39](https://github.com/sev7enITA/policywatcher/pull/39) is integrated into main and corrects table-cell escaping. All six GitHub checks passed, including CodeQL with zero findings. Its corrected candidate passes 1,569 local tests with 14 skipped; offline replay preserves all 12 saved source text hashes. It is separate from the deployed Preview; see [[Engine 6 Preview]] for the initial CI failure and new daily cohort. Its first completed window on 2 November at 21:03 Europe/Rome acquired all 12 sources with HTTP 200 in 35.287 seconds: **day 1 of 3**, completeness and 500-source capacity still unqualified. [Dated receipt](https://github.com/sev7enITA/policywatcher/blob/d6e06a4/docs/reports/engine-v6-daily-2026-11-02.md).

| What you need | Where to go | Current availability |
| --- | --- | --- |
| Use the public service | [PolicyWatcher](https://policywatcher.online) | Stable product 5.5.0; separate Engine 6 Preview |
| Understand the new engine | [[Engine 6 Preview]] | Implementation, architecture and qualification limits |
| Find the new code | [Source on main](https://github.com/sev7enITA/policywatcher/tree/main) | PR #37 integrated; source publication is distinct from hosting |
| Use the private Preview | [Engine 6 admin console](https://staging.policywatcher.online/admin/engine) | Online, administrator authentication required |
| Inspect measured progress | [[Validation and Release Status]] | Candidate-specific tests, live windows and receipts |
| Run and review scans | [[Admin Console]] | Stable on the main site; private Preview/Compare on staging |
| Follow implementation | [[Roadmap]] and [[Release Notes]] | Delivered, locally verified and pending work distinguished |

The public [Engine 6 notebook](https://policywatcher.online/engine-6-preview?lang=it) contains architecture, decision-flow and entity diagrams in Italian and English. The earlier homepage banner and diary update were published on 2 November at 03:24 Europe/Rome, before the 5.5 release. This content-only update retained the stable runtime and is distinct from the private interactive Preview deployment.

At the earlier 03:24 Europe/Rome checkpoint on 2 November, the public homepage access banner and bilingual notebook were published through staging and an identical production archive, retaining runtime **5.2.0**. Staging passed 11 required checks plus 22 content checks; production passed 22 content checks and nine internal runtime checks. The independent security test remains external. The same private Preview was restored at 03:28 Europe/Rome: 12 restoration checks passed and full-row digests across 12 observed tables stayed unchanged. The existing report was exported in the browser: its 22,649-byte JSON file equals the saved API response. No new capture or daily window was counted. [Publication and restoration receipt](https://github.com/sev7enITA/policywatcher/blob/main/docs/reports/engine-v6-public-access-rollout-2026-11-02.md).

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
