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
| baseline              |             2.0175 |                         0.4301 |            -0.2019 |                     0.2850 |                 0.3311 |                  1 |
| defensive_mode        |             1.9303 |                         0.3429 |            -0.2081 |                     0.1785 |                 0.2220 |                  1 |
| reduced_exposure_mode |             1.7521 |                         0.1648 |            -0.1946 |                     0.2462 |                 0.0804 |                  1 |
| cash_mode             |             1.5441 |                        -0.0433 |            -0.2027 |                     0.1960 |                -0.2156 |                  1 |

## Best Out-Of-Sample Combinations

| policy                | base_model      |   base_portfolio_size | period        |   months |   bear_months |   avg_exposure |   total_return |   bist100_total_return |   excess_return_vs_bist100 |   max_drawdown |   bist100_max_drawdown |   win_rate |   robustness_score |
|:----------------------|:----------------|----------------------:|:--------------|---------:|--------------:|---------------:|---------------:|-----------------------:|---------------------------:|---------------:|-----------------------:|-----------:|-------------------:|
| baseline              | mixed_model     |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.5062 |                 0.2997 |                     0.2065 |        -0.1961 |                -0.2550 |     0.6000 |             0.1143 |
| baseline              | trend_following |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4500 |                 0.2997 |                     0.1502 |        -0.1926 |                -0.2550 |     0.6000 |             0.0649 |
| baseline              | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4509 |                 0.2997 |                     0.1511 |        -0.1948 |                -0.2550 |     0.6000 |             0.0615 |
| reduced_exposure_mode | mixed_model     |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.4125 |                 0.2997 |                     0.1128 |        -0.1817 |                -0.2550 |     0.6000 |             0.0495 |
| reduced_exposure_mode | momentum_heavy  |                     3 | out_of_sample |       35 |            10 |         0.8571 |         0.3904 |                 0.2997 |                     0.0907 |        -0.1660 |                -0.2550 |     0.5429 |             0.0301 |
| reduced_exposure_mode | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3730 |                 0.2997 |                     0.0733 |        -0.1851 |                -0.2550 |     0.6000 |             0.0030 |
| reduced_exposure_mode | trend_following |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3722 |                 0.2997 |                     0.0724 |        -0.1882 |                -0.2550 |     0.6000 |            -0.0039 |
| baseline              | trend_following |                     3 | out_of_sample |       35 |            10 |         1.0000 |         0.3580 |                 0.2997 |                     0.0582 |        -0.1814 |                -0.2550 |     0.5714 |            -0.0188 |
| reduced_exposure_mode | low_volatility  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3559 |                 0.2997 |                     0.0562 |        -0.1737 |                -0.2550 |     0.5429 |            -0.0199 |
| baseline              | low_volatility  |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4320 |                 0.2997 |                     0.1323 |        -0.2209 |                -0.2550 |     0.5429 |            -0.0381 |

## Regime Signal Coverage

- Total signal months: 99
- BIST100 below MA200 months: 23
- Below-MA200 rate: 23.23%
