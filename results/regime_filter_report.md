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
| baseline              |             2.0386 |                         0.4230 |            -0.2019 |                     0.3482 |                 0.3242 |                  1 |
| defensive_mode        |             1.9475 |                         0.3319 |            -0.2081 |                     0.2302 |                 0.2111 |                  1 |
| reduced_exposure_mode |             1.7625 |                         0.1469 |            -0.1946 |                     0.2771 |                 0.0627 |                  1 |
| cash_mode             |             1.5441 |                        -0.0715 |            -0.2027 |                     0.1960 |                -0.2455 |                  1 |

## Best Out-Of-Sample Combinations

| policy                | base_model      |   base_portfolio_size | period        |   months |   bear_months |   avg_exposure |   total_return |   bist100_total_return |   excess_return_vs_bist100 |   max_drawdown |   bist100_max_drawdown |   win_rate |   robustness_score |
|:----------------------|:----------------|----------------------:|:--------------|---------:|--------------:|---------------:|---------------:|-----------------------:|---------------------------:|---------------:|-----------------------:|-----------:|-------------------:|
| baseline              | mixed_model     |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.5947 |                 0.3844 |                     0.2104 |        -0.1961 |                -0.2550 |     0.6000 |             0.1182 |
| baseline              | trend_following |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.5352 |                 0.3844 |                     0.1508 |        -0.1926 |                -0.2550 |     0.6000 |             0.0656 |
| baseline              | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.5362 |                 0.3844 |                     0.1518 |        -0.1948 |                -0.2550 |     0.6000 |             0.0622 |
| reduced_exposure_mode | mixed_model     |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.4541 |                 0.3844 |                     0.0698 |        -0.1817 |                -0.2550 |     0.6000 |             0.0065 |
| baseline              | low_volatility  |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.5154 |                 0.3844 |                     0.1311 |        -0.2209 |                -0.2550 |     0.5714 |            -0.0250 |
| reduced_exposure_mode | momentum_heavy  |                     3 | out_of_sample |       35 |            10 |         0.8571 |         0.4159 |                 0.3844 |                     0.0315 |        -0.1660 |                -0.2550 |     0.5429 |            -0.0291 |
| reduced_exposure_mode | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.4135 |                 0.3844 |                     0.0291 |        -0.1851 |                -0.2550 |     0.6000 |            -0.0411 |
| reduced_exposure_mode | trend_following |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.4126 |                 0.3844 |                     0.0283 |        -0.1882 |                -0.2550 |     0.6000 |            -0.0481 |
| reduced_exposure_mode | low_volatility  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3954 |                 0.3844 |                     0.0110 |        -0.1737 |                -0.2550 |     0.5714 |            -0.0507 |
| baseline              | trend_following |                     3 | out_of_sample |       35 |            10 |         1.0000 |         0.4068 |                 0.3844 |                     0.0224 |        -0.1814 |                -0.2550 |     0.5714 |            -0.0546 |

## Regime Signal Coverage

- Total signal months: 99
- BIST100 below MA200 months: 23
- Below-MA200 rate: 23.23%
