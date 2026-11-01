# Release Notes

## 1 November 2026: Engine 6 development and public notebook

The public web service remains 5.2.0. Engine 6 is implemented on the [development branch](https://github.com/sev7enITA/policywatcher/tree/codex/engine-v6-local); the separate hosted Preview is being prepared. The notebook revision 03 is online and includes the Stable/Preview channel design, local verification, two real acquisition dates and unresolved qualification limits.

Local evidence: 1,469 tests passed, 14 skipped; 14 channel tests; browser report/export verified. These are bounded execution results, not a completeness or production-accuracy claim. See [[Validation and Release Status]].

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
