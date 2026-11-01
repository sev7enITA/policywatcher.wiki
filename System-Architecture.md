# System Architecture

Updated 1 November 2026. Stable web service: **5.2.0**. Engine 6: implemented and locally verified; separate hosted Preview is being prepared. Publication of the engineering diary does not deploy the experimental engine.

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

The web application owns its database. SQLite is not opened over a network mount by a remote worker. Hostinger hosts the web runtime; the renderer and operations agent are distinct services with their own request boundaries. Current public schema verification reports 35 application tables and 19 migrations.

## Engine 6 experimental runtime

The engine adds durable tasks, source contracts, artifacts, reviews, cache/origin state and an outbox. A worker runs beside the database owner. `observe` and `publish` state are separate; the hosted Preview must have an independent database and publication/notification flags disabled.

```mermaid
flowchart TD
  Q[Run request with immutable scope] --> T[Durable task queue]
  T --> W[Worker with lease and fencing token]
  W --> E[Acquisition evidence and extraction]
  E --> V[Source checks, comparison and claim validation]
  V --> H[Held review or private observation]
  V --> P{Publication permitted and evidence complete?}
  P -->|Only in qualified publish mode| C[Atomic public change commit]
  C --> O[Separate notification outbox]
```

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

See [[Policy Ingestion Pipeline]], [[Security Model]] and the [source design](https://github.com/sev7enITA/policywatcher/blob/codex/engine-v6-local/docs/architecture/engine-major-design-2026-10-31.md).
