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
| baseline              |             2.0024 |                         0.4230 |            -0.2031 |                     0.2396 |                 0.3182 |                  1 |
| defensive_mode        |             1.9134 |                         0.3340 |            -0.2123 |                     0.1278 |                 0.1998 |                  1 |
| reduced_exposure_mode |             1.7447 |                         0.1653 |            -0.1946 |                     0.2238 |                 0.0776 |                  1 |
| cash_mode             |             1.5441 |                        -0.0353 |            -0.2027 |                     0.1960 |                -0.2076 |                  1 |

## Best Out-Of-Sample Combinations

| policy                | base_model      |   base_portfolio_size | period        |   months |   bear_months |   avg_exposure |   total_return |   bist100_total_return |   excess_return_vs_bist100 |   max_drawdown |   bist100_max_drawdown |   win_rate |   robustness_score |
|:----------------------|:----------------|----------------------:|:--------------|---------:|--------------:|---------------:|---------------:|-----------------------:|---------------------------:|---------------:|-----------------------:|-----------:|-------------------:|
| baseline              | mixed_model     |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4684 |                 0.2757 |                     0.1927 |        -0.1961 |                -0.2550 |     0.5714 |             0.0862 |
| reduced_exposure_mode | mixed_model     |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3947 |                 0.2757 |                     0.1190 |        -0.1817 |                -0.2550 |     0.5714 |             0.0414 |
| baseline              | trend_following |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4136 |                 0.2757 |                     0.1379 |        -0.1926 |                -0.2550 |     0.5714 |             0.0383 |
| baseline              | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4145 |                 0.2757 |                     0.1388 |        -0.1948 |                -0.2550 |     0.5714 |             0.0348 |
| reduced_exposure_mode | momentum_heavy  |                     3 | out_of_sample |       35 |            10 |         0.8571 |         0.3550 |                 0.2757 |                     0.0793 |        -0.1660 |                -0.2550 |     0.5143 |             0.0044 |
| reduced_exposure_mode | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3558 |                 0.2757 |                     0.0800 |        -0.1851 |                -0.2550 |     0.5714 |            -0.0045 |
| reduced_exposure_mode | low_volatility  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3422 |                 0.2757 |                     0.0665 |        -0.1737 |                -0.2550 |     0.5429 |            -0.0095 |
| reduced_exposure_mode | trend_following |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3549 |                 0.2757 |                     0.0792 |        -0.1882 |                -0.2550 |     0.5714 |            -0.0114 |
| baseline              | low_volatility  |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4032 |                 0.2757 |                     0.1274 |        -0.2209 |                -0.2550 |     0.5429 |            -0.0429 |
| reduced_exposure_mode | trend_following |                     3 | out_of_sample |       35 |            10 |         0.8571 |         0.2946 |                 0.2757 |                     0.0189 |        -0.1767 |                -0.2550 |     0.5429 |            -0.0631 |

## Regime Signal Coverage

- Total signal months: 99
- BIST100 below MA200 months: 23
- Below-MA200 rate: 23.23%
