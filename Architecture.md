# Architecture

## Data flow

Alpha Terminal (React, built in Lovable, synced to GitHub)
|
| 
REST API — two auth mechanisms:
| - X-API-Key header for public pages (Research, Backtest Lab, Screener)
| - Authorization: Bearer <JWT> for per-user pages (Dashboard, Live Bot, Trade History)
v

FastAPI backend (Render, Docker, auto-deploys on push to main)

|
+--> Angel One SmartAPI — live prices (data-only, never places real orders)
|
+--> yfinance — historical OHLCV for backtests, fundamentals (P/E, market cap, sector)
|
+--> Neon Postgres — users, trades, bot_sessions, price_ticks, portfolio_snapshots
|
+--> Per-user BotRunner (via UserBotManager)
- one isolated instance per logged-in user
- own strategy state, own PaperBroker, own portfolio


## Why these choices

- **Neon Postgres, not SQLite** — Render's free tier doesn't persist local files across redeploys; SQLite silently lost all user accounts and trade history on every deploy until this migration.
- **Angel One SmartAPI, not Yahoo Finance** — Yahoo's unofficial API has no SLA and started returning rate-limit errors under regular use. Angel One's market-data endpoints are free and don't require the broker's static-IP requirement (that only applies to order-placement endpoints, which this project never calls).
- **Per-user BotRunner isolation** — each logged-in user gets a fully separate strategy instance, paper broker, and portfolio. Trade-off: each active user's bot polls the price feed independently, so API call volume scales with concurrent users. Fine at current scale; would need a shared price cache before scaling to hundreds of simultaneous users.
- **Decision cadence matches validation** — the live bot only lets its strategy make one BUY/SELL/HOLD decision per symbol per day, in a short window near market close, so the live signal genuinely matches the daily-close granularity the backtest was statistically validated on.

## Deployment

- **Backend:** Render (Docker), auto-deploy on push to `main`
- **Frontend:** Lovable-hosted, built from `alpha-terminal` repo
- **Database:** Neon Postgres (serverless)
- **Keep-alive:** scheduled health-check pings to prevent free-tier cold starts