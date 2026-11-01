# Policy Ingestion Pipeline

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
