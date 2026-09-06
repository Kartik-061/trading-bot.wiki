# Roadmap

This page separates what's actively maintained from what's genuinely unexplored — so it's clear what to expect from the project today versus what's a documented future direction, not a promise.

## Current status

The core pipeline (data feed → strategy → paper broker → statistics) is stable and in maintenance mode: bug fixes and correctness improvements as they're found, no new strategy families being added right now.

## Near-term (maintenance)

- Continue monitoring live paper-trading performance against the validated statistical baseline (~5 trades/stock/year, ~₹133 mean P&L/trade) — the goal is confirming live behavior matches backtested expectations, not chasing higher returns.
- Add logging for silently-rejected orders (position-cap or insufficient-funds rejections), so a blocked BUY is distinguishable from a genuine HOLD in the logs.
- Persist strategy indicator state (RSI price history) across restarts, so a restart doesn't force a multi-week cold-start before the strategy can produce a real signal again.

## Future research directions (not yet started)

Two genuinely different trading mechanisms remain unexplored — each would need its own full backtest and significance test before any live use, kept fully separate from `mean_reversion`'s existing validated results:

### Pairs trading / statistical arbitrage
Trade the price spread between two historically correlated stocks (e.g. HDFCBANK vs ICICIBANK) rather than taking a directional bet on either one. Market-neutral by construction — profits from the *relationship* between two prices reverting, not from either stock's direction. Requires a two-leg backtest engine that doesn't exist yet.

### Sector rotation
Monthly rebalancing into the strongest relative-strength names from the long-term screener, instead of daily/tick-driven trading. Much lower trade frequency, which would largely avoid the transaction-cost drag that sank every intraday strategy tested so far (see [Statistical Methodology](Statistical-Methodology)).

## Ground rule for anything added here

No new strategy goes live — even in paper trading — without surviving the same pooled, pre-registered significance test every existing strategy here has already gone through. A strategy that "looks good" on one run is not evidence; see [Statistical Methodology](Statistical-Methodology) for why.