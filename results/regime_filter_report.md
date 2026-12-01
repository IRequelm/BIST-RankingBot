# Regime Filter Report

Policies tested:
- baseline: current ranking/backtest system
- cash_mode: hold cash when BIST100 is below MA200
- defensive_mode: switch to low_volatility Top 5 when BIST100 is below MA200
- reduced_exposure_mode: invest 50% when BIST100 is below MA200

Recommended policy: **baseline**

Recommendation is based on average robustness score across model and portfolio combinations.

## Policy Summary

| policy                |   avg_total_return |   avg_excess_return_vs_bist100 |   avg_max_drawdown |   avg_out_of_sample_return |   avg_robustness_score |   best_combo_count |
|:----------------------|-------------------:|-------------------------------:|-------------------:|---------------------------:|-----------------------:|-------------------:|
| baseline              |             2.0074 |                         0.4239 |            -0.2019 |                     0.2546 |                 0.3228 |                  1 |
| defensive_mode        |             1.9209 |                         0.3374 |            -0.2081 |                     0.1505 |                 0.2141 |                  1 |
| reduced_exposure_mode |             1.7471 |                         0.1636 |            -0.1946 |                     0.2311 |                 0.0771 |                  1 |
| cash_mode             |             1.5441 |                        -0.0394 |            -0.2027 |                     0.1960 |                -0.2118 |                  1 |

## Best Out-Of-Sample Combinations

| policy                | base_model      |   base_portfolio_size | period        |   months |   bear_months |   avg_exposure |   total_return |   bist100_total_return |   excess_return_vs_bist100 |   max_drawdown |   bist100_max_drawdown |   win_rate |   robustness_score |
|:----------------------|:----------------|----------------------:|:--------------|---------:|--------------:|---------------:|---------------:|-----------------------:|---------------------------:|---------------:|-----------------------:|-----------:|-------------------:|
| baseline              | mixed_model     |                    15 | out_of_sample |       34 |             9 |         1.0000 |         0.4978 |                 0.2881 |                     0.2096 |        -0.1961 |                -0.2550 |     0.5882 |             0.1116 |
| baseline              | trend_following |                    15 | out_of_sample |       34 |             9 |         1.0000 |         0.4419 |                 0.2881 |                     0.1537 |        -0.1926 |                -0.2550 |     0.5882 |             0.0625 |
| baseline              | momentum_heavy  |                    15 | out_of_sample |       34 |             9 |         1.0000 |         0.4428 |                 0.2881 |                     0.1546 |        -0.1948 |                -0.2550 |     0.5882 |             0.0591 |
| reduced_exposure_mode | mixed_model     |                    15 | out_of_sample |       34 |             9 |         0.8676 |         0.4085 |                 0.2881 |                     0.1204 |        -0.1817 |                -0.2550 |     0.5882 |             0.0512 |
| reduced_exposure_mode | momentum_heavy  |                     3 | out_of_sample |       34 |             9 |         0.8676 |         0.3649 |                 0.2881 |                     0.0768 |        -0.1660 |                -0.2550 |     0.5294 |             0.0094 |
| reduced_exposure_mode | momentum_heavy  |                    15 | out_of_sample |       34 |             9 |         0.8676 |         0.3692 |                 0.2881 |                     0.0810 |        -0.1851 |                -0.2550 |     0.5882 |             0.0049 |
| reduced_exposure_mode | low_volatility  |                    15 | out_of_sample |       34 |             9 |         0.8676 |         0.3563 |                 0.2881 |                     0.0682 |        -0.1737 |                -0.2550 |     0.5588 |             0.0001 |
| reduced_exposure_mode | trend_following |                    15 | out_of_sample |       34 |             9 |         0.8676 |         0.3683 |                 0.2881 |                     0.0802 |        -0.1882 |                -0.2550 |     0.5882 |            -0.0020 |
| baseline              | low_volatility  |                    15 | out_of_sample |       34 |             9 |         1.0000 |         0.4329 |                 0.2881 |                     0.1448 |        -0.2209 |                -0.2550 |     0.5588 |            -0.0176 |
| reduced_exposure_mode | trend_following |                     3 | out_of_sample |       34 |             9 |         0.8676 |         0.3040 |                 0.2881 |                     0.0159 |        -0.1767 |                -0.2550 |     0.5588 |            -0.0581 |

## Regime Signal Coverage

- Total signal months: 98
- BIST100 below MA200 months: 22
- Below-MA200 rate: 22.45%
