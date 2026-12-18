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
| baseline              |             2.0085 |                         0.4271 |            -0.2023 |                     0.2580 |                 0.3251 |                  1 |
| defensive_mode        |             1.9250 |                         0.3436 |            -0.2081 |                     0.1628 |                 0.2228 |                  1 |
| reduced_exposure_mode |             1.7478 |                         0.1663 |            -0.1946 |                     0.2330 |                 0.0798 |                  1 |
| cash_mode             |             1.5441 |                        -0.0373 |            -0.2027 |                     0.1960 |                -0.2097 |                  1 |

## Best Out-Of-Sample Combinations

| policy                | base_model      |   base_portfolio_size | period        |   months |   bear_months |   avg_exposure |   total_return |   bist100_total_return |   excess_return_vs_bist100 |   max_drawdown |   bist100_max_drawdown |   win_rate |   robustness_score |
|:----------------------|:----------------|----------------------:|:--------------|---------:|--------------:|---------------:|---------------:|-----------------------:|---------------------------:|---------------:|-----------------------:|-----------:|-------------------:|
| baseline              | mixed_model     |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4598 |                 0.2819 |                     0.1779 |        -0.1961 |                -0.2550 |     0.5714 |             0.0714 |
| reduced_exposure_mode | momentum_heavy  |                     3 | out_of_sample |       35 |            10 |         0.8571 |         0.3823 |                 0.2819 |                     0.1004 |        -0.1660 |                -0.2550 |     0.5429 |             0.0398 |
| reduced_exposure_mode | mixed_model     |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3907 |                 0.2819 |                     0.1088 |        -0.1817 |                -0.2550 |     0.5714 |             0.0312 |
| baseline              | trend_following |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4053 |                 0.2819 |                     0.1234 |        -0.1926 |                -0.2550 |     0.5714 |             0.0239 |
| baseline              | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4062 |                 0.2819 |                     0.1243 |        -0.1948 |                -0.2550 |     0.5714 |             0.0204 |
| reduced_exposure_mode | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3518 |                 0.2819 |                     0.0700 |        -0.1851 |                -0.2550 |     0.5714 |            -0.0146 |
| baseline              | trend_following |                     3 | out_of_sample |       35 |            10 |         1.0000 |         0.3423 |                 0.2819 |                     0.0604 |        -0.1814 |                -0.2550 |     0.5714 |            -0.0166 |
| reduced_exposure_mode | low_volatility  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3386 |                 0.2819 |                     0.0568 |        -0.1737 |                -0.2550 |     0.5429 |            -0.0193 |
| reduced_exposure_mode | trend_following |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3510 |                 0.2819 |                     0.0691 |        -0.1882 |                -0.2550 |     0.5714 |            -0.0215 |
| reduced_exposure_mode | trend_following |                     3 | out_of_sample |       35 |            10 |         0.8571 |         0.3206 |                 0.2819 |                     0.0388 |        -0.1767 |                -0.2550 |     0.5714 |            -0.0289 |

## Regime Signal Coverage

- Total signal months: 99
- BIST100 below MA200 months: 23
- Below-MA200 rate: 23.23%
