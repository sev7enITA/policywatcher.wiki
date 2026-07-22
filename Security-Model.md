# Security Model

PolicyWatcher's security model is based on separation of duties, source validation, explicit environment configuration and conservative public data exposure.

## Key Controls

- `API_SECRET` protects cron/scrape operational endpoints.
- `SESSION_HMAC_SECRET` signs admin sessions and must not reuse `API_SECRET`.
- Admin and auditor roles are separated.
- Seed/demo records are blocked from production public APIs.
- Destructive admin actions require server-side confirmation payloads.
- Admin access events are logged.
- Renderer and VPS agent secrets stay server-side.
- Renderer requests validate initial URL, redirects and subresources.
- Source retrieval errors are sanitized before being exposed.

## Browser Extension Beta

The Browser Evidence Companion uses a minimum-permission Manifest V3 boundary:

- `activeTab` grants temporary access only after the user invokes the extension;
- `scripting` runs the packaged scanner in the active tab;
- the only permitted network host is `https://www.policywatcher.online/*`;
- the service worker allowlists structured fields before the request;
- raw page text is discarded inside the page execution context;
- query parameters, fragments and credentials are removed from direct policy URLs;
- opaque redirect and tokenized links are rejected instead of resolved or guessed.

The extension has no inbox API, persistent content script, clipboard permission, browsing-history permission, cookie access, analytics, telemetry, advertising or remotely hosted executable code.

Beta testers are warned not to use confidential, health, financial, employment or authentication communications. Beta status does not weaken the privacy controls or Limited Use commitments.

## External Quality Signals

PolicyWatcher exposes operational quality signals such as:

- GitHub Actions quality gate;
- CodeQL;
- OpenSSF Scorecard;
- OpenSSF Best Practices project `13465`;
- targeted reliability coverage workflow;
- MDN Observatory and SecurityHeaders.com checks where configured.

These are evidence signals, not certifications.

## Debug Endpoint Incident

An unauthenticated environment diagnostic endpoint existed in commit `ec2f699` and was removed from `main` by commit `f453b4a`.

If that commit was deployed to production, rotate:

- `ADMIN_PASSWORD`
- `SESSION_HMAC_SECRET`
- `API_SECRET`

The endpoint did not intentionally expose secret values, but diagnostic environment routes are not acceptable in production.

## WAF and Access-Control Position

PolicyWatcher should not use stealth browser masking or residential proxy rotation to bypass provider access controls. If a provider blocks retrieval, the event should be recorded and the source suspended or manually reviewed.

## Recommended Production Hygiene

- Use high-entropy secrets.
- Store SQLite outside the extracted app root.
- Keep `.env` files out of Git.
- Keep `ALLOW_DATABASE_SEED_ENDPOINT` unset in production.
- Use HTTPS-only public endpoints.
- Keep renderer and agent services behind bearer/HMAC authentication.
- Rotate secrets after any accidental diagnostic exposure.
