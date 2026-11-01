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

`/api/admin/engine` and the channel extensions to `/api/admin/cron-status` exist on the development branch. They require administrative authentication and deployment guards; do not assume they are enabled on the stable public service. Request acceptance is HTTP 202 and does not establish run completion. Reports are private and are returned without public caching. See [[Engine 6 Preview]].
