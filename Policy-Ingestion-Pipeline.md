# Policy Ingestion Pipeline

## 8 November: dedicated free API route verified locally

At the owner's request, **PolicyWatcher O2 Free QA** was created in Google AI Studio and verified as Free tier. No billing setup was performed. A dedicated credential is stored outside Git with owner-only permissions. Two synthetic JSON probes through the installed Google SDK passed: Gemini 3.5 Flash Lite (967 ms, 37 tokens) and Gemini 3.8 Flash (26,232 ms, 176 tokens). Observed daily quotas were 500 and 20 requests respectively; Gemini 4 Argon showed zero free quota and was not called.

This resolves the local API-access prerequisite, not O2 qualification or hosted configuration. Completeness, live semantic accuracy and 500 fully processed policies/day remain open. Hosted r3 and the stable public site were not modified by this setup. [Immutable setup receipt](https://github.com/sev7enITA/policywatcher/blob/8de282d/docs/reports/engine-v6-o2-free-api-2026-11-08.md). The previous diary remains a dated historical receipt.

## 7 November, O2: new assessment evidence, qualification still open

The owner has authorized O2 using existing free access. [PR #55](https://github.com/sev7enITA/policywatcher/pull/55) retains the protocol, reproducible diagnostics and newly obtained Gemini 4 High / GLM-5.3 Max advisory reviews for exact r3 implementation `84085328...`. **120 baseline engine tests and five new observe/silent ledger controls passed.** These are local controls with injected model responses, not live semantic accuracy.

Four of six incomplete synthetic documents still satisfy the boundary contract. Six deliberately false interpretations with exact quotations pass structural validation; the live verifier is unmeasured. An integral linked annex remains outside the acquired parent. GLM's predicted malformed-table text loss was not reproduced; table-span markers and hidden exception text are retained. Failed diagnostic expectations and reviewer disagreements remain visible in the [assessment](https://github.com/sev7enITA/policywatcher/blob/a6ae28a/docs/reports/engine-v6-o2-2026-11-07.md).

Read-only hosted preflight at 20:58 UTC found 113 policies, one contract, zero claim/evidence rows and no configured Gemini API credential or analyst/verifier pair. Publication and notifications remain disabled. **General completeness, semantic accuracy and 500 fully processed policies/day remain unqualified.** The complete capacity run has not started because its prerequisites are unmet; the earlier Mac download trial does not replace it. No paid API, top-up, new engine deployment or production activation was performed for the assessment.

Git evidence is pushed; PR #55 remains open and unmerged. **The bilingual O2 notebook was published and verified at 22:24 Europe/Rome on 7 November**, after staging and restoration of exact private r3. Staging and production each passed 51 content checks and 37 source-hash comparisons; production passed nine internal runtime checks (independent security remains external, not a pentest). Fourteen authenticated restoration checks passed; 46 of 48 table hashes are unchanged, with only admin access logging and worker-origin coordination changing. Three saved private reports remain completed. Stable production remains 5.5.0; Engine 6 publication/notifications remain disabled. [Immutable delivery receipt](https://github.com/sev7enITA/policywatcher/blob/e1e73fa/docs/reports/engine-v6-o2-publication-2026-11-07.md). This publication adds no qualification day or capacity result. Earlier entries below are dated history; statements that O2 had not started or delivery was pending are superseded by this entry.


Updated 1 November 2026. The operational 5.2 scanner and Engine 6 Preview are separate execution paths.

## Stable acquisition

The existing scanner attempts bounded direct retrieval and configured fallbacks, including HTTP/2, authenticated rendering and archive sources where eligible. Strategy diagnostics retain HTTP status, final URL, source provenance and rejection reason. An archive is not a fresh origin observation and does not independently confirm a current change.

Source acceptance checks include public destination validation, document scope and language, bot-wall detection, response bounds, substantive content and extraction continuity. A successful HTTP response or document length alone does not prove completeness. A first verified text becomes a baseline without a fabricated historical change.

## Engine 6 path

```mermaid
flowchart TD
  A[Source contract and immutable run context] --> B[Fresh acquisition and frozen artifact]
  B --> C{Document and scope supported?}
  C -->|No| H[Hold with reasons]
  C -->|Yes| D{Comparable baseline?}
  D -->|No| H
  D -->|Yes| E[Structural comparison]
  E --> F{Candidate change confirmed?}
  F -->|No| H
  F -->|Yes| G[Exact claims and independent verification step]
  G --> I{All evidence complete?}
  I -->|No| H
  I -->|High impact| J[Human review]
  I -->|Supported lower impact| K[Publish only when separately enabled]
```

A candidate requires matching fresh captures in distinct runs separated by at least one hour and no more than seven days. This change-confirmation interval differs from the daily qualification protocol, which requires at least 20 hours between counted daily windows and 48 hours overall.

The hosted Preview implementation records private observations in a separate staging database. Its automatically started worker accepts only observation/silent Preview or Compare runs with at most 50 policies per request. Stable scanning remains on the main public site. The separate hosted runtime is online and passed 47 live checks, including an actual private comparison. Local and hosted executions remain distinct receipts.

Manual comparison applies two extractors to the same decoded capture, freezes the result and never turns an extraction difference into a provider-change alert. Missing source contracts and unresolved structural content remain explicit holds. The conceptual publication branch in the diagram is unavailable in the hosted Preview, where publication and notifications remain disabled.

## Scope and document limitations

Interactive clauses, repeated anchors, document order and reviewed exclusions require specific evidence. PDF conversion is not universal structural recovery or OCR. Identical hashes, model agreement and successful requests cannot replace source-by-source review. See [[Engine 6 Preview]] and [[Validation and Release Status]].
