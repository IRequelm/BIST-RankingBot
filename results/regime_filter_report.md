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
| baseline              |             2.0197 |                         0.4360 |            -0.2019 |                     0.2915 |                 0.3372 |                  1 |
| defensive_mode        |             1.9331 |                         0.3494 |            -0.2081 |                     0.1870 |                 0.2286 |                  1 |
| reduced_exposure_mode |             1.7532 |                         0.1695 |            -0.1946 |                     0.2494 |                 0.0854 |                  1 |
| cash_mode             |             1.5441 |                        -0.0396 |            -0.2027 |                     0.1960 |                -0.2120 |                  1 |

## Best Out-Of-Sample Combinations

| policy                | base_model      |   base_portfolio_size | period        |   months |   bear_months |   avg_exposure |   total_return |   bist100_total_return |   excess_return_vs_bist100 |   max_drawdown |   bist100_max_drawdown |   win_rate |   robustness_score |
|:----------------------|:----------------|----------------------:|:--------------|---------:|--------------:|---------------:|---------------:|-----------------------:|---------------------------:|---------------:|-----------------------:|-----------:|-------------------:|
| baseline              | mixed_model     |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.5058 |                 0.2887 |                     0.2171 |        -0.1961 |                -0.2550 |     0.6000 |             0.1250 |
| baseline              | trend_following |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4496 |                 0.2887 |                     0.1609 |        -0.1926 |                -0.2550 |     0.6000 |             0.0756 |
| baseline              | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4505 |                 0.2887 |                     0.1618 |        -0.1948 |                -0.2550 |     0.6000 |             0.0722 |
| reduced_exposure_mode | mixed_model     |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.4123 |                 0.2887 |                     0.1236 |        -0.1817 |                -0.2550 |     0.6000 |             0.0603 |
| reduced_exposure_mode | momentum_heavy  |                     3 | out_of_sample |       35 |            10 |         0.8571 |         0.3966 |                 0.2887 |                     0.1080 |        -0.1660 |                -0.2550 |     0.5429 |             0.0473 |
| reduced_exposure_mode | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3729 |                 0.2887 |                     0.0842 |        -0.1851 |                -0.2550 |     0.6000 |             0.0139 |
| reduced_exposure_mode | trend_following |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3720 |                 0.2887 |                     0.0833 |        -0.1882 |                -0.2550 |     0.6000 |             0.0070 |
| reduced_exposure_mode | low_volatility  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3565 |                 0.2887 |                     0.0678 |        -0.1737 |                -0.2550 |     0.5714 |             0.0060 |
| baseline              | trend_following |                     3 | out_of_sample |       35 |            10 |         1.0000 |         0.3699 |                 0.2887 |                     0.0812 |        -0.1814 |                -0.2550 |     0.5714 |             0.0041 |
| baseline              | low_volatility  |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4332 |                 0.2887 |                     0.1445 |        -0.2209 |                -0.2550 |     0.5714 |            -0.0115 |

## Regime Signal Coverage

- Total signal months: 99
- BIST100 below MA200 months: 23
- Below-MA200 rate: 23.23%
