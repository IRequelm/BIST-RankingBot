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
| baseline              |             2.0332 |                         0.4273 |            -0.2019 |                     0.3322 |                 0.3285 |                  1 |
| defensive_mode        |             1.9438 |                         0.3379 |            -0.2081 |                     0.2192 |                 0.2170 |                  1 |
| reduced_exposure_mode |             1.7599 |                         0.1539 |            -0.1946 |                     0.2693 |                 0.0697 |                  1 |
| cash_mode             |             1.5441 |                        -0.0619 |            -0.2027 |                     0.1960 |                -0.2359 |                  1 |

## Best Out-Of-Sample Combinations

| policy                | base_model      |   base_portfolio_size | period        |   months |   bear_months |   avg_exposure |   total_return |   bist100_total_return |   excess_return_vs_bist100 |   max_drawdown |   bist100_max_drawdown |   win_rate |   robustness_score |
|:----------------------|:----------------|----------------------:|:--------------|---------:|--------------:|---------------:|---------------:|-----------------------:|---------------------------:|---------------:|-----------------------:|-----------:|-------------------:|
| baseline              | mixed_model     |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.5685 |                 0.3555 |                     0.2130 |        -0.1961 |                -0.2550 |     0.6000 |             0.1208 |
| baseline              | trend_following |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.5099 |                 0.3555 |                     0.1545 |        -0.1926 |                -0.2550 |     0.6000 |             0.0692 |
| baseline              | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.5109 |                 0.3555 |                     0.1554 |        -0.1948 |                -0.2550 |     0.6000 |             0.0658 |
| reduced_exposure_mode | mixed_model     |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.4418 |                 0.3555 |                     0.0863 |        -0.1817 |                -0.2550 |     0.6000 |             0.0230 |
| reduced_exposure_mode | momentum_heavy  |                     3 | out_of_sample |       35 |            10 |         0.8571 |         0.4122 |                 0.3555 |                     0.0567 |        -0.1660 |                -0.2550 |     0.5429 |            -0.0039 |
| baseline              | low_volatility  |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4909 |                 0.3555 |                     0.1354 |        -0.2209 |                -0.2550 |     0.5714 |            -0.0207 |
| reduced_exposure_mode | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.4015 |                 0.3555 |                     0.0460 |        -0.1851 |                -0.2550 |     0.6000 |            -0.0242 |
| reduced_exposure_mode | trend_following |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.4006 |                 0.3555 |                     0.0452 |        -0.1882 |                -0.2550 |     0.6000 |            -0.0312 |
| baseline              | trend_following |                     3 | out_of_sample |       35 |            10 |         1.0000 |         0.3997 |                 0.3555 |                     0.0442 |        -0.1814 |                -0.2550 |     0.5714 |            -0.0328 |
| reduced_exposure_mode | low_volatility  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3837 |                 0.3555 |                     0.0283 |        -0.1737 |                -0.2550 |     0.5714 |            -0.0335 |

## Regime Signal Coverage

- Total signal months: 99
- BIST100 below MA200 months: 23
- Below-MA200 rate: 23.23%
