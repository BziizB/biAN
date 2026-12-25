# Paper Trading Daily Report

date: 2026-12-25

strategy: Swing Bullish BOS + strong ADX

status: Paper Trading Candidate. Not verified live alpha. Not a production heavy-capital strategy.

## Summary

- open_positions: 0 (none)
- new_signals: 3
- new_entries: 3
- closed_trades: 3
- daily_net_R: -3.3435
- cumulative_net_R: -13.8999
- trades: 63
- avg_R: -0.22063370193800474
- win_rate: 0.31746031746031744
- profit_factor: 0.6958193644103365
- max_drawdown_R: 18.2582
- current_drawdown_R: 14.5482
- positive_markets: 4
- last_60_trades_avg_R: -0.24247005608524935
- last_60_trades_profit_factor: 0.6649008401283553
- mismatch_rate: 0.0000%

## Warning Monitor

- WARNING: Last 60 trades avg_R below 0
- WARNING: Last 60 trades PF below 1.0
- WARNING: Consecutive losses reached 12 or more
- WARNING: Recent 3 calendar months cumulative net_R below 0

If WARNING is triggered, pause new live-position recommendations and continue paper signal logging.

## Market Breakdown

| market | trades | net_R | avg_R |
| --- | --- | --- | --- |
| AVAX | 5 | 1.5728 | 0.3146 |
| ADA | 6 | 1.0976 | 0.1829 |
| XRP | 5 | 0.1599 | 0.0320 |
| LINK | 4 | 0.1388 | 0.0347 |
| SOL | 5 | -0.3106 | -0.0621 |
| DOGE | 5 | -2.2503 | -0.4501 |
| LTC | 9 | -2.3112 | -0.2568 |
| BTC | 14 | -5.5328 | -0.3952 |
| ETH | 10 | -6.4642 | -0.6464 |

## Last 20 Trades

| trade_id | market | entry_time | exit_time | exit_reason | net_R | mfe_R | mae_R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PT-000044-LTC | LTC | 2026-10-20 14:00:00 | 2026-10-20 15:15:00 | SL | -1.0925 | 0.4429 | 1.0109 |
| PT-000045-BTC | BTC | 2026-10-21 09:00:00 | 2026-10-22 01:00:00 | TIME | 1.0570 | 2.3813 | 0.5075 |
| PT-000046-BTC | BTC | 2026-11-23 05:30:00 | 2026-11-23 14:15:00 | TP | 2.8888 | 3.1793 | 0.7132 |
| PT-000047-XRP | XRP | 2026-12-01 03:30:00 | 2026-12-01 19:30:00 | TIME | 0.0375 | 0.4767 | 0.8606 |
| PT-000048-ETH | ETH | 2026-12-12 13:15:00 | 2026-12-12 18:15:00 | SL | -1.2208 | 0.9948 | 1.1258 |
| PT-000049-ETH | ETH | 2026-12-13 05:00:00 | 2026-12-13 10:30:00 | SL | -1.1707 | 0.7559 | 1.0704 |
| PT-000050-ETH | ETH | 2026-12-18 21:45:00 | 2026-12-19 13:45:00 | TIME | 0.9768 | 1.8587 | 0.5638 |
| PT-000051-DOGE | DOGE | 2026-12-18 21:45:00 | 2026-12-19 13:45:00 | TIME | 2.1807 | 2.8709 | 0.4497 |
| PT-000052-LTC | LTC | 2026-12-18 21:45:00 | 2026-12-19 13:45:00 | TIME | 1.3533 | 2.1146 | 0.5130 |
| PT-000053-BTC | BTC | 2026-12-19 01:15:00 | 2026-12-19 17:15:00 | TIME | -0.1255 | 0.7622 | 0.1794 |
| PT-000054-SOL | SOL | 2026-12-19 00:30:00 | 2026-12-19 16:30:00 | TIME | 0.7558 | 1.1754 | 0.3291 |
| PT-000055-XRP | XRP | 2026-12-19 02:00:00 | 2026-12-19 18:00:00 | TIME | -0.6246 | 0.6271 | 0.6898 |
| PT-000056-ADA | ADA | 2026-12-19 00:00:00 | 2026-12-19 16:00:00 | TIME | 0.7952 | 2.0466 | 0.0890 |
| PT-000057-AVAX | AVAX | 2026-12-19 00:30:00 | 2026-12-19 16:30:00 | TIME | -0.1041 | 0.9126 | 0.2441 |
| PT-000058-BTC | BTC | 2026-12-24 15:00:00 | 2026-12-24 18:15:00 | SL | -1.0935 | 0.0992 | 1.4048 |
| PT-000059-ETH | ETH | 2026-12-24 15:00:00 | 2026-12-24 15:45:00 | SL | -1.0888 | 0.0000 | 1.1383 |
| PT-000060-XRP | XRP | 2026-12-24 14:45:00 | 2026-12-24 19:15:00 | SL | -1.0842 | 0.9164 | 1.0277 |
| PT-000061-BTC | BTC | 2026-12-25 08:45:00 | 2026-12-25 15:00:00 | SL | -1.1111 | 0.8924 | 1.3127 |
| PT-000062-ETH | ETH | 2026-12-25 10:15:00 | 2026-12-25 13:00:00 | SL | -1.1155 | 0.7256 | 1.0421 |
| PT-000063-SOL | SOL | 2026-12-25 09:30:00 | 2026-12-25 13:15:00 | SL | -1.1169 | 0.4843 | 1.1576 |

## Risk Mapping

| risk_per_trade | estimated_return_pct | current_drawdown_pct | historical_max_dd_pct_estimate |
| --- | --- | --- | --- |
| 0.10% | -1.39% | 1.45% | 3.99% |
| 0.25% | -3.47% | 3.64% | 9.97% |
| 0.50% | -6.95% | 7.27% | 19.94% |
| 1.00% | -13.90% | 14.55% | 39.88% |

Default recommendation: paper trading or small observation at 0.1% - 0.25% risk per trade. 0.5% is not recommended. 1.0% is forbidden.

## Notes

- Signals are processed only after closed 15M candles.
- Swing pivots use confirmed pivots.
- Fixed rules are unchanged: ADX >= 30, SL = 3 ATR, TP = 3R, entry = close[t].
- Passing trade-rule validation is not the same as passing walk-forward.
- Passing walk-forward is not the same as safe heavy live trading.
- Effective paper trading is not the same as live alpha.
