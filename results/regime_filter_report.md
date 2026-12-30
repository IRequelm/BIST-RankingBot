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
| baseline              |             2.0314 |                         0.4270 |            -0.2019 |                     0.3266 |                 0.3282 |                  1 |
| defensive_mode        |             1.9427 |                         0.3384 |            -0.2081 |                     0.2159 |                 0.2175 |                  1 |
| reduced_exposure_mode |             1.7589 |                         0.1546 |            -0.1946 |                     0.2666 |                 0.0704 |                  1 |
| cash_mode             |             1.5441 |                        -0.0603 |            -0.2027 |                     0.1960 |                -0.2326 |                  1 |

## Best Out-Of-Sample Combinations

| policy                | base_model      |   base_portfolio_size | period        |   months |   bear_months |   avg_exposure |   total_return |   bist100_total_return |   excess_return_vs_bist100 |   max_drawdown |   bist100_max_drawdown |   win_rate |   robustness_score |
|:----------------------|:----------------|----------------------:|:--------------|---------:|--------------:|---------------:|---------------:|-----------------------:|---------------------------:|---------------:|-----------------------:|-----------:|-------------------:|
| baseline              | mixed_model     |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.5620 |                 0.3506 |                     0.2113 |        -0.1961 |                -0.2550 |     0.6000 |             0.1191 |
| baseline              | trend_following |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.5037 |                 0.3506 |                     0.1530 |        -0.1926 |                -0.2550 |     0.6000 |             0.0677 |
| baseline              | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.5046 |                 0.3506 |                     0.1540 |        -0.1948 |                -0.2550 |     0.6000 |             0.0643 |
| reduced_exposure_mode | mixed_model     |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.4387 |                 0.3506 |                     0.0881 |        -0.1817 |                -0.2550 |     0.6000 |             0.0248 |
| reduced_exposure_mode | momentum_heavy  |                     3 | out_of_sample |       35 |            10 |         0.8571 |         0.4086 |                 0.3506 |                     0.0580 |        -0.1660 |                -0.2550 |     0.5429 |            -0.0027 |
| baseline              | low_volatility  |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4845 |                 0.3506 |                     0.1339 |        -0.2209 |                -0.2550 |     0.5714 |            -0.0222 |
| reduced_exposure_mode | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3985 |                 0.3506 |                     0.0479 |        -0.1851 |                -0.2550 |     0.6000 |            -0.0224 |
| reduced_exposure_mode | trend_following |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3977 |                 0.3506 |                     0.0470 |        -0.1882 |                -0.2550 |     0.6000 |            -0.0293 |
| reduced_exposure_mode | low_volatility  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3807 |                 0.3506 |                     0.0301 |        -0.1737 |                -0.2550 |     0.5714 |            -0.0316 |
| baseline              | trend_following |                     3 | out_of_sample |       35 |            10 |         1.0000 |         0.3928 |                 0.3506 |                     0.0422 |        -0.1814 |                -0.2550 |     0.5714 |            -0.0349 |

## Regime Signal Coverage

- Total signal months: 99
- BIST100 below MA200 months: 23
- Below-MA200 rate: 23.23%
