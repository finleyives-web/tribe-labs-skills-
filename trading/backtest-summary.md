# Backtest Summary — XAUUSD

Method: GC=F via Yahoo, 1 Dec 2025 – 1 Dec 2026, $10,000, 70/30 out-of-sample split on 14 Aug 2026. OOS is 14 Aug – 1 Dec 2026, about 3.5 months. Figures are return % on the test account, not win rate. Yahoo volume is tick volume, not aggressor-classified orderflow. 3m entry is untestable on Yahoo.

## Fin trapped buyers/sellers, v1c, 1H

- Default partial 1R to 2R + runner: -29.3% full, -17.2% OOS — lost.
- $5 ladder: +35.3% full, +19.7% OOS, PF 2.37.
- Tolerance $2.50 + ladder: +46.1% full, +21.5% OOS, PF 2.49, win rate OOS 65.6%, 32 OOS trades.

## Other strategies, 1H

- S2 Asia breakout, ladder: +79.3% full, +21.7% OOS, PF 2.21, 45 OOS trades.
- Y2 FVG + iFVG, ladder: +48.6% full, +12.7% OOS, PF 1.51, 61 OOS trades.
- Y4 RSI divergence, fixed 2R: +78.2% full, +27.5% OOS, PF 1.69, 39 OOS trades — held, but distrusted: only 39 OOS trades, 15m version fails, two independent sources say divergence loses on gold.
- #8 Asian Sweep & Reclaim: +32.1% full, +9.8% OOS, PF 1.95 — most consistent in the Cartel pack test.
- #12 VWAP 2-sigma Snap-Back: +89.9% full, +0.3% OOS, PF 1.00 — collapsed out of sample.

## Risk-capped, $100 risk per trade

- Y4 RSI divergence fixed 2R: +10.1% OOS.
- Y2 FVG+iFVG ladder: +9.2% OOS.
- v1c tolerance+ladder: +7.5% OOS.
- S2 ladder: +3.1% OOS — its headline was a wide-stop sizing artefact.

No backtested win rate was near Fin live 82.6%. His edge, if real, is discretionary, not these indicators as coded. No live-trading recommendation, no EA. Demo forward test 30–90 days required before trusting with real money.
