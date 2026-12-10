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
| baseline              |             1.9960 |                         0.4177 |            -0.2056 |                     0.2204 |                 0.3067 |                  1 |
| defensive_mode        |             1.9079 |                         0.3296 |            -0.2157 |                     0.1114 |                 0.1887 |                  1 |
| reduced_exposure_mode |             1.7415 |                         0.1632 |            -0.1950 |                     0.2143 |                 0.0734 |                  1 |
| cash_mode             |             1.5441 |                        -0.0342 |            -0.2027 |                     0.1960 |                -0.2066 |                  1 |

## Best Out-Of-Sample Combinations

| policy                | base_model      |   base_portfolio_size | period        |   months |   bear_months |   avg_exposure |   total_return |   bist100_total_return |   excess_return_vs_bist100 |   max_drawdown |   bist100_max_drawdown |   win_rate |   robustness_score |
|:----------------------|:----------------|----------------------:|:--------------|---------:|--------------:|---------------:|---------------:|-----------------------:|---------------------------:|---------------:|-----------------------:|-----------:|-------------------:|
| baseline              | mixed_model     |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4542 |                 0.2725 |                     0.1816 |        -0.1961 |                -0.2550 |     0.5714 |             0.0752 |
| reduced_exposure_mode | mixed_model     |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3880 |                 0.2725 |                     0.1155 |        -0.1817 |                -0.2550 |     0.5714 |             0.0379 |
| baseline              | trend_following |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.3999 |                 0.2725 |                     0.1274 |        -0.1926 |                -0.2550 |     0.5714 |             0.0278 |
| baseline              | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4008 |                 0.2725 |                     0.1282 |        -0.1948 |                -0.2550 |     0.5714 |             0.0243 |
| reduced_exposure_mode | momentum_heavy  |                     3 | out_of_sample |       35 |            10 |         0.8571 |         0.3454 |                 0.2725 |                     0.0728 |        -0.1660 |                -0.2550 |     0.5143 |            -0.0021 |
| reduced_exposure_mode | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3493 |                 0.2725 |                     0.0767 |        -0.1851 |                -0.2550 |     0.5714 |            -0.0078 |
| reduced_exposure_mode | low_volatility  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3359 |                 0.2725 |                     0.0634 |        -0.1737 |                -0.2550 |     0.5429 |            -0.0126 |
| reduced_exposure_mode | trend_following |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3484 |                 0.2725 |                     0.0759 |        -0.1882 |                -0.2550 |     0.5714 |            -0.0147 |
| baseline              | low_volatility  |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.3898 |                 0.2725 |                     0.1173 |        -0.2209 |                -0.2550 |     0.5429 |            -0.0531 |
| reduced_exposure_mode | trend_following |                     3 | out_of_sample |       35 |            10 |         0.8571 |         0.2854 |                 0.2725 |                     0.0129 |        -0.1767 |                -0.2550 |     0.5429 |            -0.0691 |

## Regime Signal Coverage

- Total signal months: 99
- BIST100 below MA200 months: 23
- Below-MA200 rate: 23.23%
