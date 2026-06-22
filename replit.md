# MenuQR — QR Restaurant SaaS System

A full-stack QR-code restaurant ordering system. Customers scan a table QR code to browse the menu and place orders; kitchen staff see live orders and update statuses; owners manage the menu, tables, analytics, and QR codes.

## Run & Operate

- `pnpm --filter @workspace/api-server run dev` — run the API server (port 8080)
- `pnpm --filter @workspace/restaurant run dev` — run the restaurant frontend (port 18641)
- `pnpm run typecheck` — full typecheck across all packages
- `pnpm run typecheck:libs` — build lib declaration files (required before leaf typechecks)
- `pnpm run build` — typecheck + build all packages
- `pnpm --filter @workspace/api-spec run codegen` — regenerate API hooks and Zod schemas from OpenAPI spec
- `pnpm --filter @workspace/db run push` — push DB schema changes (dev only)
- Required env: `DATABASE_URL`, `SESSION_SECRET`

## Stack

- pnpm workspaces, Node.js 24, TypeScript 5.9
- Frontend: React 19 + Vite + TailwindCSS + Wouter (routing) + TanStack Query
- API: Express 5 with session-based auth
- DB: PostgreSQL + Drizzle ORM
- Validation: Zod (`zod/v4`), `drizzle-zod`
- API codegen: Orval (from OpenAPI spec)
- Build: esbuild (CJS bundle)

## Where things live

- `lib/api-spec/openapi.yaml` — OpenAPI spec (source of truth for API contracts)
- `lib/db/src/schema/` — Drizzle DB schema (orders, tables, menuItems, feedback)
- `lib/api-client-react/src/generated/` — generated React Query hooks (do not edit)
- `lib/api-zod/src/generated/` — generated Zod schemas (do not edit)
- `artifacts/api-server/src/routes/` — Express route handlers
- `artifacts/restaurant/src/pages/` — React page components
- `artifacts/restaurant/src/components/` — Shared UI components

## Architecture decisions

- Session-based auth (express-session) with two roles: `owner` and `kitchen` — no JWT needed for this scale
- Polling-based realtime (3s interval via TanStack Query `refetchInterval`) — simpler than WebSockets for MVP
- In-memory password storage in API server — restarting resets to env var values; intended for single-tenant use
- OpenAPI-first: all API types generated from spec; frontend and backend stay in sync via codegen
- Cookie `secure` is env-conditional: `false` in dev (HTTP), `true` in production (HTTPS)

## Product

- **Customer flow**: Scan QR → browse menu by category → add items to cart with per-item notes → place order → track live status (new → preparing → ready) → leave feedback (1–10 rating)
- **Kitchen flow**: Login → see live order cards grouped by status → mark orders preparing / ready / completed; auto-refreshes every 3s
- **Owner flow**: Login → dashboard (today's stats, orders by hour chart, top items, recent feedback) → manage menu items → manage tables → view/print QR codes per table → change password

## User preferences

_Populate as you build — explicit user instructions worth remembering across sessions._

## Gotchas

- Run `pnpm run typecheck:libs` before running leaf artifact typechecks — the lib packages must emit declarations first
- Changing the `info.title` in `openapi.yaml` breaks generated import paths — do not change it
- DB schema changes: run `pnpm --filter @workspace/db run push` (dev) or apply migrations in production
- The restaurant artifact serves at `/` so it handles all customer-facing routes including `/table/:id`

## Pointers

- See the `pnpm-workspace` skill for workspace structure, TypeScript setup, and package details
