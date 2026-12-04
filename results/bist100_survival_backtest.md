# BIST100 Relative Strength Survival Backtest

- Period: 2023-12-03 to 2026-12-03
- Configured BIST100 symbols: 100
- Loaded symbols: 97
- Missing/no valid data symbols: 3
- Production tracking_state.json was not modified.

## Policy Summary

| policy_id       | policy_name                              |   months | total_return   | bist100_total_return   | cagr   | bist100_cagr   | excess_cagr   | max_drawdown   | bist100_max_drawdown   |   sharpe_proxy | monthly_win_rate_vs_bist100   | average_monthly_excess_return   | worst_month   | worst_month_excess   | best_month   | best_month_excess   | average_turnover   |   average_trades_per_month |   cash_months |   average_holdings | transaction_cost_impact   |
|:----------------|:-----------------------------------------|---------:|:---------------|:-----------------------|:-------|:---------------|:--------------|:---------------|:-----------------------|---------------:|:------------------------------|:--------------------------------|:--------------|:---------------------|:-------------|:--------------------|:-------------------|---------------------------:|--------------:|-------------------:|:--------------------------|
| BENCHMARK       | BIST100 benchmark                        |       37 | 34.64%         | 34.64%                 | 10.43% | 10.43%         | 0.00%         | -24.23%        | -24.23%                |      0.515948  | 0.00%                         | 0.00%                           | 2023-12       | 0.00%                | 2023-12      | 0.00%               | 0.00%              |                    0       |             0 |            0       | 0.00%                     |
| OLD_TOP3        | Old absolute-score Top3                  |       37 | 34.92%         | 34.64%                 | 10.51% | 10.43%         | 0.08%         | -31.62%        | -24.23%                |      0.466111  | 48.65%                        | 0.17%                           | 2024-03       | -14.56%              | 2026-05      | 22.66%              | 120.72%            |                    3.62162 |            11 |            2.10811 | 8.93%                     |
| RS_TOP10        | BIST100 relative-strength survival Top10 |       37 | 32.06%         | 34.64%                 | 9.72%  | 10.43%         | -0.71%        | -26.80%        | -24.23%                |      0.461762  | 56.76%                        | 0.01%                           | 2025-06       | -11.89%              | 2026-05      | 13.30%              | 101.62%            |                   10.1622  |            11 |            7.02703 | 7.52%                     |
| RS_TOP3         | BIST100 relative-strength survival Top3  |       37 | -7.52%         | 34.64%                 | -2.57% | 10.43%         | -13.00%       | -38.25%        | -24.23%                |      0.180112  | 51.35%                        | -0.34%                          | 2026-07       | -28.85%              | 2026-01      | 19.97%              | 122.52%            |                    3.67568 |            11 |            2.10811 | 9.07%                     |
| RS_TOP5         | BIST100 relative-strength survival Top5  |       37 | -18.14%        | 34.64%                 | -6.46% | 10.43%         | -16.89%       | -42.64%        | -24.23%                |      0.0288847 | 48.65%                        | -0.95%                          | 2026-09       | -17.81%              | 2026-05      | 15.65%              | 114.59%            |                    5.72973 |            11 |            3.51351 | 8.48%                     |
| RS_TOP5_NO_CASH | Survival Top5 without MA200 cash filter  |       37 | 21.81%         | 34.64%                 | 6.80%  | 10.43%         | -3.63%        | -47.41%        | -24.23%                |      0.368809  | 59.46%                        | 0.22%                           | 2026-09       | -17.81%              | 2026-05      | 15.65%              | 148.65%            |                    7.27027 |             0 |            4.91892 | 11.00%                    |

## Decision

Selected winner: Survival Top5 without MA200 cash filter (excess CAGR -3.63%, max drawdown -47.41%).

No strict drawdown-safe candidate passed both excess-return and drawdown tests.

Raw-return winner: BIST100 relative-strength survival Top10 (excess CAGR -0.71%, max drawdown -26.80%).

This selected winner is the aggressive research champion: it removes the MA200 cash filter and accepts slightly worse drawdown than BIST100 in exchange for the strongest historical excess CAGR in this run.

## Latest Survival Selections

