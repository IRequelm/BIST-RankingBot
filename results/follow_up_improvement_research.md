# Follow-Up Improvement Research

This is research-only. Production follow-up tracking remains fixed and still reads reports/tracking_state.json.

## Policy Summary

| policy_id   | policy_name                   | frequency   |   portfolio_size | total_return   | benchmark_total_return   | cagr   | bist100_cagr   | excess_cagr   | monthly_win_rate_vs_bist100   | average_monthly_excess_return   | max_drawdown   |   average_monthly_turnover |   average_trades_per_month | transaction_cost_impact   | worst_underperformance_month   | worst_underperformance   | best_outperformance_month   | best_outperformance   |   intervals |
|:------------|:------------------------------|:------------|-----------------:|:---------------|:-------------------------|:-------|:---------------|:--------------|:------------------------------|:--------------------------------|:---------------|---------------------------:|---------------------------:|:--------------------------|:-------------------------------|:-------------------------|:----------------------------|:----------------------|------------:|
| A           | Current baseline monthly Top3 | monthly     |                3 | 53.90%         | 45.56%                   | 15.64% | 13.48%         | 2.15%         | 45.71%                        | 0.22%                           | -19.32%        |                    1.26667 |                    3.8     | 14.08%                    | 2024-04                        | -10.59%                  | 2025-04                     | 15.27%                |          36 |
| B           | Weekly rebalance Top3         | weekly      |                3 | -21.31%        | 45.56%                   | -7.76% | 13.48%         | -21.24%       | 41.67%                        | -1.59%                          | -42.18%        |                    3.06481 |                    9.19444 | 19.54%                    | 2024-03                        | -12.42%                  | 2025-03                     | 12.41%                |         155 |
| C           | Weekly rebalance Top5         | weekly      |                5 | 2.43%          | 45.56%                   | 0.81%  | 13.48%         | -12.67%       | 47.22%                        | -0.93%                          | -36.45%        |                    2.66111 |                   13.3056  | 21.67%                    | 2024-08                        | -9.16%                   | 2026-09                     | 6.85%                 |         155 |
| D           | Relative Strength Top3        | weekly      |                3 | -2.09%         | 45.56%                   | -0.71% | 13.48%         | -14.19%       | 41.67%                        | -1.05%                          | -39.97%        |                    4.19444 |                   12.5833  | 34.44%                    | 2026-02                        | -14.58%                  | 2026-08                     | 8.57%                 |         155 |
| E           | Benchmark-aware Top3          | weekly      |                3 | -13.70%        | 45.56%                   | -4.84% | 13.48%         | -18.33%       | 38.89%                        | -1.41%                          | -40.89%        |                    4.21296 |                   12.6389  | 30.56%                    | 2026-02                        | -11.73%                  | 2026-08                     | 8.57%                 |         155 |
| F           | Leadership Rotation Overlay   | weekly      |                3 | -15.98%        | 45.56%                   | -5.70% | 13.48%         | -19.18%       | 41.67%                        | -1.43%                          | -42.16%        |                    4.15741 |                   12.4722  | 29.34%                    | 2026-02                        | -11.73%                  | 2026-08                     | 8.44%                 |         155 |

## Decision

- Did weekly rebalance improve excess return? Recent yes, historical no, so rejected. Historical excess CAGR delta vs baseline: -23.39%; recent excess delta: 3.39%.
- Did relative strength improve excess return? Recent yes, historical no, so rejected. Historical excess CAGR delta vs baseline: -16.34%; recent excess delta: 19.83%.
- Did benchmark-aware selection improve excess return? Recent yes, historical no, so rejected. Historical excess CAGR delta vs baseline: -20.48%; recent excess delta: 13.71%.
- Did any policy beat BIST100 robustly? No under the current acceptance filter.
- Next paper-trading candidate: none. No policy passed both historical and recent acceptance criteria.
- Current one-month fixed hold should be kept for tracking, while weekly/relative-strength variants remain research-only.

## Acceptance Rule

A policy is only eligible if it improves both historical walk-forward excess return and the recent 2026-06 counterfactual excess return. Policies that only fix June 2026 are rejected.
