# AutFlow Studio

Multi-tenant SaaS agency operating system. Multiple independent companies can register, verify their email, log in, and manage their own isolated workspace — clients, projects, tasks, payments, documents, meetings, and more.

## Run & Operate

- `pnpm --filter @workspace/autflow-studio run dev` — run the frontend (port injected by artifact system)
- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from the OpenAPI spec
- `pnpm --filter @workspace/scripts run migrate` — run DB migrations (safe to re-run)
- `pnpm --filter @workspace/scripts run seed` — seed demo data (truncates business data, keeps users)
- Required env: `DATABASE_URL` (managed), `SESSION_SECRET`, `RESEND_API_KEY`

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React + Vite + Tailwind CSS v4 + shadcn/ui + wouter + TanStack Query
- API: Express 5
- DB: PostgreSQL + Drizzle ORM
- Auth: express-session + bcryptjs + connect-pg-simple
- Email: Resend (verification + password reset)
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- Frontend: `artifacts/autflow-studio/src/`
  - Pages: `src/pages/` (login, signup, verify-email, onboarding, dashboard, clients, projects, payments, meetings, documents, tasks, reports, settings, search, calendar)
  - Auth: `src/components/auth-provider.tsx`
  - Layout: `src/components/layout.tsx`
- API: `artifacts/api-server/src/`
  - Routes: `src/routes/` (auth, clients, projects, tasks, payments, documents, meetings, notes, activity, notifications, dashboard, reports, calendar, search, admin, export)
  - Auth middleware: `src/middleware/auth.ts` (`requireAuth`, `requireVerified`, `requireOwner`)
  - Mailer: `src/lib/mailer.ts` (Resend — email verification + password reset)
- DB schema: `lib/db/src/schema/` (14 tables — workspaces, users, clients, projects, deliverables, payments, documents, notes, meetings, tasks, activity, notifications, agency_settings, email_verification_tokens, password_reset_tokens)
- API spec: `lib/api-spec/openapi.yaml`
- Generated hooks: `lib/api-client-react/src/generated/`
- Migrations: `scripts/src/migrate.ts`

## Architecture decisions

- **Workspace isolation**: every business table has a `workspace_id` column. All queries are filtered by the authenticated user's `workspaceId` from the session — cross-tenant access is impossible by design.
- **Circular FK workaround**: `workspaces.owner_id` → `users.id` and `users.workspace_id` → `workspaces.id` create a circular dependency. Drizzle doesn't declare the FK on `users.workspace_id`; it's enforced via raw SQL in the migration instead.
- **Session store**: PostgreSQL (`connect-pg-simple`) so sessions survive server restarts. Requires `SESSION_SECRET`.
- **Email verification**: tokens stored in `email_verification_tokens` table (24-hour expiry). Verified users have `is_email_verified = true`. The `requireVerified` middleware gates all protected routes.
- **Auth flow**: Signup → email verification → onboarding wizard (company info + business type + workspace setup) → dashboard.

## Product

Full agency OS with multi-tenant SaaS foundation:
- **Auth**: register with name + email + password + company name; email verification via Resend; login/logout; forgot/reset password
- **Onboarding**: multi-step wizard after first login — company info, business type, workspace creation
- **Dashboard**: revenue, active clients/projects, recent activity
- **Clients**: full CRUD, search, filtering, client history
- **Projects**: CRUD with deliverables, status/priority tracking
- **Tasks**: linked to clients/projects, priority/deadline tracking
- **Payments**: invoice management, payment status
- **Documents**: per-client document storage
- **Meetings**: scheduling and notes
- **Reports**: analytics and exports
- **Settings**: workspace branding, preferences

## Default admin account

- Email: `admin@autflow.io`
- Password: `admin123`
- Already verified + workspace created

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- The vite dev server proxies `/api` to `localhost:8080` (the api-server port). Do not change the api-server's local port without updating this proxy.
- After re-import or artifact re-registration, call `verifyAndReplaceArtifactToml` (not `createArtifact`) to re-register the artifact — `createArtifact` fails if the directory already exists.
- Port 8080 can be occupied by stale processes: `fuser -k 8080/tcp` then restart api-server workflow.
- `SESSION_SECRET` and `RESEND_API_KEY` are required secrets. `DATABASE_URL` is runtime-managed.
- Migrations are idempotent (safe to re-run). Run them after any schema change.

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
