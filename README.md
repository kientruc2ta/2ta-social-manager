# 2TA Social Manager — MVP scaffold

A self-hostable social publishing workspace for Kiến Trúc 2TA.

## Current MVP scope
- Vietnamese dashboard and workspace UI.
- Composer with caption, channel selection and scheduled date.
- Draft / scheduled content list (currently browser demo state).
- Channel connection screen and publishing adapter boundary.
- PostgreSQL data model for accounts, posts and per-channel deliveries.
- Docker deployment scaffold.

## Important: publishing is not live yet
The UI is a working prototype, but social publishing, OAuth, persistent post CRUD, media upload, authentication and the background scheduler must be completed before production use. The API adapter intentionally returns an error rather than falsely reporting success.

## Run locally
1. Install Node.js 22+ and Docker.
2. Copy `.env.example` to `.env` and set a strong `POSTGRES_PASSWORD` in your shell or compose environment.
3. Run `docker compose up -d db`.
4. Run `npm install`.
5. Run `npx prisma generate && npx prisma db push`.
6. Run `npm run dev` and open http://localhost:3000.

## VPS deployment
- Point a subdomain (for example `social.2ta.vn`) to the VPS.
- Install Docker and Docker Compose.
- Configure `.env`, strong database password, `AUTH_SECRET`, HTTPS reverse proxy (Caddy/Nginx), backups and firewall.
- Build and run with `docker compose up -d --build`.
- Do not expose PostgreSQL publicly.

## Production checklist before connecting accounts
1. Add admin authentication and role checks.
2. Persist tokens encrypted at rest; never store plaintext secrets.
3. Implement Meta OAuth callback, state/CSRF validation, token refresh and disconnect.
4. Implement Facebook Page publishing and Instagram Professional publishing with official Meta Graph API.
5. Add a durable scheduler/worker with retries, idempotency and per-channel delivery records.
6. Add media upload to S3-compatible storage and validate file type/size.
7. Add audit logs, monitoring, rate-limit handling and backups.
8. Complete platform app review / permissions required by the accounts.

## Suggested first live integration
Facebook Pages + Instagram Professional accounts through Meta's official OAuth and Graph API. Personal Facebook profiles are not supported for third-party automated publishing. Exact available publishing capabilities depend on platform policies, account type and approved permissions.
