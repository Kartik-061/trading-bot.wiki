
- **Data source is `yfinance`** (free, unofficial) — no SLA, occasionally 
  rate-limited by Yahoo. Production would need a paid broker API (Angel One, 
  Zerodha Kite Connect) with guaranteed rate limits.
- **Paper trading only** — no live capital connected, by design, until the 
  strategy has more validation.
- **Single-user-scale price polling** — each active user's bot polls Yahoo 
  independently; would need a shared price cache before scaling to hundreds 
  of concurrent users.
- **Survivorship bias in the default universe** — the hardcoded stock list is 
  today's large/mid-caps, which weren't all large-caps 5 years ago. A proper 
  historical universe would need point-in-time constituent data.