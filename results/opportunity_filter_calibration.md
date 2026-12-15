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
| percentile_positive_p10 | out_of_sample |       35 |            0.3619 |                1.9143 |           -0.0069 |                  0.4084 |                 0.2815 |                         0.1270 |                 -0.2027 |                -0.2550 |     0.5429 |                   0.2383 |                -0.0213 |
| percentile_positive_p20 | out_of_sample |       35 |            0.3619 |                1.9143 |           -0.0069 |                  0.4084 |                 0.2815 |                         0.1270 |                 -0.2027 |                -0.2550 |     0.5429 |                   0.2383 |                -0.0213 |
| percentile_positive_p30 | out_of_sample |       35 |            0.3619 |                1.9143 |           -0.0069 |                  0.4084 |                 0.2815 |                         0.1270 |                 -0.2027 |                -0.2550 |     0.5429 |                   0.2383 |                -0.0213 |
| percentile_positive_p40 | out_of_sample |       35 |            0.3619 |                1.9143 |           -0.0069 |                  0.4084 |                 0.2815 |                         0.1270 |                 -0.2027 |                -0.2550 |     0.5429 |                   0.2383 |                -0.0213 |
| percentile_positive_p50 | out_of_sample |       35 |            0.3619 |                1.9143 |           -0.0069 |                  0.4084 |                 0.2815 |                         0.1270 |                 -0.2027 |                -0.2550 |     0.5429 |                   0.2383 |                -0.0213 |
| top2_positive_est       | out_of_sample |       35 |            0.3619 |                1.9143 |           -0.0069 |                  0.4084 |                 0.2815 |                         0.1270 |                 -0.2027 |                -0.2550 |     0.5429 |                   0.2383 |                -0.0213 |
| percentile_p10          | out_of_sample |       35 |            0.3333 |                2.0000 |           -0.0630 |                  0.3715 |                 0.2815 |                         0.0900 |                 -0.2122 |                -0.2550 |     0.5429 |                   0.2013 |                -0.0308 |
| percentile_p20          | out_of_sample |       35 |            0.3333 |                2.0000 |           -0.0630 |                  0.3715 |                 0.2815 |                         0.0900 |                 -0.2122 |                -0.2550 |     0.5429 |                   0.2013 |                -0.0308 |
| percentile_p30          | out_of_sample |       35 |            0.3333 |                2.0000 |           -0.0630 |                  0.3715 |                 0.2815 |                         0.0900 |                 -0.2122 |                -0.2550 |     0.5429 |                   0.2013 |                -0.0308 |
| percentile_p40          | out_of_sample |       35 |            0.3333 |                2.0000 |           -0.0630 |                  0.3715 |                 0.2815 |                         0.0900 |                 -0.2122 |                -0.2550 |     0.5429 |                   0.2013 |                -0.0308 |
| percentile_p50          | out_of_sample |       35 |            0.3333 |                2.0000 |           -0.0630 |                  0.3715 |                 0.2815 |                         0.0900 |                 -0.2122 |                -0.2550 |     0.5429 |                   0.2013 |                -0.0308 |
| baseline_full_invested  | out_of_sample |       35 |            0.0000 |                3.0000 |           -0.0127 |                  0.3458 |                 0.2815 |                         0.0644 |                 -0.1814 |                -0.2550 |     0.5714 |                   0.1757 |                 0.0000 |
| fixed_1pct              | out_of_sample |       35 |            0.2000 |                2.4000 |           -0.0678 |                  0.3449 |                 0.2815 |                         0.0634 |                 -0.1942 |                -0.2550 |     0.5143 |                   0.1748 |                -0.0128 |
| fixed_2pct              | out_of_sample |       35 |            0.2857 |                2.1429 |           -0.0955 |                  0.2435 |                 0.2815 |                        -0.0380 |                 -0.1502 |                -0.2550 |     0.4857 |                   0.0734 |                 0.0312 |
| current_fixed_5pct      | out_of_sample |       35 |            0.7333 |                0.8000 |           -0.0678 |                  0.1701 |                 0.2815 |                        -0.1114 |                 -0.0639 |                -0.2550 |     0.3429 |                   0.0000 |                 0.1175 |
| fixed_0pct              | out_of_sample |       35 |            0.1524 |                2.5429 |           -0.2563 |                  0.1698 |                 0.2815 |                        -0.1117 |                 -0.2009 |                -0.2550 |     0.5143 |                  -0.0003 |                -0.0195 |
| top3_positive_est       | out_of_sample |       35 |            0.1524 |                2.5429 |           -0.2563 |                  0.1698 |                 0.2815 |                        -0.1117 |                 -0.2009 |                -0.2550 |     0.5143 |                  -0.0003 |                -0.0195 |
| top1_positive_est       | out_of_sample |       35 |            0.6667 |                1.0000 |           -0.1576 |                  0.1472 |                 0.2815 |                        -0.1343 |                 -0.1331 |                -0.2550 |     0.4857 |                  -0.0229 |                 0.0483 |
| fixed_3pct              | out_of_sample |       35 |            0.5333 |                1.4000 |           -0.4096 |                 -0.0278 |                 0.2815 |                        -0.3093 |                 -0.1502 |                -0.2550 |     0.4000 |                  -0.1979 |                 0.0312 |

## Interpretation

The expected return estimator is noisy and has weak negative correlation with realized next-month returns. A fixed 5% threshold is above the median estimated return in most periods, so it over-allocates to CASH. A positive-floor percentile filter is more realistic: it rejects the weakest current opportunities while staying invested when the opportunity set is broadly positive.
