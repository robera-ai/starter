# Robera.AI Starter Template

## Project Overview

Robera.AI starter template — a Turborepo + Bun monorepo scaffolding for new projects.

## Commands

- `bun run dev` — Start all apps in development mode
- `bun run build` — Build all apps and packages
- `bun run lint` — Lint all apps and packages
- `bun run typecheck` — Type-check all apps and packages
- `bun run test` — Run tests across all apps and packages
- `bun run format` — Format all files with Prettier
- `bun run format:check` — Check formatting without writing

## Architecture

- **apps/web** — Next.js frontend application (port 3002)
- **apps/api** — Hono API server (port 3001)
- **packages/db** — Drizzle ORM database layer (Neon Postgres)
- **packages/ui** — Shared React UI components

## Code Conventions

- TypeScript strict mode everywhere
- ES modules (`"type": "module"`)
- Zod for runtime validation
- Workspace aliases: `@robera/db`, `@robera/ui`, `@robera/web`, `@robera/api`
- Prettier with Tailwind CSS plugin for formatting

## Commit Format

Use conventional commits:

- `feat:` — New feature
- `fix:` — Bug fix
- `chore:` — Maintenance / tooling
- `docs:` — Documentation
- `refactor:` — Code restructuring
- `test:` — Tests
- `ci:` — CI/CD changes

## Pipeline Channel

1486435055357268139

## Notifications

When done with a task, notify via:

```
openclaw system event --text "..." --mode now
```
