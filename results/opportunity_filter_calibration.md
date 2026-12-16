# Opportunity Filter Calibration

## Finding

- Baseline model: trend_following Top3
- Current issue: the fixed 5% opportunity threshold allocates too much to CASH and hurts returns.
- Improvement tested: calibrated opportunity filters that keep cash support but use relative thresholds.
- Selected filter: fixed_2pct
- Decision: accepted
- Reason: Accepted because the selected filter materially improved out-of-sample return versus the current 5% threshold while preserving a drawdown improvement versus the full-invested baseline.

## Expected Return Distribution

| period        |    count |   mean |    std |     min |     10% |     20% |     25% |     30% |     40% |    50% |    60% |    75% |    80% |    90% |    max |
|:--------------|---------:|-------:|-------:|--------:|--------:|--------:|--------:|--------:|--------:|-------:|-------:|-------:|-------:|-------:|-------:|
| out_of_sample | 105.0000 | 0.0375 | 0.0408 | -0.0375 | -0.0072 |  0.0133 |  0.0185 |  0.0212 |  0.0274 | 0.0299 | 0.0382 | 0.0517 | 0.0608 | 0.0870 | 0.2095 |
| train         | 129.0000 | 0.0155 | 0.0348 | -0.0375 | -0.0262 | -0.0163 | -0.0142 | -0.0122 | -0.0045 | 0.0142 | 0.0239 | 0.0472 | 0.0475 | 0.0573 | 0.1788 |
| validation    |  72.0000 | 0.0247 | 0.0417 | -0.0479 | -0.0120 | -0.0070 | -0.0014 |  0.0015 |  0.0058 | 0.0233 | 0.0297 | 0.0442 | 0.0472 | 0.0793 | 0.1970 |

## Out-Of-Sample Comparison

