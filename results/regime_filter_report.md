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
| baseline              |             2.0087 |                         0.4274 |            -0.2020 |                     0.2586 |                 0.3272 |                  1 |
| defensive_mode        |             1.9214 |                         0.3401 |            -0.2081 |                     0.1520 |                 0.2193 |                  1 |
| reduced_exposure_mode |             1.7478 |                         0.1665 |            -0.1946 |                     0.2331 |                 0.0810 |                  1 |
| cash_mode             |             1.5441 |                        -0.0372 |            -0.2027 |                     0.1960 |                -0.2096 |                  1 |

## Best Out-Of-Sample Combinations

| policy                | base_model      |   base_portfolio_size | period        |   months |   bear_months |   avg_exposure |   total_return |   bist100_total_return |   excess_return_vs_bist100 |   max_drawdown |   bist100_max_drawdown |   win_rate |   robustness_score |
|:----------------------|:----------------|----------------------:|:--------------|---------:|--------------:|---------------:|---------------:|-----------------------:|---------------------------:|---------------:|-----------------------:|-----------:|-------------------:|
| baseline              | mixed_model     |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.5039 |                 0.2815 |                     0.2224 |        -0.1961 |                -0.2550 |     0.6000 |             0.1302 |
| baseline              | trend_following |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4478 |                 0.2815 |                     0.1663 |        -0.1926 |                -0.2550 |     0.6000 |             0.0810 |
| baseline              | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4487 |                 0.2815 |                     0.1672 |        -0.1948 |                -0.2550 |     0.6000 |             0.0775 |
| reduced_exposure_mode | mixed_model     |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.4114 |                 0.2815 |                     0.1299 |        -0.1817 |                -0.2550 |     0.6000 |             0.0666 |
| reduced_exposure_mode | momentum_heavy  |                     3 | out_of_sample |       35 |            10 |         0.8571 |         0.3678 |                 0.2815 |                     0.0864 |        -0.1660 |                -0.2550 |     0.5429 |             0.0257 |
| reduced_exposure_mode | momentum_heavy  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3720 |                 0.2815 |                     0.0905 |        -0.1851 |                -0.2550 |     0.6000 |             0.0203 |
| reduced_exposure_mode | low_volatility  |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3583 |                 0.2815 |                     0.0768 |        -0.1737 |                -0.2550 |     0.5714 |             0.0151 |
| reduced_exposure_mode | trend_following |                    15 | out_of_sample |       35 |            10 |         0.8571 |         0.3711 |                 0.2815 |                     0.0896 |        -0.1882 |                -0.2550 |     0.6000 |             0.0133 |
| baseline              | low_volatility  |                    15 | out_of_sample |       35 |            10 |         1.0000 |         0.4371 |                 0.2815 |                     0.1556 |        -0.2209 |                -0.2550 |     0.5714 |            -0.0004 |
| reduced_exposure_mode | trend_following |                     3 | out_of_sample |       35 |            10 |         0.8571 |         0.3069 |                 0.2815 |                     0.0254 |        -0.1767 |                -0.2550 |     0.5714 |            -0.0423 |

## Regime Signal Coverage

- Total signal months: 99
- BIST100 below MA200 months: 23
- Below-MA200 rate: 23.23%
