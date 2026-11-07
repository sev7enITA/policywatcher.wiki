# Roadmap

Updated 7 November 2026. Status is based on executed work, not version-number intent. The claim-evidence ledger is integrated into main (`7347297`) but not deployed; the private Preview still runs r2. The stage model is in the [operationalization model](https://github.com/sev7enITA/policywatcher/blob/98c5d5b/docs/architecture/engine-v6-operationalization.md). Rows below dated 2 November keep their original evidence.

| Workstream | Current state | Next acceptance evidence |
| --- | --- | --- |
| Stable web service | Product 5.5.0 online, established scanner | Continue operational and source-quality checks |
| Engine 6 core and source visibility | Integrated into main at d2525bf; 1,565 tests passed, 14 skipped | Qualified live source outcomes and operational limits |
| Hosted guard and automatic worker | Online; 47 hosted checks passed; identity and actual private run verified | Managed-process survival over multiple days and idle periods |
| Private Preview/Compare controls | Hosted login, hydrated selector and completed saved report verified in browser | Verify JSON download after manual unlock; broaden source qualification |
| Managed build compatibility | First deployment failed safely; second Completed / Current; live invariants passed | Preserve exact-wrapper guard for future provider changes |
| Same-capture extractor comparison | Real Apple responses compared in separate local and hosted executions; reports preserved | Broader source coverage; no completeness inference |
| Source completeness | Review ledger and one bounded hosted smoke contract; unresolved cases held | Adjudicated source contracts and exclusions |
| Daily observation | 2 accepted dates / 12 sources / 20.7712-hour minimum span | At least 3 dates, 20-hour spacing and 48-hour span |
| Realistic capacity | Catalogue probe and separate synthetic 500-record tests | Measured distinct-source workload and infrastructure capacity |
| Managed hosting and storage | Logical isolation implemented in the existing hosting account | Process survival without HTTP traffic, contention and retention observations |
| Claim-evidence ledger | Main 7347297 deployed as private Preview r3 on 7 November: 47/22, 13/13 authenticated checks, prior data preserved; bounded run `6982c663` closed O1; no hosted ledger rows, analysis not reachable in observe mode | Owner decision on a reviewed way to reach analysis on Preview data, then O2 measurements |
| Ledger reviewer workflow | No HTTP route or UI for the ledger; approval records the role label `admin` | Read-only admin ledger view, personal reviewer identity |
| NVIDIA Auto Ontology | Assessed and deferred; no measured comparison | Revisit only for a measured need SQL over the ledger cannot meet |
| Engine 6 public policy publication | Disabled | Explicit release decision after evidence gates |
| Website/Git/wiki alignment | Main source integrated; hosted receipt; wiki reflects live private Preview | Content-only public notebook update, then restore and verify Preview |

## Separate release tracks

The browser extension, Android companion and web application have separate version and distribution histories. An extension Beta number must not be used as the current web version. A store package, submitted build and published store listing are different states. The 6.0 Preview archive is restricted to staging and must not replace the stable main-site runtime.

## Qualification principles

Do not count replay as another day, synthetic records as distinct live sources, or a model review as executed validation. High-impact or doubtful policy changes require review even when a faster engine is available. Missing evidence remains a hold.

See [[Validation and Release Status]] and [[Release Notes]] for dated receipts. The [private Preview](https://staging.policywatcher.online/admin/engine) has verified access, implementation identity and private run completion. Temporary staging use for a public content-only diary update must end with the Preview restored and verified; the stable site is product 5.5.0.
