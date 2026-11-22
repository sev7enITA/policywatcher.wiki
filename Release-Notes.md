# Release Notes

## Public workflow atlas delivered, 23 November 2026

**Online and verified:** the public site now runs PolicyWatcher **5.6.0**, retaining the stable scanner. The package was cut on 22 November and deployed on 23 November at 00:15 Europe/Rome. [Italian atlas](https://policywatcher.online/research/engine-workflow-20261122/index-it.html), [English atlas](https://policywatcher.online/research/engine-workflow-20261122/index.html), [original interactive Italian atlas](https://policywatcher.online/engine-6-preview/workflow?lang=it). The technical diagrams retain reviewed English labels; the overview and original interactive UI are explicitly Italian.

The cumulative site package reconciles Preview, methodology, Atlas, Feature Atlas, roadmap, changelog/newsroom, feeds, sitemap and llms.txt in EN/IT. Seven Mermaid diagrams, eight SVG views, PNG, 109 source references, 28 gates and the audit receipts are public. The new read-only route uses the existing proxy nonce; global CSP was not weakened.

**Executed after delivery:** 37 production HTTP checks, 53 asset digest comparisons and 1,128 source-file comparisons passed. All ten interactive tabs, keyboard inspection, language links and reload of a selected panel passed in the in-app browser. Nine internal operational checks passed; independent security verification remains external, with aggregate status attention. No pentest is claimed.

**Preview restored first:** exact r3 ZIP SHA256 `e82ff8ff3fe33275e62475054889cdaf97f1a12d7442bb0ca6d42ec30cf99341`, deployment `01a20583-7de2-7247-a7b6-2594e2489595`, completed 00:10. Fourteen authenticated checks passed; 1,090 retained source files match, 14 protected table hashes and three saved reports remain unchanged, zero active tasks, 47 tables / 22 migrations. Publication/notifications remain disabled. The public database retains 35 required application tables plus the pre-existing CorrectionCase table: 36 actual tables and 19 migrations; only verification access logs changed.

**One Hostinger ZIP:** `PolicyWatcher-5.6.0-hostinger-2026-11-22-workflow-audit-atlas-cumulative.zip`, SHA256 `34fff71682d318d4df9a8bec800bcb51ab984080ae8ecf31ad7a97d4cb4ec2bc`, immutable source `31cb963c425be64a308a992a828ac45f43ec2e7b`. Production deployment `01a20587-f898-71da-a5af-3201e785a870` is Completed/Current. Previous public ZIPs are preserved and superseded for this delivery. The small downloadable evidence ZIP is documentation, not the Hostinger app archive.

[Final delivery report and receipts](https://github.com/sev7enITA/policywatcher/tree/144f0d0/docs/reports/workflow-publication-2026-11-23), [[Workflow Atlas Publication]]. The subsequent report commits do not change the deployed archive. PR #84 remains open/unmerged; candidate `3eabf9d` is documented, not deployed. Source completeness, general semantic accuracy and 500 successful full-pipeline completions/day remain unqualified; zero qualification days were added.

**Residual maintenance:** exact historical r3 dependency installation reports four npm advisories (one moderate, three high). They are retained for a separate dependency/security update and new identity/qualification. This public documentation delivery does not remediate them or prove exploitation. The public 5.6 build uses locked Next 16.4.6 and its staging install reported zero npm advisories.

Earlier entries below are dated historical states and do not override this delivery receipt.

## 2 November 2026: PolicyWatcher 5.5.0 with Engine 6.0 Preview

Published at **04:33 Europe/Rome on 2 November** after staging verification. The exact same archive passed 49 production release checks, all 595 sitemap destinations and 30 source-file hash comparisons. The previous private Preview was restored at **04:38**, passed 12 restoration checks, and preserved the full-row hashes of all 12 observed tables. No new live capture or daily window was counted.

The official product release is now 5.5.0. The homepage announcement, changelog, roadmap, Feature Atlas, Site Atlas, newsroom feeds, API metadata and bilingual fact sheets introduce the separate authenticated Engine 6 Preview. It provides private durable scans, source-contract review, extraction comparison and saved JSON reports. The public site retains its established scanner; Engine 6 publication and subscriber notifications remain disabled.

[Release announcement](https://policywatcher.online/press-kit/releases/engine-six-preview-5-5-0) · [Publication receipt](https://github.com/sev7enITA/policywatcher/blob/main/docs/reports/policywatcher-5.5.0-publication-2026-11-02.md)

The earlier 03:24 publication below was a 5.2 content update and is retained as history. It is superseded for the current product identity.

## 2 November 2026: public Preview access and preserved private reports

On 2 November the public homepage access banner and bilingual notebook were published through staging and an identical production archive, retaining runtime **5.2.0**. Staging passed 11 required checks plus 22 content checks; production passed 22 content checks and nine internal runtime checks. The independent security test remains external. The same private Preview was restored at 03:28 Europe/Rome: 12 restoration checks passed and full-row digests across 12 observed tables stayed unchanged. The existing report was exported in the browser: its 22,649-byte JSON file equals the saved API response. No new capture or daily window was counted. [Publication and restoration receipt](https://github.com/sev7enITA/policywatcher/blob/main/docs/reports/engine-v6-public-access-rollout-2026-11-02.md).

The new parser candidate from [PR #39](https://github.com/sev7enITA/policywatcher/pull/39) remains separate from the hosted Preview. Its 1,569-test local result, 14 skipped tests and new zero-window cohort are not attributed to the older hosted artifact.

## 1 November 2026: 6.0.0-preview.1 private Preview online

[PR #37](https://github.com/sev7enITA/policywatcher/pull/37) integrated Engine 6 and the hosted private Preview into `main`, merge commit [`d2525bf`](https://github.com/sev7enITA/policywatcher/commit/d2525bf). At that 1 November checkpoint the public service was **5.2.0**. The separate [private Preview](https://staging.policywatcher.online/admin/engine) reached Hostinger Completed / Current at 23:17 Europe/Rome and passed 47 live checks. Administrator authentication is required.

The actual hosted comparison completed with a direct HTTP 200 Apple capture, 28,124 Preview characters versus 2,089 stable-extractor characters and `confirmation_pending`. Three other sources remained held for missing contracts. No AI analysis, official-state change or notification occurred. [Deployment receipt](https://github.com/sev7enITA/policywatcher/blob/main/docs/reports/engine-v6-hosted-deployment-2026-11-01.md).

The implementation provides an authenticated gateway, a fresh public-data-only catalogue, bounded source contracts, durable tasks and an automatically started worker. Hosted Preview and Compare are observation-only and silent, with at most 50 policies per request. Stable scans remain on the main public service.

Candidate 3 passed **1,565 tests, 14 skipped**, an optimized build and **22 checks on the actual generated standalone server**. The first managed deployment failed before migrations because Hostinger wrapped the Next configuration; the correction accepts only the exact observed transformation without regenerating the integrity manifest. Candidate 2 separately passed **44 HTTP/worker checks**, including real Apple retrieval, same-capture comparison and process-crash recovery. Failures and original receipts remain preserved.

The public notebook revision 03 remains online as a content-only release. The frozen daily cohort still has 12 sources, two accepted dates and a 20.7712-hour minimum span; the hosted smoke corpus does not supply an extra daily observation. Source completeness, multiple-day operation and realistic 500-source capacity remain open. See [[Validation and Release Status]].

## Earlier 1 November checkpoint: channels and public notebook

The earlier local checkpoint recorded 1,469 passing tests, 14 skipped, 14 channel tests and a browser-verified private report/export flow. Notebook revision 03 published the channel design, local verification and two real acquisition dates while preserving public runtime 5.2.0. These historical results remain valid within their original scope and are not a fresh execution of the current candidate.

## 26 October 2026: 5.2.0 Adaptive Acquisition Evidence

Optional shadow observation, immutable replay receipts, source-variant drift checks and the read-only Source Reliability surface. Automatic candidate promotion is not enabled. [Release record](https://github.com/sev7enITA/policywatcher/blob/main/docs/releases/policywatcher-5.2.0-github-release.md).

## 15 October 2026: 5.1.0 Traceable Evidence

Full extracted analysis inputs, replayable request manifests, recurring version occurrences and explicit fragment scope. [Release record](https://github.com/sev7enITA/policywatcher/blob/main/docs/releases/policywatcher-5.1.0-github-release.md).

## 5.0.0: Your Services, Your Choices

Bilingual citizen journey, evidence-linked guidance and local choices. [Release record](https://github.com/sev7enITA/policywatcher/blob/main/docs/releases/policywatcher-5.0.0-github-release.md).

## Historical records

The sections below describe their original releases and test dates. They are not the current web-service version or a fresh store/distribution audit.

## v3.8.3 Beta 3: Store typography correction and release evidence

Beta 3 replaces the Beta 2 store package, keeps the extension-first workflow and closes every CodeQL finding reported against Beta 1.

- Removed every literal em dash from tracked application, extension, test, documentation and marketing text.
- Replaced the store titles with `PolicyWatcher: What changed? BETA` and `PolicyWatcher: Cosa è cambiato? BETA`.
- Added a regression that prevents the prohibited character from returning.
- Replaced incomplete sender-label sanitization and grouped the forwarded-header rejection expression explicitly.
- Removed two template-syntax warnings from source-contract tests.
- Updated Next.js to 16.2.11 after newly published high-severity advisories.
- Added a real API integration test using the repository migrations, temporary SQLite, Prisma and the actual public handler.
- Added a real Chromium smoke test that loads the Manifest V3 service worker and walks disclosure, capture and review states.
- Replaced “store publication in progress” with the truthful “Beta package ready · store submission planned”.
- Started evidence cycle 01 while keeping stable promotion blocked until the limited-tester exit criteria are met.

Verification: 237 tests, extension validation, Chromium smoke, ESLint, TypeScript, production build and a zero-vulnerability npm audit passed. Stable promotion remains blocked for the limited-Beta evidence cycle.

Release and artifacts: https://github.com/sev7enITA/policywatcher/releases/tag/v3.8.3-beta.3

## v3.8.3 Extension-First Evidence / Browser Extension Beta 1

Release 3.8.3 replaces a link-dependent notification form with two truthful paths:

- on desktop, the Browser Evidence Companion Beta can inspect the user-selected or visible notice and nearby DOM links locally after an explicit gesture;
- on mobile or without the extension, plain-text paste identifies only the clues actually present in the copied text and never invents hidden URLs.

### Product highlights

- Objective-based workspace composition with evidence-depth selection and reversible browser-local personalization.
- Staged bulk source onboarding: proposal, official-source review, first private baseline, QA gate and explicit publication decision.
- Privacy-minimized policy inquiries with an administrator review queue and optional operational alert.
- General-purpose organization signatures and policy-category extraction; real companies remain test fixtures, not hard-coded rules.
- Portfolio-wide evidence lookup: notification categories prioritize results without excluding other monitored policies.
- Browser extension landing page with truthful Chrome, Edge and Safari publication status.

### Beta extension boundary

- Manifest V3 with only `activeTab`, `scripting` and `https://www.policywatcher.online/*`.
- No persistent content script, mailbox API, clipboard access, analytics, telemetry, advertising or remote executable code.
- Raw message text, subject, addresses, attachments and fingerprints are not transmitted or stored.
- Direct policy links are cleaned; opaque or tokenized redirect links fail closed.
- A persistent Beta badge and first-use warning explain incomplete-result risk, safe-testing boundaries and that the tool is not legal advice.

### Release artifacts

The GitHub Beta release contains:

- Chrome ZIP;
- Microsoft Edge ZIP;
- Safari Web Extension source ZIP (unsigned; Apple packaging and signing required);
- English Store Submission Pack;
- Hostinger 3.8.3 source deployment ZIP;
- SHA-256 checksums and source-revision manifests.

### Verification

- 232 automated tests passed for the Beta-labelled build.
- Extension validator, ESLint, TypeScript and production build passed.
- `npm audit --audit-level=high` reported zero vulnerabilities.
- Independent desktop/mobile visual evaluation passed.

See [[Browser Extension Beta]] for installation, privacy, review and store-publication details.

## v3.5.1 Audit Operations

Release 3.5.1 consolidates the 3.5 Confidence track into a more operational, auditable platform.

### Highlights

- Admin review logs and access logs.
- Dataset QA issue actions: reviewed, ignored with reason and reopened.
- Public evidence gates across public APIs and UI surfaces.
- Source suspension workflow for uncertain or unavailable records.
- Re-baseline protection for first verified source fetches.
- Policy Signals Board.
- Admin VPS Services monitoring.
- Optional Playwright renderer package.
- Optional VPS Operations Agent package.
- Hostinger-safe DB initialization and inventory scripts.
- Source remediation scripts.
- Source-backed KPI extraction.
- Public KPI matrix withholding for unassessed placeholders.
- Scraper diagnostics per retrieval strategy.
- Renderer SSRF and redirect validation.
- Security and methodology documentation refresh.

### Verification Status

Before public repo alignment, the project was verified with:

```bash
npm test
npm run build
npm audit --audit-level=moderate
```

The latest local verification passed with:

- 87 tests passing;
- successful Next.js production build;
- zero moderate-or-higher npm audit findings.

### Public-Repo Hygiene

The public `main` branch was aligned after publication attention by:

- removing the debug environment endpoint introduced in `ec2f699`;
- pushing the 3.5.1 operational code and documentation alignment;
- generating a Hostinger package that excludes DB files, local env files, test folders and unsafe deployment artifacts.
