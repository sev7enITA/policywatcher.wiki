# API Reference

Updated 1 November 2026. The stable API inventory is published by [the public manifest](https://policywatcher.online/api/v1/manifest) and [developer documentation](https://policywatcher.online/developers).

## Public APIs

| Route | Method | Purpose |
|-------|--------|---------|
| `/api/companies` | GET | Public company and policy data, evidence gated |
| `/api/changes` | GET | Public policy changes |
| `/api/policies/[id]` | GET | Policy detail and version history |
| `/api/matrix` | GET | Public KPI matrix, withholding unassessed placeholders |
| `/api/leaderboard` | GET | Policy Signals Board data |
| `/api/source-suspensions` | GET | Public source-suspension metadata |
| `/api/report/[policyId]` | GET | Executive PDF report |
| `/api/og/change/[id]` | GET | Open Graph image for share pages |

## Protected Operational APIs

| Route | Method | Auth |
|-------|--------|------|
| `/api/cron/check-all` | POST | Bearer `API_SECRET` |
| `/api/cron/weekly` | POST | Bearer `API_SECRET` |
| `/api/cron/monthly` | POST | Bearer `API_SECRET` |
| `/api/scrape` | POST | Bearer `API_SECRET` |
| `/api/health` | GET | Bearer-protected operational health; unauthenticated requests return 401 |

## Admin APIs

Admin APIs require a valid admin session cookie.

| Route | Purpose |
|-------|---------|
| `/api/admin/auth` | Login/session operations |
| `/api/admin/metrics` | Admin system/database metrics |
| `/api/admin/dataset-quality` | Dataset QA checks and issue actions |
| `/api/admin/access-logs` | Admin access-log inspection/export |
| `/api/admin/vps-services` | Renderer and operations-agent checks |
| `/api/admin/companies` | Company/policy registry operations |
| `/api/admin/policies` | Policy management |

## Error Handling

Newer operational endpoints should avoid exposing raw internal exception strings. Persistent logs, client responses and admin progress output should use sanitized reason tokens and correlation references where possible.


## Engine 6 experimental APIs

`/api/admin/engine` and channel extensions to `/api/admin/cron-status` are integrated into main through PR #37. The hosted implementation requires administrator authentication and a valid staging deployment guard. It allows only Preview or Compare, observation mode, silent notifications and at most 50 policies per request. Stable execution, scheduler entrypoints and unrelated legacy mutations are unavailable in the hosted trial. The stable public API inventory above describes the main 5.2.0 service.

The APIs are available in the [authenticated private Preview](https://staging.policywatcher.online/admin/engine). The hosted runtime passed 47 checks covering private access, denied mutation paths, matching worker identity and an actual comparison. Local production-mode checks additionally verified privacy with the execution opt-in flag missing; that configuration was not removed from the live service. `/api/admin/engine` reports worker heartbeat and implementation identity as well as run state. Request acceptance is HTTP 202 and does not establish completion. Reports are private and returned without public caching. See [[Engine 6 Preview]].
