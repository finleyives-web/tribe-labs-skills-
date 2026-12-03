# Orderflow Terminal

Build and judge the Tribe Labs orderflow terminal as a clean information dashboard, not a candle chart.

- Spot XAUUSD has no central order book. True orderflow is CME GC futures only.
- Label every number: TRUE-GC, PERP, PROXY, or BROKER-ONLY. Never claim spot has resting limit orders.
- Phase 0 is free proxy data. Phase 1 is true GC via Sierra Chart Package 11 + Denali, about $86.50/month, after the first paycheck.
- Refresh each session: Asia, London, New York. Archive each session brief for at least 90 days.
- Whale = volume at least 2.5x average. Write it in plain language: big buy, price did not go up, buyers trapped.
- Judge by one test: does it make trading better?
