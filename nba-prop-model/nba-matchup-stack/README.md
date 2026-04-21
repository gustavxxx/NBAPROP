# NBA Matchup Stack

A deployable NBA matchup and prop projection starter with Redis caching, Postgres storage, and backtesting.

## What it now includes
- Frontend served from the backend
- Redis cache for external and normalized responses
- Postgres storage for saved projections
- Scheduled ingestion jobs using node-cron
- Projection settlement workflow with actual results
- Backtest summary endpoint and dashboard panel
- Live API mode with BALLDONTLIE and The Odds API
- Mock fallback mode when provider keys are missing

## Services
- Node/Express app
- Redis
- Postgres

## Quick start

### 1. Configure env
```bash
cd backend
cp .env.example .env
```

### 2. Start infrastructure
```bash
docker compose up -d
npm install
npm run dev
```

### 3. Open app
```text
http://localhost:8787/
```

## Postgres features
The backend now creates the `projections` table automatically on startup.
Stored fields include:
- player id and player name
- market
- line and odds
- projection and sigma
- model probability and implied probability
- edge
- driver values like recent5 and recent10
- settlement result and hit flag

## New API routes
- `POST /api/projections` — save a projection snapshot
- `GET /api/projections?limit=20` — fetch recent saved projections
- `POST /api/projections/:id/settle` — mark actual result and grade the bet
- `GET /api/backtest/summary` — aggregate tracked, settled, wins, losses, hit rate, and average edge

## Working backtest flow
1. Bootstrap app
2. Run projection
3. Save projection to Postgres
4. Enter actual stat result later
5. Settle the projection
6. Refresh backtest summary

## Deployment
Recommended deployment:
- Node app on Render/Railway/Fly.io
- Managed Redis such as Upstash Redis
- Managed Postgres such as Neon, Supabase Postgres, Railway Postgres, or Render Postgres

## Remaining production work
This is now a functioning deployable model stack, but a true production-grade betting tool would still benefit from:
- auth and user accounts
- scheduled ingestion jobs
- persistent odds snapshots by timestamp
- more advanced market normalization
- richer backtest analytics by market, player, team, and edge bucket

## Scheduler
The app now refreshes core feeds on a schedule using node-cron. Disable it with `SCHEDULER_ENABLED=false` if you want manual-only mode.
