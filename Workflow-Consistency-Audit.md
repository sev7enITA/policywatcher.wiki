# Workflow Consistency Audit

## Public workflow atlas delivered, 23 November 2026

**Online and verified:** the public site now runs PolicyWatcher **5.6.0**, retaining the stable scanner. The package was cut on 22 November and deployed on 23 November at 00:15 Europe/Rome. [Italian atlas](https://policywatcher.online/research/engine-workflow-20261122/index-it.html), [English atlas](https://policywatcher.online/research/engine-workflow-20261122/index.html), [original interactive Italian atlas](https://policywatcher.online/engine-6-preview/workflow?lang=it). The technical diagrams retain reviewed English labels; the overview and original interactive UI are explicitly Italian.

The cumulative site package reconciles Preview, methodology, Atlas, Feature Atlas, roadmap, changelog/newsroom, feeds, sitemap and llms.txt in EN/IT. Seven Mermaid diagrams, eight SVG views, PNG, 109 source references, 28 gates and the audit receipts are public. The new read-only route uses the existing proxy nonce; global CSP was not weakened.

**Executed after delivery:** 37 production HTTP checks, 53 asset digest comparisons and 1,128 source-file comparisons passed. All ten interactive tabs, keyboard inspection, language links and reload of a selected panel passed in the in-app browser. Nine internal operational checks passed; independent security verification remains external, with aggregate status attention. No pentest is claimed.

**Preview restored first:** exact r3 ZIP SHA256 `e82ff8ff3fe33275e62475054889cdaf97f1a12d7442bb0ca6d42ec30cf99341`, deployment `01a20583-7de2-7247-a7b6-2594e2489595`, completed 00:10. Fourteen authenticated checks passed; 1,090 retained source files match, 14 protected table hashes and three saved reports remain unchanged, zero active tasks, 47 tables / 22 migrations. Publication/notifications remain disabled. The public database retains 35 required application tables plus the pre-existing CorrectionCase table: 36 actual tables and 19 migrations; only verification access logs changed.

**One Hostinger ZIP:** `PolicyWatcher-5.6.0-hostinger-2026-11-22-workflow-audit-atlas-cumulative.zip`, SHA256 `34fff71682d318d4df9a8bec800bcb51ab984080ae8ecf31ad7a97d4cb4ec2bc`, immutable source `31cb963c425be64a308a992a828ac45f43ec2e7b`. Production deployment `01a20587-f898-71da-a5af-3201e785a870` is Completed/Current. Previous public ZIPs are preserved and superseded for this delivery. The small downloadable evidence ZIP is documentation, not the Hostinger app archive.

[Final delivery report and receipts](https://github.com/sev7enITA/policywatcher/tree/144f0d0/docs/reports/workflow-publication-2026-11-23), [[Workflow Atlas Publication]]. The subsequent report commits do not change the deployed archive. PR #84 remains open/unmerged; candidate `3eabf9d` is documented, not deployed. Source completeness, general semantic accuracy and 500 successful full-pipeline completions/day remain unqualified; zero qualification days were added.

**Residual maintenance:** exact historical r3 dependency installation reports four npm advisories (one moderate, three high). They are retained for a separate dependency/security update and new identity/qualification. This public documentation delivery does not remediate them or prove exploitation. The public 5.6 build uses locked Next 16.4.6 and its staging install reported zero npm advisories.

Earlier entries below are dated historical states and do not override this delivery receipt.

## Reviewed candidate and evidence

Code checkpoint `3eabf9d8b420efb13debfcd8b6e378e81a2c4c61`, documentation commit `caffc1a`, cumulative [PR #84](https://github.com/sev7enITA/policywatcher/pull/84), open and unmerged. This is a source/controlled offline audit, not a deployed-runtime audit.

Three separate agents examined workflow control, evidence/admin consistency and diagram/source mapping. Two agents reran the corrected paths and reported no additional demonstrated P0/P1/P2 within that scope. Free external model responses were challenged against the code rather than accepted by vote.

## Corrected discrepancies

| Priority | Reproduced issue | Correction |
|---|---|---|
| P1 | A changed HTML base could keep text/link counts unchanged while sending a child URL elsewhere. | Resolve from the active original document and actual final URL; inert templates ignored, invalid/ambiguous/credentialed bases held without child requests. |
| P2 | Thrown transport errors could lose HTTP and integrity proof. | Persist only bounded, validated status/proof fields; never arbitrary exception properties. |
| P2 | Retained-byte limits did not prevent additional attachment requests. | Reserve decoded budget before each fetch, share it across root fallbacks and stop when exhausted. Small successes refund unused reservation; errors retain it conservatively. |
| P2 | Rebaseline requests used a weaker evidence gate. | Align UI/server publication requirements; the request remains preparatory and needs two fresh captures. |
| P2 | Terminal checkpoint evidence could be shown without consistent source/date/HTTP. | Explicit effective-observation DTO shared by API/UI; original payload remains immutable. |

## Reproducible verification

- 1,865 full-suite tests passed offline with TCP/IP denied, 14 skipped.
- Five temporary mutations each caused the intended regression test to fail; original sources/fingerprints restored.
- Independent focused reruns: 274 tests; another reviewer ran 47 controls plus seven final API tests. Counts overlap and are not policy coverage.
- Full isolated build, critical TypeScript, lint and generated profile checks passed. Publication/notifications disabled; no real-policy database used.
- All six GitHub checks passed on code checkpoint `3eabf9d` and final documentation head `caffc1a81d33b02360ddc4434e64956997b9275b`: CodeQL analysis/status, lint/build/dataset assurance, PostgreSQL schema/runtime portability, Sonar and critical coverage. The PR remains open and unmerged.
- Atlas: ten panels, seven Mermaid diagrams plus overview, eight SVG views, 109 source references, 28 gates, 16 selected Prisma-declared FK edges checked. Browser interaction, keyboard nodes and 390 px mobile passed with no page-wide overflow/external resources. Regeneration produced identical bytes.
- Four actual free cloud generations (Nemotron 3 Ultra / Particle-1), verified cost 0 USD. Initial capped replies and local Qwen's partial reply retained. Focused cloud replies completed; unsupported findings were rejected. No Gemini/GLM 5.3 MAX review is claimed here.

[Detailed report and receipts](https://github.com/sev7enITA/policywatcher/tree/caffc1a/docs/reports/workflow-consistency-2026-11-22), [model adjudication](https://github.com/sev7enITA/policywatcher/blob/caffc1a/docs/reports/workflow-consistency-2026-11-22/model-adjudication.md), [diagram specification](https://github.com/sev7enITA/policywatcher/blob/caffc1a/docs/architecture/engine-workflow-atlas/workflow.md).

## Diagrams and interactive atlas

[Download the complete atlas directory](https://github.com/sev7enITA/policywatcher/tree/caffc1a/docs/architecture/engine-workflow-atlas) and open `index.html` offline. SVG/PNG/Mermaid downloads accompany interactive tabs, nodes, scenarios and zoom. No operational action can be triggered. GitHub previews source; it does not run the interactive HTML.

![Workflow overview](https://raw.githubusercontent.com/sev7enITA/policywatcher/caffc1a/docs/architecture/engine-workflow-atlas/overview.png)

The complete diagrams separate task state, review/rebaseline, outbox, transaction boundaries, Prisma-declared FK and scalar/JSON application references. ER views are selective; they do not certify the live database schema. All source links pin the reviewed code checkpoint.

## Explicit boundaries

Matching inventories alone do not authorize publication. Attachment-bearing policies remain private observation even when matching, until attachment-only semantics/events are qualified. Reference origin/independence remain reviewer-attested, not publisher cryptographic authenticity. Clause/row units are structural, not proof of legal-semantic recall.

A completed task can be held or waiting for confirmation. Process flags are not a new immediate global database kill switch. Canonical projection is optional under dual-write; notification outbox is optional. SMTP is at-least-once and delivered task status does not prove inbox receipt. Child 429/503 backoff, total wire/memory usage and operational clock/recovery behaviour still need separate qualification.

No hosting operation, live capture or qualification day was added. The public 5.6 ZIP remains unchanged and separate. No deployment/merge is implied by Git or wiki availability. Independent source completeness, unloaded/non-text content, general semantic accuracy and 500 successful full-pipeline policies/day remain unqualified. The new implementation identity cannot inherit observations of frozen `050af19` or hosted Preview r3.
