
Real production issues found and resolved — documented here as proof of 
engineering process, not just final output.

- **Screener returning garbage rows** — API response shape (`{disclaimer, 
  candidates}`) wasn't unwrapped correctly on the frontend; top-level keys were 
  rendered as table rows instead of the `candidates` array.
- **All strategies showing identical backtest results** — the frontend was 
  sending strategy parameters in the JSON body, but the backend endpoints read 
  them as query parameters. The backend silently fell back to its default 
  strategy every time.
- **Starting capital field not taking effect** — same body-vs-query mismatch, 
  plus the backend had `starting_capital` hardcoded from settings in two places.
- **NaN/Infinity crashes** — Yahoo Finance sometimes returns the literal string 
  "Infinity" instead of a real float; added explicit cleaning.
- **SQLite → PostgreSQL migration** — free-tier hosting has an ephemeral 
  filesystem; SQLite data was wiped on every redeploy.