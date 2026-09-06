# Bugs Fixed

Real production issues found and resolved during development — kept here because a portfolio that only shows the finished result hides the actual engineering work.

## Data & infrastructure

- **SQLite → Neon Postgres migration** — Render's free tier doesn't persist local files across redeploys; every deploy was silently wiping user accounts and trade history.
- **Yahoo Finance → Angel One SmartAPI migration** — Yahoo's unofficial API has no SLA and started failing with rate-limit/auth errors under regular use. Migrated all live-price paths (Live Bot, Research, Screener) to Angel One's free market-data API.
- **Angel One response-shape inconsistency** — some endpoints return success under a `"status"` key, others under `"success"` — a single assumption caused silent failures until both were checked.
- **Angel One auto-relogin gap** — an expired session token came back as a normal-shaped `success: False` response, not an exception, so retry-on-exception logic never triggered for the single most common failure mode (Angel force-logs-out sessions daily).
- **Duplicate-relogin race condition** — two concurrent requests hitting an expired token simultaneously both independently reset the session, with the second silently clobbering the first's fresh login. Fixed with a compare-and-swap guard.
- **`getCandleData` rate limit crash** — a raw non-JSON "Access denied" response crashed the underlying SmartAPI library on its own separate rate limit. Fixed with retry-with-backoff.

## Correctness

- **Fixed 1-share position sizing** — the original engine traded a flat 1 share per signal regardless of capital, making returns on low-priced stocks meaningless against total capital. Fixed to size every trade as a percentage of current cash (10%), matching what was actually statistically validated.
- **Live bot's RSI computed on the wrong timeframe** — the validated backtest computed RSI(14) on 5 years of *daily* closes. The live bot's tick loop called the strategy on every price tick (as often as every 60 seconds), so RSI(14) live was actually a **14-minute** indicator, not 14-day — the same formula, a completely different and never-validated timeframe. This fully explained rapid buy/sell whipsaws that didn't match the backtest's expected ~5-trades-per-stock-per-year pace. Fixed by restricting live decisions to a short window near market close, once per symbol per day.
- **Real trading costs missing from live paper broker** — brokerage, STT, GST, and stamp duty were modeled in the backtest engine but never applied to live paper trades, silently overstating live returns versus the validated numbers.
- **Portfolio state reset on every restart** — stopping and restarting the bot silently wiped cash and positions back to a fresh starting balance instead of resuming the ongoing paper-trading track record. Fixed by replaying trade history on startup.
- **Total Return baseline bug** — the "since inception" baseline was recalculated fresh on every restart instead of using the true first-ever session's starting capital, creating a bogus "instant profit" appearance after every restart.
- **Screener page rendering the wrong data** — a copy-paste bug had the "Live Watchlist" panel checking one query's loading state but rendering a different query's data.
- **Symbols field resetting to a stale 5-stock default** on every restart instead of the validated 43-stock watchlist.
- **TATAMOTORS delisting** — not a bug: Tata Motors genuinely demerged in October 2025 into a new symbol (TMPV) and a separate commercial-vehicles entity. The live feed correctly couldn't find the old symbol; the hardcoded watchlist was updated to the new one.

## Resilience

- **Crash cascading into a second, unhandled crash** — a dropped database connection during a routine snapshot write cascaded into a secondary crash inside the crash-handler itself, leaving the session stuck showing "running" in the database forever even though the process had died. Fixed with proper rollback and a crash-handler that retries with a fresh database session.
- **Missing dependencies** (`logzero`, `websocket-client`) not declared by a third-party package's own packaging, breaking Angel One integration on a clean deploy.

## Security

- **Hardcoded API key in frontend source** — a real API key was committed directly in the frontend's public source file. Removed, rotated, and moved to environment-only configuration.

## Product

- **Account Reset feature** — added a self-service, two-step-confirmed way to wipe trade/session history for a clean-slate restart, since accumulated history from now-fixed bugs made early data unrepresentative.