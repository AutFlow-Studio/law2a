---
name: AutFlow Studio SaaS architecture
description: Multi-tenant design decisions, auth flow, workspace isolation, and circular FK workaround for AutFlow Studio.
---

## Multi-tenant isolation

Every business table (clients, projects, tasks, payments, documents, meetings, notes, activity, notifications, agency_settings) has a `workspace_id` column. All queries in route handlers filter by `req.session.workspaceId`. The middleware sets this from the session on every authenticated request — cross-tenant access is impossible by design.

## Auth flow

Signup → email verification (Resend, 24h token) → onboarding wizard (company info + business type + workspace setup) → dashboard.

Middleware stack (in `src/middleware/auth.ts`):
- `requireAuth` — checks `req.session.userId`
- `requireVerified` — additionally checks `req.session.isEmailVerified`
- `requireOwner` — additionally checks `req.session.role === "owner"`

## Circular FK workaround

`workspaces.owner_id → users.id` and `users.workspace_id → workspaces.id` create a circular dependency. Drizzle schema doesn't declare the FK on `users.workspace_id`; it's enforced via raw SQL `ALTER TABLE` in `scripts/src/migrate.ts` instead. This is intentional — don't add a Drizzle `.references()` on `users.workspaceId`.

**Why:** Drizzle can't express circular FKs between tables in the same schema file. The migration script adds the constraint after both tables exist.

**How to apply:** If you need to add a new table that references both users and workspaces, declare one FK in Drizzle and add the other via raw SQL in migrate.ts.

## Session store

PostgreSQL via `connect-pg-simple`. Sessions survive server restarts. Requires `SESSION_SECRET` env var. Session table is created automatically by the store on first connect.

## Email

Resend API (`RESEND_API_KEY`). Templates in `artifacts/api-server/src/lib/mailer.ts`:
- `sendVerificationEmail` — signup verification (24h token)
- `sendPasswordResetEmail` — password reset (1h token)

The app URL for email links is determined by `APP_URL` env var, falling back to `REPLIT_DEV_DOMAIN`.
