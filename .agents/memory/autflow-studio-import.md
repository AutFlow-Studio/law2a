---
name: AutFlow Studio import setup
description: How AutFlow Studio was set up in this workspace, layout, and re-registration gotchas.
---

## Workspace layout

- Frontend: `artifacts/autflow-studio/` — React + Vite, previewPath "/"
- API: `artifacts/api-server/` — Express 5, port 8080, previewPath "/api"
- DB schema: `lib/db/src/schema/` (14 tables + drizzle-zod + pg)
- API hooks: `lib/api-client-react/src/generated/`
- OpenAPI spec: `lib/api-spec/openapi.yaml`
- Scripts: `scripts/src/migrate.ts`, `scripts/src/seed.ts`

## Managed workflows

- `artifacts/autflow-studio: web` — Vite dev server
- `artifacts/api-server: API Server` — Express + esbuild

## Default admin

- Email: admin@autflow.io  
- Password: admin123  
- Already verified, workspace created by migrate.ts

## Re-registration gotcha

After importing source files into a fresh workspace, `createArtifact` fails because `artifacts/autflow-studio/` already exists. Fix: call `verifyAndReplaceArtifactToml({ tempFilePath: <same as artifactTomlPath>, artifactTomlPath })` — this re-registers without needing a clean slug.

**Why:** `createArtifact` requires a fresh slug; it errors on existing directories. `verifyAndReplaceArtifactToml` validates and re-registers an existing artifact.toml in-place.

## Vite proxy

The Vite dev server proxies `/api` to `localhost:8080`. The API server must stay on port 8080 (set in `artifacts/api-server/.replit-artifact/artifact.toml`). Do not change this port without updating vite.config.ts.

## Required secrets

- `SESSION_SECRET` — express-session signing key
- `RESEND_API_KEY` — Resend email API key
- `DATABASE_URL` — runtime-managed, do not set manually
