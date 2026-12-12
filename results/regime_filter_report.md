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
| baseline              |             2.0084 |                         0.4315 |            -0.2024 |                     0.2576 |                 0.3292 |                  1 |
| defensive_mode        |             1.9228 |                         0.3460 |            -0.2081 |                     0.1563 |                 0.2251 |                  1 |
| reduced_exposure_mode |             1.7477 |                         0.1708 |            -0.1946 |                     0.2328 |                 0.0842 |                  1 |
| cash_mode             |             1.5441 |                        -0.0328 |            -0.2027 |                     0.1960 |                -0.2052 |                  1 |

## Best Out-Of-Sample Combinations

| policy                | base_model      |   base_portfolio_size | period        |   months |   bear_months |   avg_exposure |   total_return |   bist100_total_return |   excess_return_vs_bist100 |   max_drawdown |   bist100_max_drawdown |   win_rate |   robustness_score |
|:----------------------|:----------------|----------------------:|:--------------|---------:|--------------:|---------------:|---------------:|-----------------------:|---------------------------:|---------------:|-----------------------:|-----------:|-------------------:|
| baseline              | mixed_model     |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4642 |                 0.2683 |                     0.1959 |        -0.1961 |                -0.2550 |     0.5714 |             0.0895 |
| reduced_exposure_mode | momentum_heavy  |                     3 | out_of_sample |       35 |            10 |         0.8571 |         0.3862 |                 0.2683 |                     0.1179 |        -0.1660 |                -0.2550 |     0.5429 |             0.0573 |
| reduced_exposure_mode | mixed_model     |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3928 |                 0.2683 |                     0.1245 |        -0.1817 |                -0.2550 |     0.5714 |             0.0469 |
| baseline              | trend_following |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4096 |                 0.2683 |                     0.1413 |        -0.1926 |                -0.2550 |     0.5714 |             0.0417 |
| baseline              | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4104 |                 0.2683 |                     0.1422 |        -0.1948 |                -0.2550 |     0.5714 |             0.0382 |
| baseline              | trend_following |                     3 | out_of_sample |       35 |            10 |         1.0000 |         0.3498 |                 0.2683 |                     0.0815 |        -0.1814 |                -0.2550 |     0.5714 |             0.0045 |
| reduced_exposure_mode | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3538 |                 0.2683 |                     0.0856 |        -0.1851 |                -0.2550 |     0.5714 |             0.0010 |
| reduced_exposure_mode | low_volatility  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3415 |                 0.2683 |                     0.0733 |        -0.1737 |                -0.2550 |     0.5429 |            -0.0028 |
| reduced_exposure_mode | trend_following |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3530 |                 0.2683 |                     0.0847 |        -0.1882 |                -0.2550 |     0.5714 |            -0.0059 |
| reduced_exposure_mode | trend_following |                     3 | out_of_sample |       35 |            10 |         0.8571 |         0.3244 |                 0.2683 |                     0.0561 |        -0.1767 |                -0.2550 |     0.5714 |            -0.0116 |

## Regime Signal Coverage

- Total signal months: 99
- BIST100 below MA200 months: 23
- Below-MA200 rate: 23.23%
