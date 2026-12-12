# AMS CRM — omnichannel inbox and automation

**One inbox for WhatsApp, Instagram and TikTok, with unified contacts and comment-to-DM automations, built only on official APIs.**

Example of the main use case: a follower comments *"NOW"* on an Instagram post and automatically gets the link by direct message, while the conversation lands in the shared inbox and the contact is created or merged in the CRM.

> [!NOTE]
> AMS CRM is an internal product of AMS Systems and is **not deployed yet**. This repository is a **technical showcase**: it documents the product and its architecture, but it does not contain the source code.

---

## Status

| Phase | Scope | State |
|---|---|---|
| 1. Foundation | Auth, workspaces, dashboard, job queue | ✅ Done |
| 2. CRM | Contacts, search and filters, notes, tags, pipeline stages, duplicates and merge, CSV import/export, members, invitations, audit log | ✅ Done |
| 3. Inbox | Real-time three-column inbox, delivery states, attachments, quick replies, assignment, simulation channel | ✅ Done |
| 4. WhatsApp | Official Cloud API | ✅ Implemented · live test with a Meta number pending |
| 5. Instagram | DMs, comments, public and private replies (Unified Login) | ✅ Implemented · live test pending |
| 6. Automations | Versioned engine, quick builder, visual flow editor, dry-run panel, step-by-step history, safety limits | ✅ Done (tested end to end on the simulation channel) |
| 7. TikTok | Official connection, DMs within the 48 h window, comments | ✅ Implemented · pending TikTok app approval |
| 8. Campaigns & analytics | Funnel reached → replied → leads → won, analytics by channel, team, automation and campaign | ✅ Done |
| 9. Hardening | CSP and security headers, permission tests, measured queries, WCAG AA, Playwright E2E, Dockerfile | ✅ Done · hosting decision pending |

## Architecture

```
            Meta / TikTok webhooks (HMAC-signed)
                          │
┌─────────────────────────▼──────────────────────────┐
│ Next.js 16 (App Router)                             │
│  Route Handlers (API) · Server Components (shell)   │
│  Better Auth · Zod validation · role checks         │
└───────────┬─────────────────────────┬──────────────┘
            │ enqueue                 │ SSE /api/realtime
┌───────────▼───────────┐   ┌─────────▼──────────────┐
│ Worker (Node, tsx)     │   │ Browser                 │
│ durable job queue      │   │ TanStack Query cache    │
│ automations, outbox    │   │ invalidated by events   │
└───────────┬───────────┘   └────────────────────────┘
            │
┌───────────▼─────────────────────────────────────────┐
│ PostgreSQL 17 — Drizzle ORM, versioned migrations    │
│ job queue in Postgres · LISTEN/NOTIFY for realtime   │
└─────────────────────────────────────────────────────┘
```

**Design decisions**

- **Modular monolith plus a separate worker**, not microservices: one codebase, one deploy, background work isolated from requests.
- **Job queue in PostgreSQL** instead of Redis + BullMQ, to keep infrastructure small until volume justifies it.
- **Realtime with SSE + `LISTEN/NOTIFY`**: events carry no sensitive content; the client re-fetches through the authorized API.
- **Zero-setup development**: an embedded PostgreSQL 17 starts from npm, so the project runs with `pnpm install && pnpm db:start && pnpm dev`, without Docker.
- **Simulation channel**: inbox and automations can be tested end to end without real platform accounts.

## Security

- Better Auth (scrypt hashes, revocable DB sessions, httpOnly cookies) and per-workspace roles (`owner`, `admin`, `agent`, `viewer`) checked in every handler.
- Tenant isolation with `workspace_id` on every business table.
- HMAC-verified webhooks with deduplication; channel tokens encrypted at rest; secrets redacted from logs.
- Rate limits per user and per action; audit log for sensitive operations.
- CSV exports neutralize formula injection (OWASP).

## Testing

- **Unit** (Vitest): keyword matching, normalization, deduplication, flow validation, messaging windows, encryption, signatures.
- **Integration** (Vitest + PGlite with the real migrations): webhook → job → automation → CRM.
- **E2E** (Playwright): every run creates its own account and workspace; checks the 9 main screens for errors, WCAG 2.1 A/AA and no horizontal scroll at 375 px.
- **Performance**: query benchmarks on a separate database with realistic volume.

## Tech stack

| Area | Technologies |
|---|---|
| Web | Next.js 16, React 19, TypeScript |
| UI | Tailwind CSS 4, shadcn/ui (Radix), Recharts, React Flow, Motion |
| Data & forms | TanStack Query, Zustand, React Hook Form, Zod |
| Backend | Route Handlers, Node worker, Better Auth, Pino |
| Database | PostgreSQL 17, Drizzle ORM |
| Integrations | WhatsApp Cloud API, Instagram (Meta Graph API), TikTok API for Business |
| Quality | Vitest, PGlite, Playwright, ESLint, strict TypeScript |

## My role

Sole developer: product scope, architecture, data model, integrations research against the official API docs, implementation, testing and documentation.

## Links

- Author: [Gonzalo Chiaradia](https://github.com/Gonzachara) · [LinkedIn](https://www.linkedin.com/in/gonzalochiaradia/)
- Agency: [AMS Systems](https://amssystems.com.ar/)

<sub>© 2026 AMS Systems. All rights reserved.</sub>
