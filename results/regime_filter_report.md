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
| baseline              |             2.0103 |                         0.4191 |            -0.2019 |                     0.2633 |                 0.3203 |                  1 |
| defensive_mode        |             1.9223 |                         0.3311 |            -0.2081 |                     0.1547 |                 0.2103 |                  1 |
| reduced_exposure_mode |             1.7485 |                         0.1574 |            -0.1946 |                     0.2354 |                 0.0732 |                  1 |
| cash_mode             |             1.5441 |                        -0.0471 |            -0.2027 |                     0.1960 |                -0.2195 |                  1 |

## Best Out-Of-Sample Combinations

| policy                | base_model      |   base_portfolio_size | period        |   months |   bear_months |   avg_exposure |   total_return |   bist100_total_return |   excess_return_vs_bist100 |   max_drawdown |   bist100_max_drawdown |   win_rate |   robustness_score |
|:----------------------|:----------------|----------------------:|:--------------|---------:|--------------:|---------------:|---------------:|-----------------------:|---------------------------:|---------------:|-----------------------:|-----------:|-------------------:|
| baseline              | mixed_model     |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.5101 |                 0.3112 |                     0.1989 |        -0.1961 |                -0.2550 |     0.6000 |             0.1067 |
| baseline              | trend_following |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4537 |                 0.3112 |                     0.1425 |        -0.1926 |                -0.2550 |     0.6000 |             0.0572 |
| baseline              | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4546 |                 0.3112 |                     0.1434 |        -0.1948 |                -0.2550 |     0.6000 |             0.0538 |
| reduced_exposure_mode | mixed_model     |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.4143 |                 0.3112 |                     0.1031 |        -0.1817 |                -0.2550 |     0.6000 |             0.0398 |
| reduced_exposure_mode | momentum_heavy  |                     3 | out_of_sample |       35 |            10 |         0.8571 |         0.3675 |                 0.3112 |                     0.0563 |        -0.1660 |                -0.2550 |     0.5429 |            -0.0043 |
| reduced_exposure_mode | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3748 |                 0.3112 |                     0.0636 |        -0.1851 |                -0.2550 |     0.6000 |            -0.0066 |
| reduced_exposure_mode | low_volatility  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3611 |                 0.3112 |                     0.0499 |        -0.1737 |                -0.2550 |     0.5714 |            -0.0119 |
| reduced_exposure_mode | trend_following |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3739 |                 0.3112 |                     0.0628 |        -0.1882 |                -0.2550 |     0.6000 |            -0.0136 |
| baseline              | low_volatility  |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4429 |                 0.3112 |                     0.1318 |        -0.2209 |                -0.2550 |     0.5714 |            -0.0243 |
| reduced_exposure_mode | trend_following |                     3 | out_of_sample |       35 |            10 |         0.8571 |         0.3065 |                 0.3112 |                    -0.0046 |        -0.1767 |                -0.2550 |     0.5714 |            -0.0723 |

## Regime Signal Coverage

- Total signal months: 99
- BIST100 below MA200 months: 23
- Below-MA200 rate: 23.23%
