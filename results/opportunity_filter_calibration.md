# Opportunity Filter Calibration

## Finding

- Baseline model: trend_following Top3
- Current issue: the fixed 5% opportunity threshold allocates too much to CASH and hurts returns.
- Improvement tested: calibrated opportunity filters that keep cash support but use relative thresholds.
- Selected filter: n/a
- Decision: rejected
- Reason: No candidate passed the acceptance rule.

## Expected Return Distribution

| period        |    count |   mean |    std |     min |     10% |     20% |     25% |     30% |     40% |    50% |    60% |    75% |    80% |    90% |    max |
|:--------------|---------:|-------:|-------:|--------:|--------:|--------:|--------:|--------:|--------:|-------:|-------:|-------:|-------:|-------:|-------:|
| out_of_sample | 105.0000 | 0.0375 | 0.0408 | -0.0375 | -0.0072 |  0.0133 |  0.0185 |  0.0212 |  0.0274 | 0.0299 | 0.0382 | 0.0517 | 0.0608 | 0.0870 | 0.2095 |
| train         | 129.0000 | 0.0155 | 0.0348 | -0.0375 | -0.0262 | -0.0163 | -0.0142 | -0.0122 | -0.0045 | 0.0142 | 0.0239 | 0.0472 | 0.0475 | 0.0573 | 0.1788 |
| validation    |  72.0000 | 0.0247 | 0.0417 | -0.0479 | -0.0120 | -0.0070 | -0.0014 |  0.0015 |  0.0058 | 0.0233 | 0.0297 | 0.0442 | 0.0472 | 0.0793 | 0.1970 |

## Out-Of-Sample Comparison

| threshold               | period        |   months |   avg_cash_weight |   avg_qualified_count |   selection_score |   strategy_total_return |   bist100_total_return |   excess_return_over_benchmark |   strategy_max_drawdown |   bist100_max_drawdown |   win_rate |   return_vs_current_5pct |   drawdown_vs_baseline |
|:------------------------|:--------------|---------:|------------------:|----------------------:|------------------:|------------------------:|-----------------------:|-------------------------------:|------------------------:|-----------------------:|-----------:|-------------------------:|-----------------------:|
| percentile_positive_p10 | out_of_sample |       35 |            0.3619 |                1.9143 |           -0.0443 |                  0.3913 |                 0.2855 |                         0.1058 |                 -0.2036 |                -0.2550 |     0.5143 |                   0.2211 |                -0.0187 |
| percentile_positive_p20 | out_of_sample |       35 |            0.3619 |                1.9143 |           -0.0443 |                  0.3913 |                 0.2855 |                         0.1058 |                 -0.2036 |                -0.2550 |     0.5143 |                   0.2211 |                -0.0187 |
| percentile_positive_p30 | out_of_sample |       35 |            0.3619 |                1.9143 |           -0.0443 |                  0.3913 |                 0.2855 |                         0.1058 |                 -0.2036 |                -0.2550 |     0.5143 |                   0.2211 |                -0.0187 |
| percentile_positive_p40 | out_of_sample |       35 |            0.3619 |                1.9143 |           -0.0443 |                  0.3913 |                 0.2855 |                         0.1058 |                 -0.2036 |                -0.2550 |     0.5143 |                   0.2211 |                -0.0187 |
| percentile_positive_p50 | out_of_sample |       35 |            0.3619 |                1.9143 |           -0.0443 |                  0.3913 |                 0.2855 |                         0.1058 |                 -0.2036 |                -0.2550 |     0.5143 |                   0.2211 |                -0.0187 |
| top2_positive_est       | out_of_sample |       35 |            0.3619 |                1.9143 |           -0.0443 |                  0.3913 |                 0.2855 |                         0.1058 |                 -0.2036 |                -0.2550 |     0.5143 |                   0.2211 |                -0.0187 |
| percentile_p10          | out_of_sample |       35 |            0.3333 |                2.0000 |           -0.0999 |                  0.3547 |                 0.2855 |                         0.0692 |                 -0.2131 |                -0.2550 |     0.5143 |                   0.1846 |                -0.0283 |
| percentile_p20          | out_of_sample |       35 |            0.3333 |                2.0000 |           -0.0999 |                  0.3547 |                 0.2855 |                         0.0692 |                 -0.2131 |                -0.2550 |     0.5143 |                   0.1846 |                -0.0283 |
| percentile_p30          | out_of_sample |       35 |            0.3333 |                2.0000 |           -0.0999 |                  0.3547 |                 0.2855 |                         0.0692 |                 -0.2131 |                -0.2550 |     0.5143 |                   0.1846 |                -0.0283 |
| percentile_p40          | out_of_sample |       35 |            0.3333 |                2.0000 |           -0.0999 |                  0.3547 |                 0.2855 |                         0.0692 |                 -0.2131 |                -0.2550 |     0.5143 |                   0.1846 |                -0.0283 |
| percentile_p50          | out_of_sample |       35 |            0.3333 |                2.0000 |           -0.0999 |                  0.3547 |                 0.2855 |                         0.0692 |                 -0.2131 |                -0.2550 |     0.5143 |                   0.1846 |                -0.0283 |
| baseline_full_invested  | out_of_sample |       35 |            0.0000 |                3.0000 |           -0.0804 |                  0.3034 |                 0.2855 |                         0.0179 |                 -0.1849 |                -0.2550 |     0.5429 |                   0.1333 |                 0.0000 |
| fixed_1pct              | out_of_sample |       35 |            0.2000 |                2.4000 |           -0.1285 |                  0.3025 |                 0.2855 |                         0.0170 |                 -0.1942 |                -0.2550 |     0.4857 |                   0.1324 |                -0.0093 |
| fixed_2pct              | out_of_sample |       35 |            0.2857 |                2.1429 |           -0.1530 |                  0.2043 |                 0.2855 |                        -0.0812 |                 -0.1502 |                -0.2550 |     0.4571 |                   0.0342 |                 0.0347 |
| current_fixed_5pct      | out_of_sample |       35 |            0.7333 |                0.8000 |           -0.0718 |                  0.1701 |                 0.2855 |                        -0.1154 |                 -0.0639 |                -0.2550 |     0.3429 |                   0.0000 |                 0.1209 |
| top1_positive_est       | out_of_sample |       35 |            0.6667 |                1.0000 |           -0.1569 |                  0.1518 |                 0.2855 |                        -0.1337 |                 -0.1331 |                -0.2550 |     0.4857 |                  -0.0183 |                 0.0518 |
| fixed_0pct              | out_of_sample |       35 |            0.1524 |                2.5429 |           -0.3183 |                  0.1330 |                 0.2855 |                        -0.1525 |                 -0.2043 |                -0.2550 |     0.4857 |                  -0.0372 |                -0.0194 |
| top3_positive_est       | out_of_sample |       35 |            0.1524 |                2.5429 |           -0.3183 |                  0.1330 |                 0.2855 |                        -0.1525 |                 -0.2043 |                -0.2550 |     0.4857 |                  -0.0372 |                -0.0194 |
| fixed_3pct              | out_of_sample |       35 |            0.5333 |                1.4000 |           -0.4097 |                 -0.0238 |                 0.2855 |                        -0.3093 |                 -0.1502 |                -0.2550 |     0.4000 |                  -0.1939 |                 0.0347 |

## Interpretation

The expected return estimator is noisy and has weak negative correlation with realized next-month returns. A fixed 5% threshold is above the median estimated return in most periods, so it over-allocates to CASH. A positive-floor percentile filter is more realistic: it rejects the weakest current opportunities while staying invested when the opportunity set is broadly positive.
