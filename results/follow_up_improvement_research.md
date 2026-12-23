# Follow-Up Improvement Research

This is research-only. Production follow-up tracking remains fixed and still reads reports/tracking_state.json.

## Policy Summary

| policy_id   | policy_name                   | frequency   |   portfolio_size | total_return   | benchmark_total_return   | cagr   | bist100_cagr   | excess_cagr   | monthly_win_rate_vs_bist100   | average_monthly_excess_return   | max_drawdown   |   average_monthly_turnover |   average_trades_per_month | transaction_cost_impact   | worst_underperformance_month   | worst_underperformance   | best_outperformance_month   | best_outperformance   |   intervals |
|:------------|:------------------------------|:------------|-----------------:|:---------------|:-------------------------|:-------|:---------------|:--------------|:------------------------------|:--------------------------------|:---------------|---------------------------:|---------------------------:|:--------------------------|:-------------------------------|:-------------------------|:----------------------------|:----------------------|------------:|
| A           | Current baseline monthly Top3 | monthly     |                3 | 55.62%         | 45.56%                   | 16.07% | 13.48%         | 2.58%         | 45.71%                        | 0.26%                           | -19.32%        |                    1.26667 |                    3.8     | 14.23%                    | 2024-04                        | -10.59%                  | 2025-04                     | 15.27%                |          36 |
| B           | Weekly rebalance Top3         | weekly      |                3 | -20.10%        | 45.56%                   | -7.28% | 13.48%         | -20.77%       | 41.67%                        | -1.54%                          | -42.18%        |                    3.06481 |                    9.19444 | 19.84%                    | 2024-03                        | -12.42%                  | 2025-03                     | 12.41%                |         155 |
| C           | Weekly rebalance Top5         | weekly      |                5 | 3.65%          | 45.56%                   | 1.22%  | 13.48%         | -12.27%       | 47.22%                        | -0.90%                          | -36.45%        |                    2.66111 |                   13.3056  | 21.93%                    | 2024-08                        | -9.16%                   | 2026-09                     | 6.85%                 |         155 |
| D           | Relative Strength Top3        | weekly      |                3 | -0.65%         | 45.56%                   | -0.22% | 13.48%         | -13.70%       | 41.67%                        | -1.01%                          | -39.97%        |                    4.19444 |                   12.5833  | 34.95%                    | 2026-02                        | -14.58%                  | 2026-08                     | 8.57%                 |         155 |
| E           | Benchmark-aware Top3          | weekly      |                3 | -12.42%        | 45.56%                   | -4.37% | 13.48%         | -17.86%       | 38.89%                        | -1.37%                          | -40.89%        |                    4.21296 |                   12.6389  | 31.01%                    | 2026-02                        | -11.73%                  | 2026-08                     | 8.57%                 |         155 |
| F           | Leadership Rotation Overlay   | weekly      |                3 | -14.75%        | 45.56%                   | -5.23% | 13.48%         | -18.72%       | 41.67%                        | -1.39%                          | -42.16%        |                    4.15741 |                   12.4722  | 29.77%                    | 2026-02                        | -11.73%                  | 2026-08                     | 8.44%                 |         155 |

## Decision

- Did weekly rebalance improve excess return? Recent yes, historical no, so rejected. Historical excess CAGR delta vs baseline: -23.35%; recent excess delta: 3.41%.
- Did relative strength improve excess return? Recent yes, historical no, so rejected. Historical excess CAGR delta vs baseline: -16.29%; recent excess delta: 20.03%.
- Did benchmark-aware selection improve excess return? Recent yes, historical no, so rejected. Historical excess CAGR delta vs baseline: -20.44%; recent excess delta: 13.83%.
- Did any policy beat BIST100 robustly? No under the current acceptance filter.
- Next paper-trading candidate: none. No policy passed both historical and recent acceptance criteria.
- Current one-month fixed hold should be kept for tracking, while weekly/relative-strength variants remain research-only.

## Acceptance Rule

A policy is only eligible if it improves both historical walk-forward excess return and the recent 2026-06 counterfactual excess return. Policies that only fix June 2026 are rejected.
