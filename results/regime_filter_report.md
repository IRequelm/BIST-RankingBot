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
| baseline              |             2.0093 |                         0.4280 |            -0.2022 |                     0.2602 |                 0.3260 |                  1 |
| defensive_mode        |             1.9263 |                         0.3450 |            -0.2081 |                     0.1665 |                 0.2241 |                  1 |
| reduced_exposure_mode |             1.7481 |                         0.1668 |            -0.1946 |                     0.2341 |                 0.0803 |                  1 |
| cash_mode             |             1.5441 |                        -0.0372 |            -0.2027 |                     0.1960 |                -0.2096 |                  1 |

## Best Out-Of-Sample Combinations

| policy                | base_model      |   base_portfolio_size | period        |   months |   bear_months |   avg_exposure |   total_return |   bist100_total_return |   excess_return_vs_bist100 |   max_drawdown |   bist100_max_drawdown |   win_rate |   robustness_score |
|:----------------------|:----------------|----------------------:|:--------------|---------:|--------------:|---------------:|---------------:|-----------------------:|---------------------------:|---------------:|-----------------------:|-----------:|-------------------:|
| baseline              | mixed_model     |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4725 |                 0.2815 |                     0.1910 |        -0.1961 |                -0.2550 |     0.5714 |             0.0845 |
| reduced_exposure_mode | momentum_heavy  |                     3 | out_of_sample |       35 |            10 |         0.8571 |         0.3841 |                 0.2815 |                     0.1026 |        -0.1660 |                -0.2550 |     0.5429 |             0.0420 |
| reduced_exposure_mode | mixed_model     |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3966 |                 0.2815 |                     0.1152 |        -0.1817 |                -0.2550 |     0.5714 |             0.0376 |
| baseline              | trend_following |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4175 |                 0.2815 |                     0.1360 |        -0.1926 |                -0.2550 |     0.5714 |             0.0364 |
| baseline              | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4184 |                 0.2815 |                     0.1369 |        -0.1948 |                -0.2550 |     0.5714 |             0.0330 |
| reduced_exposure_mode | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3576 |                 0.2815 |                     0.0761 |        -0.1851 |                -0.2550 |     0.5714 |            -0.0084 |
| baseline              | trend_following |                     3 | out_of_sample |       35 |            10 |         1.0000 |         0.3458 |                 0.2815 |                     0.0644 |        -0.1814 |                -0.2550 |     0.5714 |            -0.0127 |
| reduced_exposure_mode | low_volatility  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3441 |                 0.2815 |                     0.0626 |        -0.1737 |                -0.2550 |     0.5429 |            -0.0134 |
| reduced_exposure_mode | trend_following |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3568 |                 0.2815 |                     0.0753 |        -0.1882 |                -0.2550 |     0.5714 |            -0.0153 |
| reduced_exposure_mode | trend_following |                     3 | out_of_sample |       35 |            10 |         0.8571 |         0.3224 |                 0.2815 |                     0.0409 |        -0.1767 |                -0.2550 |     0.5714 |            -0.0268 |

## Regime Signal Coverage

- Total signal months: 99
- BIST100 below MA200 months: 23
- Below-MA200 rate: 23.23%
