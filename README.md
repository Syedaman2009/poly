# Polymarket Lite (MVP)

Phase 1 goal: a simple prediction market web app (Polymarket-style) with wallet login, markets, trading, portfolio, leaderboard, charts, and automatic market generation.

## Prereqs

- Node.js 20+
- Docker Desktop (for Postgres)

## Quickstart (local)

1. Copy env file:

```bash
copy .env.example .env
```

2. Start Postgres:

```bash
npm run db:up
```

3. Install dependencies:

```bash
npm install
```

4. Start API + Web:

```bash
npm run dev
```

## Apps

- `apps/api`: Express API + WebSocket live updates
- `apps/web`: Next.js UI (Tailwind, charts, wallet connect)

