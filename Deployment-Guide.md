# Deployment Guide

Updated 1 November 2026. The public service is 5.2.0. The owner has requested a separate hosted 6.0 Preview; it is not activated merely by publishing source, a tag or the notebook.

## Release sequence

1. Freeze committed source and generate an immutable package with `scripts/package-release.sh`.
2. Confirm that databases, private environment files, captures and local artifacts are excluded.
3. Create and verify an online SQLite backup using the database backup API.
4. Upload to staging and wait for Hostinger **Completed / Current**.
5. Run the staging operational checks and feature-specific browser/HTTP checks.
6. Promote the exact verified SHA-256, with the owner's release authorization.
7. Wait for production **Completed / Current**, then verify runtime, schema, public pages and the actual changed feature.
8. Preserve receipts, hashes and rollback information in the repository.

See the canonical [staging/promotion runbook](https://github.com/sev7enITA/policywatcher/blob/main/docs/hostinger-staging-promotion.md). A passing build is not deployment; a deployed notebook is not an enabled engine.

## Runtime configuration

Use the current committed `.env.example`, never copy historical variable names blindly. Admin and investor sessions use separate `ADMIN_SESSION_HMAC_SECRET` and `INVESTOR_SESSION_HMAC_SECRET`, with `ADMIN_SESSION_VERSION` controlling administrative-session revocation. `API_SECRET` protects operational routes and must remain distinct.

The database is stored outside extracted application files. Trusted proxy identity and explicit application origin must match the deployment. Secrets are configured privately. Do not run a seed endpoint against production or enable public seeded data.

## Hosted Preview boundary

A hosted Preview needs an independent database, a worker beside that database, an explicit preview identity and authenticated access. Source copies must exclude subscribers, private communications, access logs and credentials. Publication and notifications remain disabled. The main production database and stable runtime are not the test target.

The local implementation's database-path and process-identity checks must not be bypassed by setting `NODE_ENV=development` on an Internet-facing development server. A hosted production build requires an explicit, tested deployment guard and worker packaging.

## Current deployment receipt

The 1 November notebook package is content-only: page and manifest changed, schema and runtime remained 5.2.0. Its source revision, artifact hash, staging checks and production checks are listed in [[Validation and Release Status]].

## Rollback

Keep the last known-good artifact and database backup. Stop new experimental assignments before changing worker/runtime identity; preserve attempts and artifacts. Additive schema changes and public delivery effects require their own recovery assessment. A backup integrity check is not a completed operational restore drill.
