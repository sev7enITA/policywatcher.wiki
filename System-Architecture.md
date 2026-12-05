# System Architecture

The stable scanner powers the public dashboard and API. Engine 6 uses a separate private runtime. Follow the diagrams below to see where each process runs, which database it owns and how records relate.

[Stable service](#stable-service) · [Engine 6 private runtime](#engine-6-private-runtime) · [Entity relationships](#entity-relationships) · [Runtime contracts in the repository](https://github.com/sev7enITA/policywatcher/blob/main/docs/runtime-boundaries.md)

## Stable service

```mermaid
flowchart LR
  U[Public readers] --> W[Next.js web application]
  A[Authenticated administrators] --> W
  W --> DB[Application-owned SQLite and Prisma]
  W --> S[Configured public sources]
  W --> R[Optional authenticated VPS renderer]
  R --> S
  W --> M[Configured analysis provider]
  DB --> G[Public evidence gates]
  G --> U
```

The web application owns its database. SQLite is not opened over a network mount by a remote worker. Hostinger hosts the web runtime; the renderer and operations agent are distinct services with their own request boundaries. The earlier stable-service schema verification reported 35 application tables and 19 migrations; those counts do not describe the separate Engine 6 preview database.

## Engine 6 private runtime

The source on main adds durable tasks, source contracts, artifacts, reviews, cache/origin state and an outbox. The hosted trial does not deliver that outbox. Node instrumentation starts one leased worker beside a dedicated SQLite database after the staging guard passes. The worker is excluded during build. HTTP and worker use the same immutable implementation identity, including in the generated standalone runtime.

```mermaid
flowchart LR
  U[Administrator] --> S[Stable main site, product 5.5.0 online]
  S --> P[(Production SQLite)]
  U -->|Online, private staging| A[Authenticated staging Preview]
  A --> Q[Preview or Compare, observe and silent, maximum 50]
  Q --> D[(Dedicated preview SQLite)]
  N[Node instrumentation] --> W[One worker with durable leadership]
  W --> D
  W --> E[Source acquisition and frozen artifacts]
  E --> V[Contract, extraction and evidence checks]
  V --> H[Private observation or held review]
  H --> R[Authenticated report and JSON export]
```

The 90-second leadership lease is renewed every ten seconds; claims and commits are fenced by task and worker tokens. Lost leadership or a changed implementation identity stops execution. This is logical isolation within the existing hosting account. Shared resources and managed-process survival still need live operational evidence. Candidate 3 passed 22 checks against the actual generated standalone server. The managed deployment subsequently passed 47 live checks, including a completed private capture/comparison and matching HTTP/worker identity.

## Entity relationships

The following are the core explicit parent-child relationships. Other references in Engine 6 checkpoints and evidence payloads are application-managed and must not be mistaken for database foreign keys.

```mermaid
erDiagram
  Company ||--o{ Policy : owns
  Policy ||--o{ PolicySnapshot : records
  Policy ||--o{ PolicyChange : records
  EngineRun ||--o{ EngineTask : schedules
```

`EngineAttempt`, `EngineArtifact`, `EngineReview`, per-mode `EnginePolicyState`, source contracts and outbox records carry logical references described in the [full entity diagram](https://policywatcher.online/engine-6-preview/entities-en.svg). The diagram is conceptual and its dashed references are explicitly distinguished from foreign keys.

See [[Policy Ingestion Pipeline]], [[Security Model]] and the [source design](https://github.com/sev7enITA/policywatcher/blob/main/docs/architecture/engine-major-design-2026-10-31.md).

## Release checkpoint of 2 November 2026

Updated 2 November 2026. The public product release is **5.5.0**, including access to the separate experimental **Engine 6.0 Preview**. Engine **6.0.0-preview.1** is integrated into `main` through [PR #37](https://github.com/sev7enITA/policywatcher/pull/37), merge commit [`d2525bf`](https://github.com/sev7enITA/policywatcher/commit/d2525bf). The separate [private Preview](https://staging.policywatcher.online/admin/engine) is online behind administrator authentication: Hostinger Completed / Current at 23:17 Europe/Rome, with 47 live checks passed.
