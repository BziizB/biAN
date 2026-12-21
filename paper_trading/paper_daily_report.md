# Paper Trading Daily Report

date: 2026-12-21

strategy: Swing Bullish BOS + strong ADX

status: Paper Trading Candidate. Not verified live alpha. Not a production heavy-capital strategy.

## Summary

- open_positions: 0 (none)
- new_signals: 0
- new_entries: 0
- closed_trades: 0
- daily_net_R: 0.0000
- cumulative_net_R: -7.2899
- trades: 57
- avg_R: -0.12789317273585907
- win_rate: 0.3508771929824561
- profit_factor: 0.8134917592256629
- max_drawdown_R: 18.2582
- current_drawdown_R: 7.9382
- positive_markets: 5
- last_60_trades_avg_R: -0.12789317273585907
- last_60_trades_profit_factor: 0.8134917592256629
- mismatch_rate: 0.0000%

## Warning Monitor

- WARNING: Consecutive losses reached 12 or more

If WARNING is triggered, pause new live-position recommendations and continue paper signal logging.

## Market Breakdown

| market | trades | net_R | avg_R |
| --- | --- | --- | --- |
| AVAX | 5 | 1.5728 | 0.3146 |
| XRP | 4 | 1.2441 | 0.3110 |
| ADA | 6 | 1.0976 | 0.1829 |
| SOL | 4 | 0.8063 | 0.2016 |
| LINK | 4 | 0.1388 | 0.0347 |
| DOGE | 5 | -2.2503 | -0.4501 |
| LTC | 9 | -2.3112 | -0.2568 |
| BTC | 12 | -3.3282 | -0.2773 |
| ETH | 8 | -4.2599 | -0.5325 |

## Last 20 Trades

| trade_id | market | entry_time | exit_time | exit_reason | net_R | mfe_R | mae_R |
| --- | --- | --- | --- | --- | --- | --- | --- |
| PT-000038-BTC | BTC | 2026-10-02 04:15:00 | 2026-10-02 05:30:00 | SL | -1.1736 | 0.1565 | 1.1240 |
| PT-000039-XRP | XRP | 2026-10-02 10:30:00 | 2026-10-02 14:30:00 | SL | -1.1133 | 0.4336 | 1.1301 |
| PT-000040-LTC | LTC | 2026-10-04 14:30:00 | 2026-10-04 21:15:00 | SL | -1.1325 | 1.0620 | 1.0620 |
| PT-000041-LINK | LINK | 2026-10-11 15:45:00 | 2026-10-11 21:15:00 | SL | -1.1382 | 0.8194 | 1.4373 |
| PT-000042-AVAX | AVAX | 2026-10-11 15:30:00 | 2026-10-12 07:30:00 | TIME | 1.4618 | 1.9522 | 0.0861 |
| PT-000043-BTC | BTC | 2026-10-19 00:30:00 | 2026-10-19 14:00:00 | SL | -1.2193 | 1.2253 | 1.1049 |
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

## Risk Mapping

| risk_per_trade | estimated_return_pct | current_drawdown_pct | historical_max_dd_pct_estimate |
| --- | --- | --- | --- |
| 0.10% | -0.73% | 0.79% | 3.99% |
| 0.25% | -1.82% | 1.98% | 9.97% |
| 0.50% | -3.64% | 3.97% | 19.94% |
| 1.00% | -7.29% | 7.94% | 39.88% |

Default recommendation: paper trading or small observation at 0.1% - 0.25% risk per trade. 0.5% is not recommended. 1.0% is forbidden.

## Notes

- Signals are processed only after closed 15M candles.
- Swing pivots use confirmed pivots.
- Fixed rules are unchanged: ADX >= 30, SL = 3 ATR, TP = 3R, entry = close[t].
- Passing trade-rule validation is not the same as passing walk-forward.
- Passing walk-forward is not the same as safe heavy live trading.
- Effective paper trading is not the same as live alpha.
