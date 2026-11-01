# PolicyWatcher documentation

Updated 1 November 2026. Stable web service: **5.2.0**. Engine 6: implemented and locally verified; separate hosted Preview is being prepared. Publication of the engineering diary does not deploy the experimental engine.

## Start here

| What you need | Where to go | Current availability |
| --- | --- | --- |
| Use the public service | [PolicyWatcher](https://policywatcher.online) | Stable 5.2.0 |
| Understand the new engine | [[Engine 6 Preview]] | Architecture, implementation and limits |
| Find the actual new code | [Engine 6 development branch](https://github.com/sev7enITA/policywatcher/tree/codex/engine-v6-local) | Source available; not the production deployment |
| Inspect measured progress | [[Validation and Release Status]] | Tests, live windows and publication receipts |
| Run and review scans | [[Admin Console]] | Stable operations; Preview controls documented separately |
| Operate or deploy | [[Deployment Guide]] | Exact artifact, staging verification, backup and rollback |
| Follow implementation | [[Roadmap]] and [[Release Notes]] | Delivered, local and pending work distinguished |

The public [Engine 6 notebook](https://policywatcher.online/engine-6-preview?lang=it) contains architecture, decision-flow and entity diagrams in Italian and English. It was updated on 1 November at 21:29 Europe/Rome. It is documentation, not an interactive hosted preview.

## What the product does

PolicyWatcher monitors configured public policy sources, preserves acquisition evidence and presents AI-assisted explanations linked to that evidence. Source coverage is finite and changes over time. A first verified baseline does not establish a historical change. Missing or uncertain evidence remains visible as a limitation.

The 5.x line added the citizen journey, evidence traceability and optional adaptive-acquisition observation. Engine 6 introduces durable tasks, resumable work, source contracts, frozen evidence, separate claim verification and private scan-channel comparisons. See [[Project Overview]] for the product surfaces and [[Policy Ingestion Pipeline]] for the distinction between the two paths.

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
