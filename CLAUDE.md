# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build & Development Commands

```bash
pnpm dev          # Start dev server with Turbopack
pnpm build        # Production build
pnpm start        # Start production server
```

No test or lint commands are configured.

## Architecture Overview

This is a Next.js 15 dashboard application using the App Router, PostgreSQL database, and NextAuth v5 for authentication.

### Key Directories

- **`/app/lib/`** - Core logic: type definitions (`definitions.ts`), server-side data fetching (`data.ts`), utilities (`utils.ts`)
- **`/app/ui/`** - React components organized by feature (`/dashboard`, `/invoices`, `/customers`)
- **`/app/seed/`** - Database seeding API route

### Data Layer

All data fetching happens server-side in `/app/lib/data.ts` using the `postgres` client with SSL. Key fetch functions:
- `fetchRevenue()`, `fetchLatestInvoices()`, `fetchCardData()` - Dashboard data
- `fetchFilteredInvoices()`, `fetchFilteredCustomers()` - Paginated search
- `fetchInvoiceById()`, `fetchCustomers()` - Form data

### Type Definitions

All TypeScript types for database entities (User, Customer, Invoice, Revenue) are in `/app/lib/definitions.ts`.

### Styling

Tailwind CSS with custom config in `tailwind.config.ts`. Uses `@heroicons/react` for icons and `clsx` for conditional classes.

### Environment Variables

See `.env.example` for required PostgreSQL connection vars (`POSTGRES_*`) and auth config (`AUTH_SECRET`, `AUTH_URL`).

### Path Aliases

`@/*` maps to project root (configured in `tsconfig.json`).
