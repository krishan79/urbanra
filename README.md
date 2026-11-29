# URBANRA — Collection 2026 Storefront & Operations Platform

Full-stack Next.js (App Router, TypeScript) + PostgreSQL 16 + Prisma eCommerce & Hybrid Dropshipping platform.

## Local Setup

1. Ensure Node.js (`v22+`), `pnpm`, and PostgreSQL 16 are installed.
2. Start the isolated local PostgreSQL 16 cluster (generates `.env` with fresh cryptographic secrets on first run):
   ```powershell
   powershell -ExecutionPolicy Bypass -File .\scripts\start_db.ps1
   ```
3. Push schema and seed URBANRA Collection 2026 data:
   ```powershell
   pnpm db:generate
   pnpm db:push
   pnpm db:seed
   ```
4. Start the development server:
   ```powershell
   pnpm dev
   ```

## Local Development Seed Accounts (`ALLOW_DEV_SEED=true` only)

- **Owner Admin:** `admin@urbanra.in` / `UrbanraAdmin!2026`
- **Support Agent (Restricted RBAC):** `support@urbanra.in` / `UrbanraSupport!2026`
- **Customer:** `customer@urbanra.in` / `UrbanraDemo!2026`

> Never use development seed credentials or `ALLOW_DEV_SEED=true` in production.

## Verification Scripts

- `pnpm typecheck` — TypeScript strict check
- `pnpm lint` — ESLint
- `pnpm test` — Unit, RBAC/security, and PostgreSQL concurrency tests
- `pnpm scan:secrets` — Static secret scanner across repository files
- `pnpm build` — Production Next.js build verification
