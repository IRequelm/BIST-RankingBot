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
| baseline              |             2.0163 |                         0.4303 |            -0.2019 |                     0.2814 |                 0.3302 |                  1 |
| defensive_mode        |             1.9322 |                         0.3461 |            -0.2081 |                     0.1842 |                 0.2253 |                  1 |
| reduced_exposure_mode |             1.7516 |                         0.1655 |            -0.1946 |                     0.2445 |                 0.0801 |                  1 |
| cash_mode             |             1.5441 |                        -0.0420 |            -0.2027 |                     0.1960 |                -0.2143 |                  1 |

## Best Out-Of-Sample Combinations

| policy                | base_model      |   base_portfolio_size | period        |   months |   bear_months |   avg_exposure |   total_return |   bist100_total_return |   excess_return_vs_bist100 |   max_drawdown |   bist100_max_drawdown |   win_rate |   robustness_score |
|:----------------------|:----------------|----------------------:|:--------------|---------:|--------------:|---------------:|---------------:|-----------------------:|---------------------------:|---------------:|-----------------------:|-----------:|-------------------:|
| baseline              | mixed_model     |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4891 |                 0.2958 |                     0.1933 |        -0.1961 |                -0.2550 |     0.5714 |             0.0868 |
| baseline              | trend_following |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4335 |                 0.2958 |                     0.1377 |        -0.1926 |                -0.2550 |     0.5714 |             0.0381 |
| reduced_exposure_mode | momentum_heavy  |                     3 | out_of_sample |       35 |            10 |         0.8571 |         0.3939 |                 0.2958 |                     0.0981 |        -0.1660 |                -0.2550 |     0.5429 |             0.0375 |
| baseline              | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4344 |                 0.2958 |                     0.1386 |        -0.1948 |                -0.2550 |     0.5714 |             0.0347 |
| reduced_exposure_mode | mixed_model     |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.4044 |                 0.2958 |                     0.1086 |        -0.1817 |                -0.2550 |     0.5714 |             0.0311 |
| baseline              | trend_following |                     3 | out_of_sample |       35 |            10 |         1.0000 |         0.3647 |                 0.2958 |                     0.0689 |        -0.1814 |                -0.2550 |     0.5714 |            -0.0082 |
| reduced_exposure_mode | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3652 |                 0.2958 |                     0.0694 |        -0.1851 |                -0.2550 |     0.5714 |            -0.0151 |
| reduced_exposure_mode | low_volatility  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3506 |                 0.2958 |                     0.0548 |        -0.1737 |                -0.2550 |     0.5429 |            -0.0212 |
| reduced_exposure_mode | trend_following |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3644 |                 0.2958 |                     0.0685 |        -0.1882 |                -0.2550 |     0.5714 |            -0.0221 |
| baseline              | momentum_heavy  |                     3 | out_of_sample |       35 |            10 |         1.0000 |         0.4284 |                 0.2958 |                     0.1326 |        -0.2170 |                -0.2550 |     0.5429 |            -0.0299 |

## Regime Signal Coverage

- Total signal months: 99
- BIST100 below MA200 months: 23
- Below-MA200 rate: 23.23%
