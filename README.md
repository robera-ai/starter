# Project Name

Robera.AI starter monorepo template powered by Turborepo and Bun.

## Getting Started

```bash
# Clone the repository
git clone <repo-url>
cd starter

# Install dependencies
bun install

# Copy environment variables
cp .env.example .env

# Start development
bun run dev
```

## Scripts

| Command              | Description                          |
| -------------------- | ------------------------------------ |
| `bun run dev`        | Start all apps in development mode   |
| `bun run build`      | Build all apps and packages          |
| `bun run lint`       | Lint all apps and packages           |
| `bun run typecheck`  | Type-check all apps and packages     |
| `bun run test`       | Run tests across the monorepo       |
| `bun run format`     | Format all files with Prettier       |
| `bun run format:check` | Check formatting without writing  |

## Project Structure

```
starter/
├── apps/
│   ├── web/          # Next.js frontend (port 3002)
│   └── api/          # Hono API server (port 3001)
├── packages/
│   ├── db/           # Drizzle ORM + Neon Postgres
│   └── ui/           # Shared React components
├── turbo.json        # Turborepo pipeline config
├── tsconfig.base.json # Shared TypeScript config
└── package.json      # Root workspace config
```

## Deployment

- **Web (Next.js)** — Deploy to Vercel
- **API (Hono)** — Deploy to Railway

Set the required environment variables in each platform's dashboard. See `.env.example` for the full list.
