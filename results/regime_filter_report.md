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
| baseline              |             2.0236 |                         0.4350 |            -0.2019 |                     0.3031 |                 0.3362 |                  1 |
| defensive_mode        |             1.9363 |                         0.3477 |            -0.2081 |                     0.1966 |                 0.2269 |                  1 |
| reduced_exposure_mode |             1.7551 |                         0.1666 |            -0.1946 |                     0.2551 |                 0.0824 |                  1 |
| cash_mode             |             1.5441 |                        -0.0445 |            -0.2027 |                     0.1960 |                -0.2168 |                  1 |

## Best Out-Of-Sample Combinations

| policy                | base_model      |   base_portfolio_size | period        |   months |   bear_months |   avg_exposure |   total_return |   bist100_total_return |   excess_return_vs_bist100 |   max_drawdown |   bist100_max_drawdown |   win_rate |   robustness_score |
|:----------------------|:----------------|----------------------:|:--------------|---------:|--------------:|---------------:|---------------:|-----------------------:|---------------------------:|---------------:|-----------------------:|-----------:|-------------------:|
| baseline              | mixed_model     |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.5241 |                 0.3033 |                     0.2208 |        -0.1961 |                -0.2550 |     0.6000 |             0.1286 |
| baseline              | trend_following |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4672 |                 0.3033 |                     0.1639 |        -0.1926 |                -0.2550 |     0.6000 |             0.0786 |
| baseline              | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4681 |                 0.3033 |                     0.1648 |        -0.1948 |                -0.2550 |     0.6000 |             0.0752 |
| reduced_exposure_mode | mixed_model     |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.4209 |                 0.3033 |                     0.1176 |        -0.1817 |                -0.2550 |     0.6000 |             0.0543 |
| reduced_exposure_mode | momentum_heavy  |                     3 | out_of_sample |       35 |            10 |         0.8571 |         0.4032 |                 0.3033 |                     0.1000 |        -0.1660 |                -0.2550 |     0.5429 |             0.0393 |
| reduced_exposure_mode | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3812 |                 0.3033 |                     0.0779 |        -0.1851 |                -0.2550 |     0.6000 |             0.0077 |
| baseline              | trend_following |                     3 | out_of_sample |       35 |            10 |         1.0000 |         0.3825 |                 0.3033 |                     0.0793 |        -0.1814 |                -0.2550 |     0.5714 |             0.0022 |
| reduced_exposure_mode | trend_following |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3803 |                 0.3033 |                     0.0771 |        -0.1882 |                -0.2550 |     0.6000 |             0.0007 |
| reduced_exposure_mode | low_volatility  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3639 |                 0.3033 |                     0.0606 |        -0.1737 |                -0.2550 |     0.5714 |            -0.0012 |
| baseline              | low_volatility  |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4489 |                 0.3033 |                     0.1456 |        -0.2209 |                -0.2550 |     0.5714 |            -0.0105 |

## Regime Signal Coverage

- Total signal months: 99
- BIST100 below MA200 months: 23
- Below-MA200 rate: 23.23%
