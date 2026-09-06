# Strategies

Five strategies were built and tested with identical statistical rigor. One survived.

## `mean_reversion` — deployed ✅

RSI(14) oversold/overbought reversal entry, with two exit conditions:
- **Stop-loss** (1.5%): caps downside on any single trade regardless of what the indicator says next.
- **Take-profit at RSI 50** (neutral), rather than waiting for a full swing to overbought (70) — since win rate is already high, the fix is capturing wins sooner rather than waiting for a bigger move that often doesn't come.

Computed on **daily closes** — live, the bot makes one decision per symbol per day in a short window near market close, matching exactly the timeframe the backtest validated. p = 0.0008 (15 stocks) → p = 0.0344 (43 stocks).

## `ema_rsi` — rejected

EMA(9)/EMA(21) crossover, confirmed by RSI(14) > 50. The original baseline strategy. p = 0.0941 — close to, but not under, the 0.05 significance threshold.

## `trend_following` — rejected

EMA crossover + a close-price-based trend-strength filter, with an ATR-proxy stop. Roughly symmetric win/loss split across stocks — no directional lean. The strict entry condition also produced few trades per stock. p = 0.63.

## `breakout` — rejected

52-week-high breakout with volume confirmation — the classic "catch the next big mover" pattern. 8 of 15 stocks negative, 7 positive: close to a coin flip once pooled. Consistent with well-documented survivorship bias in momentum strategies — the winners people remember are memorable specifically because most similar setups don't work. p = 0.66.

## `volume_confirmed` — rejected

Same EMA/RSI crossover as above, but requiring volume > 1.5x the recent average to confirm. 10 of 15 stocks slightly positive, but magnitudes small and inconsistent — indistinguishable from noise. p = 0.59.

## Honest takeaway

One validated strategy out of five rigorously tested hypotheses is the expected, correct outcome of doing this properly — not a disappointing result. Most retail strategies don't survive pooled significance testing once real trading costs are included; the value here is in having actually checked, rather than assuming a backtest-positive result means a real edge.