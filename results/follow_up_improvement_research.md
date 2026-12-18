# Follow-Up Improvement Research

This is research-only. Production follow-up tracking remains fixed and still reads reports/tracking_state.json.

## Policy Summary

| policy_id   | policy_name                   | frequency   |   portfolio_size | total_return   | benchmark_total_return   | cagr   | bist100_cagr   | excess_cagr   | monthly_win_rate_vs_bist100   | average_monthly_excess_return   | max_drawdown   |   average_monthly_turnover |   average_trades_per_month | transaction_cost_impact   | worst_underperformance_month   | worst_underperformance   | best_outperformance_month   | best_outperformance   |   intervals |
|:------------|:------------------------------|:------------|-----------------:|:---------------|:-------------------------|:-------|:---------------|:--------------|:------------------------------|:--------------------------------|:---------------|---------------------------:|---------------------------:|:--------------------------|:-------------------------------|:-------------------------|:----------------------------|:----------------------|------------:|
| A           | Current baseline monthly Top3 | monthly     |                3 | 49.25%         | 42.85%                   | 14.50% | 12.82%         | 1.68%         | 45.71%                        | 0.19%                           | -19.32%        |                    1.26667 |                    3.8     | 13.67%                    | 2024-04                        | -10.59%                  | 2025-04                     | 15.27%                |          36 |
| B           | Weekly rebalance Top3         | weekly      |                3 | -23.43%        | 42.85%                   | -8.63% | 12.82%         | -21.45%       | 41.67%                        | -1.61%                          | -42.18%        |                    3.06481 |                    9.19444 | 19.02%                    | 2024-03                        | -12.42%                  | 2025-03                     | 12.41%                |         155 |
| C           | Weekly rebalance Top5         | weekly      |                5 | -0.57%         | 42.85%                   | -0.19% | 12.82%         | -13.01%       | 47.22%                        | -0.96%                          | -36.45%        |                    2.66111 |                   13.3056  | 21.04%                    | 2024-08                        | -9.16%                   | 2026-09                     | 6.85%                 |         155 |
| D           | Relative Strength Top3        | weekly      |                3 | -4.82%         | 42.85%                   | -1.66% | 12.82%         | -14.48%       | 41.67%                        | -1.08%                          | -39.97%        |                    4.19444 |                   12.5833  | 33.48%                    | 2026-02                        | -14.58%                  | 2026-08                     | 8.57%                 |         155 |
| E           | Benchmark-aware Top3          | weekly      |                3 | -16.11%        | 42.85%                   | -5.77% | 12.82%         | -18.59%       | 38.89%                        | -1.44%                          | -40.89%        |                    4.21296 |                   12.6389  | 29.71%                    | 2026-02                        | -11.73%                  | 2026-08                     | 8.57%                 |         155 |
| F           | Leadership Rotation Overlay   | weekly      |                3 | -18.33%        | 42.85%                   | -6.62% | 12.82%         | -19.44%       | 41.67%                        | -1.46%                          | -42.16%        |                    4.15741 |                   12.4722  | 28.53%                    | 2026-02                        | -11.73%                  | 2026-08                     | 8.44%                 |         155 |

## Decision

- Did weekly rebalance improve excess return? Recent yes, historical no, so rejected. Historical excess CAGR delta vs baseline: -23.13%; recent excess delta: 3.37%.
- Did relative strength improve excess return? Recent yes, historical no, so rejected. Historical excess CAGR delta vs baseline: -16.16%; recent excess delta: 19.26%.
- Did benchmark-aware selection improve excess return? Recent yes, historical no, so rejected. Historical excess CAGR delta vs baseline: -20.27%; recent excess delta: 13.31%.
- Did any policy beat BIST100 robustly? No under the current acceptance filter.
- Next paper-trading candidate: none. No policy passed both historical and recent acceptance criteria.
- Current one-month fixed hold should be kept for tracking, while weekly/relative-strength variants remain research-only.

## Acceptance Rule

A policy is only eligible if it improves both historical walk-forward excess return and the recent 2026-06 counterfactual excess return. Policies that only fix June 2026 are rejected.
