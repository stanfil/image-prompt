# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

### Package Management
- Use `bun` as the package manager (required by this project)
- Install dependencies: `bun install`

### Development
- Start development server: `bun run dev:web` (runs the Next.js app without Stripe webhooks)
- Start all development servers: `bun run dev` (includes Stripe webhooks)
- Build the project: `bun run build`

### Database
- Push database changes: `bun db:push` (from root directory)
- Generate Prisma client: Navigate to `packages/db/` and run `bun db:generate`

### Code Quality
- Run linting: `bun run lint`
- Fix linting issues: `bun run lint:fix`
- Run type checking: `bun run typecheck`
- Format code: `bun run format`
- Fix formatting: `bun run format:fix`

### Testing
This project does not appear to have test scripts configured in the main package.json.

## Architecture Overview

This is a monorepo using Turborepo with the following structure:

### Apps
- `apps/nextjs/` - Main Next.js application with App Router
- `apps/auth-proxy/` - Authentication proxy service

### Packages
- `packages/api/` - tRPC API layer with routers for auth, customers, k8s, Stripe
- `packages/auth/` - Authentication utilities (NextAuth.js + Clerk)
- `packages/db/` - Database layer using Kysely + Prisma for schema management
- `packages/stripe/` - Stripe payment integration
- `packages/ui/` - Shared UI components built with shadcn/ui and Tailwind CSS
- `packages/common/` - Shared utilities, configs, and email templates

### Tooling
- `tooling/eslint-config/` - Shared ESLint configurations
- `tooling/prettier-config/` - Shared Prettier configuration
- `tooling/tailwind-config/` - Shared Tailwind CSS configuration
- `tooling/typescript-config/` - Shared TypeScript configurations

## Key Technologies

- **Framework**: Next.js 14 with App Router
- **Authentication**: Clerk (primary) with NextAuth.js fallback
- **Database**: PostgreSQL with Kysely query builder + Prisma for schema
- **API**: tRPC for end-to-end type safety
- **Payments**: Stripe integration
- **UI**: Tailwind CSS + shadcn/ui components + Framer Motion
- **State**: Zustand for client state, React Query for server state
- **Deployment**: Vercel (configured)

## Project Structure Notes

- The Next.js app uses internationalization with `[lang]` dynamic routing
- Routes are organized by layout: `(auth)`, `(dashboard)`, `(marketing)`, `(docs)`, `(editor)`
- Admin functionality is separated under `/admin` routes
- Environment variables should be placed in `.env.local` at the root
- Database URL must be configured in `POSTGRES_URL` environment variable

## Development Workflow

1. Copy `.env.example` to `.env.local` and configure environment variables
2. Ensure PostgreSQL database is set up and `POSTGRES_URL` is configured
3. Run `bun db:push` to sync database schema
4. Use `bun run dev:web` for local development
5. Always run linting and type checking before committing changes

## Important Notes

- This is a SaaS boilerplate with subscription/billing features
- Uses Clerk for user management (after June 1, 2025)
- Contains both English and multi-language support
- Includes admin dashboard functionality (alpha)
- Uses Turborepo for monorepo management with parallel builds/development