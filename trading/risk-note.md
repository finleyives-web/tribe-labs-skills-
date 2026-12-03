# Risk Note — Sizing

Test account in the backtests was $10,000. Fin live balance on 1 Dec 2026 was $3,579.56.

- Live 1 Dec: 23 trades, 19 wins, 82.6% win rate, average win $33.87, average loss $58.00, net +$411.58 (or +$477.58 excluding a $66 accidental sell).
- Backtest sizing at 10 oz gold risked about $296 per trade, about 8% of $3,580 — far above live average loss $58. Sizing must be fixed before any live use.
- Risk-capped re-test at $100 risk per trade (1% of $10,000): OOS drawdowns fell to 3.3–6.6%.
- On $3,580, $100 is 2.8% risk, not 1%. True 1% is $36 per trade.
- Gold at $100 risk is tradeable (0.01 lot = 1 oz). NQ at 1 MNQ risks $210–$511 on average — not tradeable at that size. 1 MYM ($0.50/pt) risks $63–$127, the only sensible index sizing in the tests.

Do not use wide-stop headline returns as an expectation. Re-test at survivable risk first.
