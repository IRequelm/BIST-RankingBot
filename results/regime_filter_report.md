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
| baseline              |             2.0220 |                         0.4325 |            -0.2019 |                     0.2984 |                 0.3336 |                  1 |
| defensive_mode        |             1.9367 |                         0.3472 |            -0.2081 |                     0.1978 |                 0.2263 |                  1 |
| reduced_exposure_mode |             1.7544 |                         0.1648 |            -0.1946 |                     0.2528 |                 0.0807 |                  1 |
| cash_mode             |             1.5441 |                        -0.0454 |            -0.2027 |                     0.1960 |                -0.2178 |                  1 |

## Best Out-Of-Sample Combinations

| policy                | base_model      |   base_portfolio_size | period        |   months |   bear_months |   avg_exposure |   total_return |   bist100_total_return |   excess_return_vs_bist100 |   max_drawdown |   bist100_max_drawdown |   win_rate |   robustness_score |
|:----------------------|:----------------|----------------------:|:--------------|---------:|--------------:|---------------:|---------------:|-----------------------:|---------------------------:|---------------:|-----------------------:|-----------:|-------------------:|
| baseline              | mixed_model     |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.5089 |                 0.3062 |                     0.2027 |        -0.1961 |                -0.2550 |     0.6000 |             0.1105 |
| baseline              | trend_following |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4526 |                 0.3062 |                     0.1464 |        -0.1926 |                -0.2550 |     0.6000 |             0.0611 |
| baseline              | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4535 |                 0.3062 |                     0.1473 |        -0.1948 |                -0.2550 |     0.6000 |             0.0577 |
| reduced_exposure_mode | mixed_model     |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.4138 |                 0.3062 |                     0.1076 |        -0.1817 |                -0.2550 |     0.6000 |             0.0443 |
| reduced_exposure_mode | momentum_heavy  |                     3 | out_of_sample |       35 |            10 |         0.8571 |         0.4040 |                 0.3062 |                     0.0979 |        -0.1660 |                -0.2550 |     0.5429 |             0.0372 |
| baseline              | trend_following |                     3 | out_of_sample |       35 |            10 |         1.0000 |         0.3841 |                 0.3062 |                     0.0779 |        -0.1814 |                -0.2550 |     0.5714 |             0.0009 |
| reduced_exposure_mode | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3743 |                 0.3062 |                     0.0681 |        -0.1851 |                -0.2550 |     0.6000 |            -0.0021 |
| reduced_exposure_mode | trend_following |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3734 |                 0.3062 |                     0.0672 |        -0.1882 |                -0.2550 |     0.6000 |            -0.0091 |
| reduced_exposure_mode | low_volatility  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3585 |                 0.3062 |                     0.0523 |        -0.1737 |                -0.2550 |     0.5714 |            -0.0094 |
| baseline              | momentum_heavy  |                     3 | out_of_sample |       35 |            10 |         1.0000 |         0.4487 |                 0.3062 |                     0.1425 |        -0.2170 |                -0.2550 |     0.5429 |            -0.0200 |

## Regime Signal Coverage

- Total signal months: 99
- BIST100 below MA200 months: 23
- Below-MA200 rate: 23.23%
