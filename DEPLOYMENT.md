# Deployment Guide

OpsCore supports three deployment paths. All are part of the delivered source.

## Option A — Vercel (production-proven)

The live platform at [opscore-platform.vercel.app](https://opscore-platform.vercel.app/) runs on Vercel with this exact repository configuration (`vercel.json`, API routes, build hooks).

1. Import the backend project into your Vercel account.
2. Set environment variables (see `.env.example` in the delivery package): database URL, session/token secrets, tenant-context keys.
3. Provision PostgreSQL 18 (Neon or self-managed) with PostGIS + pgvector.
4. Apply migrations: `backend/sql/postgres` numbered chain via the included migration runner.
5. Verify: `/api/health` → `200 {"status":"healthy"}`; `/api/verify/release` binds your deployment identity.

## Option B — Docker Self-Hosted

Included: `Dockerfile`s, `docker-compose` stack (app + PostgreSQL 18 + Caddy), and PostgreSQL bootstrap scripts.

```bash
cp backend/.env.example backend/.env   # fill secrets
docker compose up -d                   # app + db + reverse proxy
# apply migrations, then open http://localhost
```

## Option C — Direct Node.js

```bash
# Node 22.x required
npm ci && cd backend && npm ci
export DATABASE_ENGINE=postgres        # or sqlite for local evaluation
export DATABASE_URL="postgresql://user:pass@host:5432/opscore"
node src/server.js                     # health: /api/health
```

## Backup & Recovery

- Scheduled snapshots + **PITR** on Neon (full production data scope gate PASS).
- Paired **Backblaze B2** bundle backup/readback/restore workflow (DR acceptance suite included).
- Restore drills are automated in the delivery CI workflows.

## Upgrade & Re-install

Pull the new source tag → run migration chain → rolling restart → verify `/api/health` and the release-proof endpoint. The delivery package includes the update runbook.
