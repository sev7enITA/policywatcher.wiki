# Deployment Guide

PolicyWatcher production deployment currently assumes:

- Hostinger for the Next.js application;
- SQLite database stored outside the extracted application root;
- optional VPS renderer;
- optional VPS operations agent.

## Hostinger Application Package

Use the packaging script:

```bash
bash scripts/package-release.sh
```

The generated Hostinger package excludes:

- database files;
- local `.env` files;
- test files;
- archived deployment packages;
- unsafe deployment quarantine folders.

## Required Hostinger Variables

```bash
GEMINI_API_KEY=
API_SECRET=
SESSION_HMAC_SECRET=
DATABASE_URL=file:/home/USER/domains/policywatcher.online/policywatcher-data/production.db
APP_URL=https://www.policywatcher.online
NEXT_PUBLIC_APP_URL=https://www.policywatcher.online
ADMIN_USER=
ADMIN_PASSWORD=
AUDITOR_USER=
AUDITOR_PASSWORD=
```

Recommended:

```bash
RENDERER_URL=https://render.policywatcher.online
RENDERER_SECRET=
VPS_AGENT_URL=https://ops.policywatcher.online
VPS_AGENT_SECRET=
ADMIN_ALERT_EMAIL=
SMTP_HOST=
SMTP_PORT=
SMTP_USER=
SMTP_PASS=
SMTP_FROM=
```

After each browser store has approved the Beta item, configure only its official URL:

```bash
NEXT_PUBLIC_CHROME_EXTENSION_URL=https://chromewebstore.google.com/...
NEXT_PUBLIC_EDGE_EXTENSION_URL=https://microsoftedge.microsoft.com/addons/...
NEXT_PUBLIC_SAFARI_EXTENSION_URL=https://apps.apple.com/...
```

Until a matching official HTTPS URL is configured, the public extension page deliberately shows “store publication in progress” and does not render a fake install action.

Leave disabled in production:

```bash
ALLOW_DATABASE_SEED_ENDPOINT=
ALLOW_SEEDED_PUBLIC_DATA=
```

## Database Initialization

On Hostinger SSH, Node may not be in the default shell path. Activate the Hostinger Node runtime first when needed.

For production SQLite:

```bash
export DATABASE_URL="file:/home/USER/domains/policywatcher.online/policywatcher-data/production.db"
bash scripts/hostinger-init-db.sh
```

Then initialize the monitored inventory:

```bash
node scripts/hostinger-seed-inventory.mjs
```

Do not run `/api/seed` in production.

## Extension packages

Generate store-upload packages only from committed source:

```bash
npm run extension:validate
npm run extension:package
```

The generated Chrome and Edge archives contain the same reviewed runtime. The Safari archive is source for Apple’s Web Extension packager and is not a signed, directly installable app. Publish compiled ZIPs as GitHub Release assets rather than committing generated archives to the source tree.

## First Production Scan

Use the admin Cron Manager to scan in batches:

- start with a small limit such as `5`;
- inspect strategy evidence;
- remediate suspended sources;
- repeat until verified baselines exist;
- avoid publishing seeded data as public evidence.