| threshold               | period        |   months |   avg_cash_weight |   avg_qualified_count |   selection_score |   strategy_total_return |   bist100_total_return |   excess_return_over_benchmark |   strategy_max_drawdown |   bist100_max_drawdown |   win_rate |   return_vs_current_5pct |   drawdown_vs_baseline |
|:------------------------|:--------------|---------:|------------------:|----------------------:|------------------:|------------------------:|-----------------------:|-------------------------------:|------------------------:|-----------------------:|-----------:|-------------------------:|-----------------------:|
| percentile_positive_p10 | out_of_sample |       35 |            0.3619 |                1.9143 |           -0.0016 |                  0.4138 |                 0.2815 |                         0.1323 |                 -0.2027 |                -0.2550 |     0.5429 |                   0.2437 |                -0.0213 |
| percentile_positive_p20 | out_of_sample |       35 |            0.3619 |                1.9143 |           -0.0016 |                  0.4138 |                 0.2815 |                         0.1323 |                 -0.2027 |                -0.2550 |     0.5429 |                   0.2437 |                -0.0213 |
| percentile_positive_p30 | out_of_sample |       35 |            0.3619 |                1.9143 |           -0.0016 |                  0.4138 |                 0.2815 |                         0.1323 |                 -0.2027 |                -0.2550 |     0.5429 |                   0.2437 |                -0.0213 |
| percentile_positive_p40 | out_of_sample |       35 |            0.3619 |                1.9143 |           -0.0016 |                  0.4138 |                 0.2815 |                         0.1323 |                 -0.2027 |                -0.2550 |     0.5429 |                   0.2437 |                -0.0213 |
| percentile_positive_p50 | out_of_sample |       35 |            0.3619 |                1.9143 |           -0.0016 |                  0.4138 |                 0.2815 |                         0.1323 |                 -0.2027 |                -0.2550 |     0.5429 |                   0.2437 |                -0.0213 |
| top2_positive_est       | out_of_sample |       35 |            0.3619 |                1.9143 |           -0.0016 |                  0.4138 |                 0.2815 |                         0.1323 |                 -0.2027 |                -0.2550 |     0.5429 |                   0.2437 |                -0.0213 |
| percentile_p10          | out_of_sample |       35 |            0.3333 |                2.0000 |           -0.0578 |                  0.3766 |                 0.2815 |                         0.0952 |                 -0.2122 |                -0.2550 |     0.5429 |                   0.2065 |                -0.0308 |
| percentile_p20          | out_of_sample |       35 |            0.3333 |                2.0000 |           -0.0578 |                  0.3766 |                 0.2815 |                         0.0952 |                 -0.2122 |                -0.2550 |     0.5429 |                   0.2065 |                -0.0308 |
| percentile_p30          | out_of_sample |       35 |            0.3333 |                2.0000 |           -0.0578 |                  0.3766 |                 0.2815 |                         0.0952 |                 -0.2122 |                -0.2550 |     0.5429 |                   0.2065 |                -0.0308 |
| percentile_p40          | out_of_sample |       35 |            0.3333 |                2.0000 |           -0.0578 |                  0.3766 |                 0.2815 |                         0.0952 |                 -0.2122 |                -0.2550 |     0.5429 |                   0.2065 |                -0.0308 |
| percentile_p50          | out_of_sample |       35 |            0.3333 |                2.0000 |           -0.0578 |                  0.3766 |                 0.2815 |                         0.0952 |                 -0.2122 |                -0.2550 |     0.5429 |                   0.2065 |                -0.0308 |
| baseline_full_invested  | out_of_sample |       35 |            0.0000 |                3.0000 |            0.0102 |                  0.3687 |                 0.2815 |                         0.0873 |                 -0.1814 |                -0.2550 |     0.5714 |                   0.1986 |                 0.0000 |
| fixed_1pct              | out_of_sample |       35 |            0.2000 |                2.4000 |           -0.0449 |                  0.3678 |                 0.2815 |                         0.0863 |                 -0.1942 |                -0.2550 |     0.5143 |                   0.1977 |                -0.0128 |
| fixed_2pct              | out_of_sample |       35 |            0.2857 |                2.1429 |           -0.0743 |                  0.2647 |                 0.2815 |                        -0.0168 |                 -0.1502 |                -0.2550 |     0.4857 |                   0.0945 |                 0.0312 |
| fixed_0pct              | out_of_sample |       35 |            0.1524 |                2.5429 |           -0.2364 |                  0.1897 |                 0.2815 |                        -0.0917 |                 -0.2009 |                -0.2550 |     0.5143 |                   0.0196 |                -0.0195 |
| top3_positive_est       | out_of_sample |       35 |            0.1524 |                2.5429 |           -0.2364 |                  0.1897 |                 0.2815 |                        -0.0917 |                 -0.2009 |                -0.2550 |     0.5143 |                   0.0196 |                -0.0195 |
| current_fixed_5pct      | out_of_sample |       35 |            0.7333 |                0.8000 |           -0.0678 |                  0.1701 |                 0.2815 |                        -0.1114 |                 -0.0639 |                -0.2550 |     0.3429 |                   0.0000 |                 0.1175 |
| top1_positive_est       | out_of_sample |       35 |            0.6667 |                1.0000 |           -0.1590 |                  0.1458 |                 0.2815 |                        -0.1357 |                 -0.1331 |                -0.2550 |     0.4857 |                  -0.0243 |                 0.0483 |
| fixed_3pct              | out_of_sample |       35 |            0.5333 |                1.4000 |           -0.4108 |                 -0.0289 |                 0.2815 |                        -0.3104 |                 -0.1502 |                -0.2550 |     0.4000 |                  -0.1991 |                 0.0312 |

## Interpretation

The expected return estimator is noisy and has weak negative correlation with realized next-month returns. A fixed 5% threshold is above the median estimated return in most periods, so it over-allocates to CASH. A positive-floor percentile filter is more realistic: it rejects the weakest current opportunities while staying invested when the opportunity set is broadly positive.