| policy_id       | date                | symbol   |   rank |   score |   relative_strength_1m |   relative_strength_3m |   relative_strength_6m |   trend_score |   volatility |
|:----------------|:--------------------|:---------|-------:|--------:|-----------------------:|-----------------------:|-----------------------:|--------------:|-------------:|
| OLD_TOP3        | 2026-09-01 00:00:00 | TKFEN.IS |      1 |  0.8943 |                 0.2457 |                 0.4051 |                 1.7546 |        1.0000 |       0.0384 |
| OLD_TOP3        | 2026-09-01 00:00:00 | TUPRS.IS |      2 |  0.8670 |                 0.3254 |                 0.6741 |                 0.8955 |        1.0000 |       0.0271 |
| OLD_TOP3        | 2026-09-01 00:00:00 | KCHOL.IS |      3 |  0.8649 |                 0.0305 |                 0.1195 |                 0.0583 |        1.0000 |       0.0191 |
| RS_TOP10        | 2026-09-01 00:00:00 | TUPRS.IS |      1 |  0.8425 |                 0.3254 |                 0.6741 |                 0.8955 |        1.0000 |       0.0271 |
| RS_TOP10        | 2026-09-01 00:00:00 | TKFEN.IS |      2 |  0.8042 |                 0.2457 |                 0.4051 |                 1.7546 |        1.0000 |       0.0384 |
| RS_TOP10        | 2026-09-01 00:00:00 | KTLEV.IS |      3 |  0.7792 |                 0.3042 |                 0.3992 |                 3.9477 |        1.0000 |       0.0448 |
| RS_TOP10        | 2026-09-01 00:00:00 | PASEU.IS |      4 |  0.7742 |                 0.2236 |                 0.9913 |                 0.7261 |        1.0000 |       0.0588 |
| RS_TOP10        | 2026-09-01 00:00:00 | BRSAN.IS |      5 |  0.7242 |                 0.2679 |                 0.2204 |                 0.0010 |        1.0000 |       0.0342 |
| RS_TOP10        | 2026-09-01 00:00:00 | AHGAZ.IS |      6 |  0.6975 |                 0.1359 |                 0.1970 |                 0.5753 |        1.0000 |       0.0270 |
| RS_TOP10        | 2026-09-01 00:00:00 | KCHOL.IS |      7 |  0.6625 |                 0.0305 |                 0.1195 |                 0.0583 |        1.0000 |       0.0191 |
| RS_TOP10        | 2026-09-01 00:00:00 | KRDMD.IS |      8 |  0.6008 |                 0.0429 |                 0.0780 |                 0.3900 |        1.0000 |       0.0281 |
| RS_TOP10        | 2026-09-01 00:00:00 | ENERY.IS |      9 |  0.5992 |                 0.0929 |                 0.1390 |                 0.0355 |        1.0000 |       0.0322 |
| RS_TOP10        | 2026-09-01 00:00:00 | SOKM.IS  |     10 |  0.5658 |                 0.0655 |                 0.1338 |                -0.2108 |        1.0000 |       0.0232 |
| RS_TOP3         | 2026-09-01 00:00:00 | TUPRS.IS |      1 |  0.8425 |                 0.3254 |                 0.6741 |                 0.8955 |        1.0000 |       0.0271 |
| RS_TOP3         | 2026-09-01 00:00:00 | TKFEN.IS |      2 |  0.8042 |                 0.2457 |                 0.4051 |                 1.7546 |        1.0000 |       0.0384 |
| RS_TOP3         | 2026-09-01 00:00:00 | KTLEV.IS |      3 |  0.7792 |                 0.3042 |                 0.3992 |                 3.9477 |        1.0000 |       0.0448 |
| RS_TOP5         | 2026-09-01 00:00:00 | TUPRS.IS |      1 |  0.8425 |                 0.3254 |                 0.6741 |                 0.8955 |        1.0000 |       0.0271 |
| RS_TOP5         | 2026-09-01 00:00:00 | TKFEN.IS |      2 |  0.8042 |                 0.2457 |                 0.4051 |                 1.7546 |        1.0000 |       0.0384 |
| RS_TOP5         | 2026-09-01 00:00:00 | KTLEV.IS |      3 |  0.7792 |                 0.3042 |                 0.3992 |                 3.9477 |        1.0000 |       0.0448 |
| RS_TOP5         | 2026-09-01 00:00:00 | PASEU.IS |      4 |  0.7742 |                 0.2236 |                 0.9913 |                 0.7261 |        1.0000 |       0.0588 |
| RS_TOP5         | 2026-09-01 00:00:00 | BRSAN.IS |      5 |  0.7242 |                 0.2679 |                 0.2204 |                 0.0010 |        1.0000 |       0.0342 |
| RS_TOP5_NO_CASH | 2026-12-01 00:00:00 | THYAO.IS |      1 |  0.7750 |                 0.2069 |                 0.3023 |                 0.2620 |        1.0000 |       0.0250 |
| RS_TOP5_NO_CASH | 2026-12-01 00:00:00 | TAVHL.IS |      2 |  0.7717 |                 0.1220 |                 0.3573 |                 0.3416 |        1.0000 |       0.0245 |
| RS_TOP5_NO_CASH | 2026-12-01 00:00:00 | GARAN.IS |      3 |  0.6817 |                 0.0726 |                 0.2738 |                 0.2842 |        1.0000 |       0.0254 |
| RS_TOP5_NO_CASH | 2026-12-01 00:00:00 | ENERY.IS |      4 |  0.6583 |                 0.0650 |                 0.6128 |                 0.8566 |        1.0000 |       0.0321 |
| RS_TOP5_NO_CASH | 2026-12-01 00:00:00 | PGSUS.IS |      5 |  0.6433 |                 0.2226 |                 0.2232 |                 0.0813 |        0.5000 |       0.0245 |

## Notes

- Strategy uses only data available at each rebalance date.
- Hard filters: stock above MA50, 20-day relative strength above BIST100, liquidity floor, volatility cap.
- Regime cash filter: no stock exposure when BIST100 is below MA200.
- Missing tickers are excluded and never substituted.
