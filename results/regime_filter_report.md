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
| baseline              |             2.0223 |                         0.4329 |            -0.2019 |                     0.2994 |                 0.3341 |                  1 |
| defensive_mode        |             1.9352 |                         0.3458 |            -0.2081 |                     0.1932 |                 0.2249 |                  1 |
| reduced_exposure_mode |             1.7545 |                         0.1652 |            -0.1946 |                     0.2533 |                 0.0810 |                  1 |
| cash_mode             |             1.5441 |                        -0.0453 |            -0.2027 |                     0.1960 |                -0.2176 |                  1 |

## Best Out-Of-Sample Combinations

| policy                | base_model      |   base_portfolio_size | period        |   months |   bear_months |   avg_exposure |   total_return |   bist100_total_return |   excess_return_vs_bist100 |   max_drawdown |   bist100_max_drawdown |   win_rate |   robustness_score |
|:----------------------|:----------------|----------------------:|:--------------|---------:|--------------:|---------------:|---------------:|-----------------------:|---------------------------:|---------------:|-----------------------:|-----------:|-------------------:|
| baseline              | mixed_model     |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.5116 |                 0.3057 |                     0.2059 |        -0.1961 |                -0.2550 |     0.6000 |             0.1137 |
| baseline              | trend_following |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4552 |                 0.3057 |                     0.1494 |        -0.1926 |                -0.2550 |     0.6000 |             0.0641 |
| baseline              | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4561 |                 0.3057 |                     0.1503 |        -0.1948 |                -0.2550 |     0.6000 |             0.0607 |
| reduced_exposure_mode | mixed_model     |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.4150 |                 0.3057 |                     0.1093 |        -0.1817 |                -0.2550 |     0.6000 |             0.0460 |
| reduced_exposure_mode | momentum_heavy  |                     3 | out_of_sample |       35 |            10 |         0.8571 |         0.4044 |                 0.3057 |                     0.0987 |        -0.1660 |                -0.2550 |     0.5429 |             0.0381 |
| baseline              | trend_following |                     3 | out_of_sample |       35 |            10 |         1.0000 |         0.3848 |                 0.3057 |                     0.0791 |        -0.1814 |                -0.2550 |     0.5714 |             0.0020 |
| reduced_exposure_mode | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3755 |                 0.3057 |                     0.0698 |        -0.1851 |                -0.2550 |     0.6000 |            -0.0005 |
| reduced_exposure_mode | trend_following |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3746 |                 0.3057 |                     0.0689 |        -0.1882 |                -0.2550 |     0.6000 |            -0.0074 |
| reduced_exposure_mode | low_volatility  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3583 |                 0.3057 |                     0.0525 |        -0.1737 |                -0.2550 |     0.5714 |            -0.0092 |
| baseline              | momentum_heavy  |                     3 | out_of_sample |       35 |            10 |         1.0000 |         0.4494 |                 0.3057 |                     0.1437 |        -0.2170 |                -0.2550 |     0.5429 |            -0.0188 |

## Regime Signal Coverage

- Total signal months: 99
- BIST100 below MA200 months: 23
- Below-MA200 rate: 23.23%
