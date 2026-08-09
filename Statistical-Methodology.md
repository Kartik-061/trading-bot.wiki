# Statistical Methodology

Most retail "trading bot" projects run one backtest, see a positive number, and 
call it a working strategy. That's not proof of anything — it could easily be noise.

## What this project does differently

1. **Pools trades across multiple symbols**, not just one stock — a strategy that 
   only "works" on RELIANCE isn't a strategy, it's a coincidence.
2. **Runs a z-test on the pooled trade P&L** — tests whether the average trade 
   result is statistically distinguishable from zero.
3. **Reports p-values honestly** — p < 0.05 means real signal; p >= 0.05 means we 
   cannot rule out that positive-looking symbols were just noise.
4. **Models real Indian trading costs** — brokerage, STT, GST, stamp duty — a 
   strategy that "wins" before costs often loses after them.

## Result: out of 4 strategies tested

| Strategy | p-value | Verdict |
|---|---|---|
| mean_reversion | 0.0008 | Statistically significant |
| ema_rsi | 0.0941 | Not significant |
| trend_following | — | Not significant |
| volume_confirmed | — | Not significant |

Only 1 of 4 passed. That's the honest result — and the whole point of testing 
this way instead of eyeballing one backtest.