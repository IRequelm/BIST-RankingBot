# Follow-Up Improvement Research

This is research-only. Production follow-up tracking remains fixed and still reads reports/tracking_state.json.

## Policy Summary

| policy_id   | policy_name                   | frequency   |   portfolio_size | total_return   | benchmark_total_return   | cagr   | bist100_cagr   | excess_cagr   | monthly_win_rate_vs_bist100   | average_monthly_excess_return   | max_drawdown   |   average_monthly_turnover |   average_trades_per_month | transaction_cost_impact   | worst_underperformance_month   | worst_underperformance   | best_outperformance_month   | best_outperformance   |   intervals |
|:------------|:------------------------------|:------------|-----------------:|:---------------|:-------------------------|:-------|:---------------|:--------------|:------------------------------|:--------------------------------|:---------------|---------------------------:|---------------------------:|:--------------------------|:-------------------------------|:-------------------------|:----------------------------|:----------------------|------------:|
| A           | Current baseline monthly Top3 | monthly     |                3 | 53.98%         | 45.51%                   | 15.61% | 13.43%         | 2.18%         | 45.71%                        | 0.23%                           | -19.32%        |                    1.26667 |                     3.8    | 14.08%                    | 2024-04                        | -10.59%                  | 2025-04                     | 15.27%                |          36 |
| B           | Weekly rebalance Top3         | weekly      |                3 | -21.03%        | 45.51%                   | -7.63% | 13.43%         | -21.06%       | 41.67%                        | -1.57%                          | -42.18%        |                    3.08333 |                     9.25   | 19.74%                    | 2024-03                        | -12.42%                  | 2025-03                     | 12.41%                |         156 |
| C           | Weekly rebalance Top5         | weekly      |                5 | 2.42%          | 45.51%                   | 0.81%  | 13.43%         | -12.63%       | 47.22%                        | -0.93%                          | -36.45%        |                    2.67222 |                    13.3611 | 21.77%                    | 2024-08                        | -9.16%                   | 2026-09                     | 6.85%                 |         156 |
| D           | Relative Strength Top3        | weekly      |                3 | -2.05%         | 45.51%                   | -0.69% | 13.43%         | -14.13%       | 41.67%                        | -1.05%                          | -39.97%        |                    4.21296 |                    12.6389 | 34.63%                    | 2026-02                        | -14.58%                  | 2026-08                     | 8.57%                 |         156 |
| E           | Benchmark-aware Top3          | weekly      |                3 | -13.66%        | 45.51%                   | -4.82% | 13.43%         | -18.25%       | 38.89%                        | -1.41%                          | -40.89%        |                    4.23148 |                    12.6944 | 30.73%                    | 2026-02                        | -11.73%                  | 2026-08                     | 8.57%                 |         156 |
| F           | Leadership Rotation Overlay   | weekly      |                3 | -16.09%        | 45.51%                   | -5.72% | 13.43%         | -19.16%       | 41.67%                        | -1.43%                          | -42.16%        |                    4.17593 |                    12.5278 | 29.46%                    | 2026-02                        | -11.73%                  | 2026-08                     | 8.44%                 |         156 |

## Decision

- Did weekly rebalance improve excess return? Recent yes, historical no, so rejected. Historical excess CAGR delta vs baseline: -23.24%; recent excess delta: 3.28%.
- Did relative strength improve excess return? Recent yes, historical no, so rejected. Historical excess CAGR delta vs baseline: -16.30%; recent excess delta: 19.46%.
- Did benchmark-aware selection improve excess return? Recent yes, historical no, so rejected. Historical excess CAGR delta vs baseline: -20.43%; recent excess delta: 13.34%.
- Did any policy beat BIST100 robustly? No under the current acceptance filter.
- Next paper-trading candidate: none. No policy passed both historical and recent acceptance criteria.
- Current one-month fixed hold should be kept for tracking, while weekly/relative-strength variants remain research-only.

## Acceptance Rule

A policy is only eligible if it improves both historical walk-forward excess return and the recent 2026-06 counterfactual excess return. Policies that only fix June 2026 are rejected.
