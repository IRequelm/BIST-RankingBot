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
| baseline              |             2.0029 |                         0.4203 |            -0.2029 |                     0.2412 |                 0.3146 |                  1 |
| defensive_mode        |             1.9170 |                         0.3344 |            -0.2102 |                     0.1387 |                 0.2045 |                  1 |
| reduced_exposure_mode |             1.7449 |                         0.1623 |            -0.1947 |                     0.2246 |                 0.0730 |                  1 |
| cash_mode             |             1.5441 |                        -0.0385 |            -0.2027 |                     0.1960 |                -0.2109 |                  1 |

## Best Out-Of-Sample Combinations

| policy                | base_model      |   base_portfolio_size | period        |   months |   bear_months |   avg_exposure |   total_return |   bist100_total_return |   excess_return_vs_bist100 |   max_drawdown |   bist100_max_drawdown |   win_rate |   robustness_score |
|:----------------------|:----------------|----------------------:|:--------------|---------:|--------------:|---------------:|---------------:|-----------------------:|---------------------------:|---------------:|-----------------------:|-----------:|-------------------:|
| baseline              | mixed_model     |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4756 |                 0.2855 |                     0.1901 |        -0.1961 |                -0.2550 |     0.5714 |             0.0837 |
| baseline              | trend_following |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4206 |                 0.2855 |                     0.1351 |        -0.1926 |                -0.2550 |     0.5714 |             0.0355 |
| reduced_exposure_mode | mixed_model     |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3981 |                 0.2855 |                     0.1126 |        -0.1817 |                -0.2550 |     0.5714 |             0.0350 |
| baseline              | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4214 |                 0.2855 |                     0.1359 |        -0.1948 |                -0.2550 |     0.5714 |             0.0320 |
| reduced_exposure_mode | momentum_heavy  |                     3 | out_of_sample |       35 |            10 |         0.8571 |         0.3620 |                 0.2855 |                     0.0765 |        -0.1660 |                -0.2550 |     0.5143 |             0.0016 |
| reduced_exposure_mode | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3591 |                 0.2855 |                     0.0736 |        -0.1851 |                -0.2550 |     0.5714 |            -0.0110 |
| reduced_exposure_mode | low_volatility  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3450 |                 0.2855 |                     0.0595 |        -0.1737 |                -0.2550 |     0.5429 |            -0.0166 |
| reduced_exposure_mode | trend_following |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3582 |                 0.2855 |                     0.0727 |        -0.1882 |                -0.2550 |     0.5714 |            -0.0179 |
| baseline              | low_volatility  |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4090 |                 0.2855 |                     0.1235 |        -0.2209 |                -0.2550 |     0.5429 |            -0.0469 |
| reduced_exposure_mode | trend_following |                     3 | out_of_sample |       35 |            10 |         0.8571 |         0.3013 |                 0.2855 |                     0.0158 |        -0.1767 |                -0.2550 |     0.5429 |            -0.0662 |

## Regime Signal Coverage

- Total signal months: 99
- BIST100 below MA200 months: 23
- Below-MA200 rate: 23.23%
