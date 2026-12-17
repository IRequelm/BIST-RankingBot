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
| baseline              |             2.0153 |                         0.4411 |            -0.2019 |                     0.2784 |                 0.3411 |                  1 |
| defensive_mode        |             1.9341 |                         0.3599 |            -0.2081 |                     0.1901 |                 0.2391 |                  1 |
| reduced_exposure_mode |             1.7511 |                         0.1769 |            -0.1946 |                     0.2430 |                 0.0915 |                  1 |
| cash_mode             |             1.5441 |                        -0.0301 |            -0.2027 |                     0.1960 |                -0.2025 |                  1 |

## Best Out-Of-Sample Combinations

| policy                | base_model      |   base_portfolio_size | period        |   months |   bear_months |   avg_exposure |   total_return |   bist100_total_return |   excess_return_vs_bist100 |   max_drawdown |   bist100_max_drawdown |   win_rate |   robustness_score |
|:----------------------|:----------------|----------------------:|:--------------|---------:|--------------:|---------------:|---------------:|-----------------------:|---------------------------:|---------------:|-----------------------:|-----------:|-------------------:|
| baseline              | mixed_model     |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4838 |                 0.2602 |                     0.2235 |        -0.1961 |                -0.2586 |     0.5714 |             0.1171 |
| reduced_exposure_mode | momentum_heavy  |                     3 | out_of_sample |       35 |            10 |         0.8571 |         0.3960 |                 0.2602 |                     0.1358 |        -0.1660 |                -0.2586 |     0.5429 |             0.0752 |
| baseline              | trend_following |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4284 |                 0.2602 |                     0.1682 |        -0.1926 |                -0.2586 |     0.5714 |             0.0686 |
| baseline              | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4293 |                 0.2602 |                     0.1691 |        -0.1948 |                -0.2586 |     0.5714 |             0.0651 |
| reduced_exposure_mode | mixed_model     |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.4020 |                 0.2602 |                     0.1417 |        -0.1817 |                -0.2586 |     0.5714 |             0.0641 |
| baseline              | trend_following |                     3 | out_of_sample |       35 |            10 |         1.0000 |         0.3687 |                 0.2602 |                     0.1085 |        -0.1814 |                -0.2586 |     0.5714 |             0.0314 |
| reduced_exposure_mode | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3628 |                 0.2602 |                     0.1026 |        -0.1851 |                -0.2586 |     0.5714 |             0.0180 |
| reduced_exposure_mode | low_volatility  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3491 |                 0.2602 |                     0.0888 |        -0.1737 |                -0.2586 |     0.5429 |             0.0128 |
| reduced_exposure_mode | trend_following |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3619 |                 0.2602 |                     0.1017 |        -0.1882 |                -0.2586 |     0.5714 |             0.0111 |
| baseline              | momentum_heavy  |                     3 | out_of_sample |       35 |            10 |         1.0000 |         0.4326 |                 0.2602 |                     0.1724 |        -0.2170 |                -0.2586 |     0.5429 |             0.0099 |

## Regime Signal Coverage

- Total signal months: 99
- BIST100 below MA200 months: 23
- Below-MA200 rate: 23.23%
