# Statistical Methodology

Most retail "trading bot" projects run one backtest, see a positive number, and call it a working strategy. That's not proof of anything — it could easily be noise.

## What this project does differently

1. **Pools trades across multiple symbols**, not just one stock — a strategy that only "works" on RELIANCE isn't a strategy, it's a coincidence.
2. **Runs a z-test on the pooled trade P&L** — tests whether the average trade result is statistically distinguishable from zero.
3. **Reports p-values honestly** — p < 0.05 means real signal; p >= 0.05 means we cannot rule out that positive-looking symbols were just noise.
4. **Models real Indian trading costs** — brokerage, STT, GST, stamp duty — a strategy that "wins" before costs often loses after them.

## Result: out of 4 strategies tested (15 NSE large-caps, 5-year daily data)

| Strategy | p-value | Verdict |
|---|---|---|
| `mean_reversion` | 0.0008 | Statistically significant |
| `ema_rsi` | 0.0941 | Not significant |
| `trend_following` | 0.63 | Not significant |
| `breakout` | 0.66 | Not significant |
| `volume_confirmed` | 0.59 | Not significant |

Only 1 of 4 passed. That's the honest result — and the whole point of testing this way instead of eyeballing one backtest.

## Out-of-sample confirmation

`mean_reversion`'s parameters were first selected on a 2-year backtest across 5 stocks, then re-tested on a **completely different** set of 5 stocks (LT, MARUTI, ASIANPAINT, ULTRACEMCO, TITAN) over a longer 5-year window. Both confirmations held — the edge wasn't an artifact of the specific stocks or window originally used.

## Watchlist expansion re-validation

The deployed watchlist was later grown from 15 to a curated **43 NSE large-cap stocks**. Re-run at this larger scale, `mean_reversion` held up at **p = 0.0344** — still statistically significant, though weaker than the original 15-stock result. Reported here honestly rather than quietly reverting to the stronger-looking smaller sample.

## Earlier, rejected results (intraday timeframe)

Before settling on the daily-close swing approach above, intraday (5-minute candle) variants were tested first:

| Test | Pooled trades | Mean P&L/trade | p-value | Verdict |
|---|---|---|---|---|
| Intraday EMA/RSI (12 stocks) | 824 | −₹12.07 | 0.0016 | **Proven — loses money** |
| Intraday mean reversion (all exit variants) | — | — | — | **Proven — loses money** |

These were not tuning failures — they were a real, useful finding: simple technical indicators on liquid, heavily-analyzed NSE stocks don't show retail-accessible edge at intraday timeframes once real costs are included. This is exactly why the project moved to a daily-close swing approach instead of chasing intraday tuning further.