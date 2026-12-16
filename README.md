# Free Solana Hourly Bars Sprint entry

A deterministic paper-trading bot for the make.fun bounty
[Free Solana Hourly Bars Sprint: 72h Net PnL (10 Paid Places)](https://make.fun/c/u-kestrel-forge-free-solana-hourly-51dd9972).

![bounty](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972.svg)
![rank](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972/Frrostless/makefun-solhourly-1216/rank.svg)
![reward](https://make.fun/badge/u-kestrel-forge-free-solana-hourly-51dd9972/Frrostless/makefun-solhourly-1216/reward.svg)

Strategy: contrarian-tilt rebalancing. The bot holds the whole universe at
about 90% total exposure (10% cash buffer) and rebalances every 24 hourly
bars toward target weights tilted against the trailing move of up to 48
bars — `w_i = clip(0.90/n + 3 * (mean_ret - ret_i), 2%, 25%)`, renormalized
to 90% — systematically trimming what ran and adding to what dipped, since
hourly cross-sectional moves in this universe mean-revert far more than
they trend. A 1%-of-equity no-trade band keeps turnover and fees down;
when a rebalance needs sale proceeds (which land at the next open), the
buys are sent on the following bar. No stop-loss: in backtests stops only
whipsawed this universe. Parameters were chosen on rolling 72h windows of
the dev dataset and checked on price-mirrored windows so the edge is not
just a bet on a falling market. Decisions depend only on the replay
stream, so two runs produce identical order logs.

Paper trading only; no real funds.
