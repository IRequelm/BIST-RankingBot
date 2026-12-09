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
| baseline              |             1.9943 |                         0.4217 |            -0.2061 |                     0.2153 |                 0.3097 |                  1 |
| defensive_mode        |             1.9084 |                         0.3358 |            -0.2154 |                     0.1128 |                 0.1955 |                  1 |
| reduced_exposure_mode |             1.7407 |                         0.1682 |            -0.1951 |                     0.2119 |                 0.0781 |                  1 |
| cash_mode             |             1.5441 |                        -0.0285 |            -0.2027 |                     0.1960 |                -0.2008 |                  1 |

## Best Out-Of-Sample Combinations

| policy                | base_model      |   base_portfolio_size | period        |   months |   bear_months |   avg_exposure |   total_return |   bist100_total_return |   excess_return_vs_bist100 |   max_drawdown |   bist100_max_drawdown |   win_rate |   robustness_score |
|:----------------------|:----------------|----------------------:|:--------------|---------:|--------------:|---------------:|---------------:|-----------------------:|---------------------------:|---------------:|-----------------------:|-----------:|-------------------:|
| baseline              | mixed_model     |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4413 |                 0.2552 |                     0.1860 |        -0.1961 |                -0.2615 |     0.5714 |             0.0796 |
| reduced_exposure_mode | mixed_model     |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3820 |                 0.2552 |                     0.1267 |        -0.1817 |                -0.2615 |     0.5714 |             0.0491 |
| baseline              | trend_following |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.3875 |                 0.2552 |                     0.1322 |        -0.1959 |                -0.2615 |     0.5714 |             0.0261 |
| baseline              | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.3883 |                 0.2552 |                     0.1331 |        -0.1981 |                -0.2615 |     0.5714 |             0.0227 |
| reduced_exposure_mode | momentum_heavy  |                     3 | out_of_sample |       35 |            10 |         0.8571 |         0.3462 |                 0.2552 |                     0.0910 |        -0.1660 |                -0.2615 |     0.5143 |             0.0160 |
| reduced_exposure_mode | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3434 |                 0.2552 |                     0.0881 |        -0.1851 |                -0.2615 |     0.5714 |             0.0036 |
| reduced_exposure_mode | low_volatility  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3296 |                 0.2552 |                     0.0744 |        -0.1737 |                -0.2615 |     0.5429 |            -0.0016 |
| reduced_exposure_mode | trend_following |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3425 |                 0.2552 |                     0.0873 |        -0.1882 |                -0.2615 |     0.5714 |            -0.0033 |
| baseline              | low_volatility  |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.3765 |                 0.2552 |                     0.1213 |        -0.2209 |                -0.2615 |     0.5429 |            -0.0491 |
| reduced_exposure_mode | trend_following |                     3 | out_of_sample |       35 |            10 |         0.8571 |         0.2862 |                 0.2552 |                     0.0310 |        -0.1767 |                -0.2615 |     0.5429 |            -0.0510 |

## Regime Signal Coverage

- Total signal months: 99
- BIST100 below MA200 months: 23
- Below-MA200 rate: 23.23%
