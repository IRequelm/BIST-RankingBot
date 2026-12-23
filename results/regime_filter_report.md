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
| baseline              |             2.0271 |                         0.4375 |            -0.2019 |                     0.3136 |                 0.3387 |                  1 |
| defensive_mode        |             1.9415 |                         0.3520 |            -0.2081 |                     0.2122 |                 0.2311 |                  1 |
| reduced_exposure_mode |             1.7569 |                         0.1673 |            -0.1946 |                     0.2603 |                 0.0831 |                  1 |
| cash_mode             |             1.5441 |                        -0.0454 |            -0.2027 |                     0.1960 |                -0.2178 |                  1 |

## Best Out-Of-Sample Combinations

| policy                | base_model      |   base_portfolio_size | period        |   months |   bear_months |   avg_exposure |   total_return |   bist100_total_return |   excess_return_vs_bist100 |   max_drawdown |   bist100_max_drawdown |   win_rate |   robustness_score |
|:----------------------|:----------------|----------------------:|:--------------|---------:|--------------:|---------------:|---------------:|-----------------------:|---------------------------:|---------------:|-----------------------:|-----------:|-------------------:|
| baseline              | mixed_model     |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.5288 |                 0.3062 |                     0.2227 |        -0.1961 |                -0.2550 |     0.6000 |             0.1305 |
| baseline              | trend_following |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4718 |                 0.3062 |                     0.1656 |        -0.1926 |                -0.2550 |     0.6000 |             0.0803 |
| baseline              | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4727 |                 0.3062 |                     0.1665 |        -0.1948 |                -0.2550 |     0.6000 |             0.0769 |
| reduced_exposure_mode | mixed_model     |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.4231 |                 0.3062 |                     0.1170 |        -0.1817 |                -0.2550 |     0.6000 |             0.0537 |
| reduced_exposure_mode | momentum_heavy  |                     3 | out_of_sample |       35 |            10 |         0.8571 |         0.4120 |                 0.3062 |                     0.1059 |        -0.1660 |                -0.2550 |     0.5429 |             0.0452 |
| baseline              | trend_following |                     3 | out_of_sample |       35 |            10 |         1.0000 |         0.3994 |                 0.3062 |                     0.0933 |        -0.1814 |                -0.2550 |     0.5714 |             0.0162 |
| reduced_exposure_mode | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3834 |                 0.3062 |                     0.0772 |        -0.1851 |                -0.2550 |     0.6000 |             0.0070 |
| reduced_exposure_mode | trend_following |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3825 |                 0.3062 |                     0.0764 |        -0.1882 |                -0.2550 |     0.6000 |             0.0000 |
| reduced_exposure_mode | low_volatility  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3662 |                 0.3062 |                     0.0601 |        -0.1737 |                -0.2550 |     0.5714 |            -0.0017 |
| baseline              | momentum_heavy  |                     3 | out_of_sample |       35 |            10 |         1.0000 |         0.4647 |                 0.3062 |                     0.1586 |        -0.2170 |                -0.2550 |     0.5429 |            -0.0039 |

## Regime Signal Coverage

- Total signal months: 99
- BIST100 below MA200 months: 23
- Below-MA200 rate: 23.23%
