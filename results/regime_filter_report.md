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
| baseline              |             1.9946 |                         0.4210 |            -0.2061 |                     0.2161 |                 0.3089 |                  1 |
| defensive_mode        |             1.9073 |                         0.3337 |            -0.2161 |                     0.1097 |                 0.1921 |                  1 |
| reduced_exposure_mode |             1.7408 |                         0.1672 |            -0.1952 |                     0.2123 |                 0.0770 |                  1 |
| cash_mode             |             1.5441 |                        -0.0295 |            -0.2027 |                     0.1960 |                -0.2019 |                  1 |

## Best Out-Of-Sample Combinations

| policy                | base_model      |   base_portfolio_size | period        |   months |   bear_months |   avg_exposure |   total_return |   bist100_total_return |   excess_return_vs_bist100 |   max_drawdown |   bist100_max_drawdown |   win_rate |   robustness_score |
|:----------------------|:----------------|----------------------:|:--------------|---------:|--------------:|---------------:|---------------:|-----------------------:|---------------------------:|---------------:|-----------------------:|-----------:|-------------------:|
| baseline              | mixed_model     |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4451 |                 0.2584 |                     0.1867 |        -0.1961 |                -0.2597 |     0.5714 |             0.0802 |
| reduced_exposure_mode | mixed_model     |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3838 |                 0.2584 |                     0.1254 |        -0.1817 |                -0.2597 |     0.5714 |             0.0478 |
| baseline              | trend_following |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.3912 |                 0.2584 |                     0.1328 |        -0.1938 |                -0.2597 |     0.5714 |             0.0309 |
| baseline              | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.3921 |                 0.2584 |                     0.1336 |        -0.1959 |                -0.2597 |     0.5714 |             0.0275 |
| reduced_exposure_mode | momentum_heavy  |                     3 | out_of_sample |       35 |            10 |         0.8571 |         0.3480 |                 0.2584 |                     0.0895 |        -0.1660 |                -0.2597 |     0.5143 |             0.0146 |
| reduced_exposure_mode | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3451 |                 0.2584 |                     0.0867 |        -0.1851 |                -0.2597 |     0.5714 |             0.0022 |
| reduced_exposure_mode | low_volatility  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3310 |                 0.2584 |                     0.0726 |        -0.1737 |                -0.2597 |     0.5429 |            -0.0035 |
| reduced_exposure_mode | trend_following |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3443 |                 0.2584 |                     0.0859 |        -0.1882 |                -0.2597 |     0.5714 |            -0.0048 |
| baseline              | low_volatility  |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.3794 |                 0.2584 |                     0.1210 |        -0.2209 |                -0.2597 |     0.5429 |            -0.0494 |
| reduced_exposure_mode | trend_following |                     3 | out_of_sample |       35 |            10 |         0.8571 |         0.2879 |                 0.2584 |                     0.0295 |        -0.1767 |                -0.2597 |     0.5429 |            -0.0525 |

## Regime Signal Coverage

- Total signal months: 99
- BIST100 below MA200 months: 23
- Below-MA200 rate: 23.23%
