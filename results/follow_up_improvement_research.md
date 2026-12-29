# Follow-Up Improvement Research

This is research-only. Production follow-up tracking remains fixed and still reads reports/tracking_state.json.

## Policy Summary

| policy_id   | policy_name                   | frequency   |   portfolio_size | total_return   | benchmark_total_return   | cagr   | bist100_cagr   | excess_cagr   | monthly_win_rate_vs_bist100   | average_monthly_excess_return   | max_drawdown   |   average_monthly_turnover |   average_trades_per_month | transaction_cost_impact   | worst_underperformance_month   | worst_underperformance   | best_outperformance_month   | best_outperformance   |   intervals |
|:------------|:------------------------------|:------------|-----------------:|:---------------|:-------------------------|:-------|:---------------|:--------------|:------------------------------|:--------------------------------|:---------------|---------------------------:|---------------------------:|:--------------------------|:-------------------------------|:-------------------------|:----------------------------|:----------------------|------------:|
| A           | Current baseline monthly Top3 | monthly     |                3 | 50.99%         | 44.84%                   | 14.79% | 13.21%         | 1.59%         | 45.71%                        | 0.18%                           | -19.32%        |                    1.26667 |                     3.8    | 13.82%                    | 2024-04                        | -10.59%                  | 2025-04                     | 15.27%                |          36 |
| B           | Weekly rebalance Top3         | weekly      |                3 | -21.74%        | 44.84%                   | -7.88% | 13.21%         | -21.08%       | 41.67%                        | -1.59%                          | -42.18%        |                    3.08333 |                     9.25   | 19.56%                    | 2024-03                        | -12.42%                  | 2025-03                     | 12.41%                |         156 |
| C           | Weekly rebalance Top5         | weekly      |                5 | 0.88%          | 44.84%                   | 0.29%  | 13.21%         | -12.91%       | 47.22%                        | -0.96%                          | -36.45%        |                    2.67222 |                    13.3611 | 21.44%                    | 2024-08                        | -9.16%                   | 2026-09                     | 6.85%                 |         156 |
| D           | Relative Strength Top3        | weekly      |                3 | -3.78%         | 44.84%                   | -1.28% | 13.21%         | -14.49%       | 41.67%                        | -1.09%                          | -39.97%        |                    4.21296 |                    12.6389 | 34.02%                    | 2026-02                        | -14.58%                  | 2026-08                     | 8.57%                 |         156 |
| E           | Benchmark-aware Top3          | weekly      |                3 | -15.18%        | 44.84%                   | -5.36% | 13.21%         | -18.57%       | 38.89%                        | -1.45%                          | -40.89%        |                    4.23148 |                    12.6944 | 30.19%                    | 2026-02                        | -11.73%                  | 2026-08                     | 8.57%                 |         156 |
| F           | Leadership Rotation Overlay   | weekly      |                3 | -16.94%        | 44.84%                   | -6.03% | 13.21%         | -19.23%       | 41.67%                        | -1.45%                          | -42.16%        |                    4.17593 |                    12.5278 | 29.16%                    | 2026-02                        | -11.73%                  | 2026-08                     | 8.44%                 |         156 |

## Decision

- Did weekly rebalance improve excess return? Recent yes, historical no, so rejected. Historical excess CAGR delta vs baseline: -22.67%; recent excess delta: 2.45%.
- Did relative strength improve excess return? Recent yes, historical no, so rejected. Historical excess CAGR delta vs baseline: -16.07%; recent excess delta: 17.59%.
- Did benchmark-aware selection improve excess return? Recent yes, historical no, so rejected. Historical excess CAGR delta vs baseline: -20.15%; recent excess delta: 11.58%.
- Did any policy beat BIST100 robustly? No under the current acceptance filter.
- Next paper-trading candidate: none. No policy passed both historical and recent acceptance criteria.
- Current one-month fixed hold should be kept for tracking, while weekly/relative-strength variants remain research-only.

## Acceptance Rule

A policy is only eligible if it improves both historical walk-forward excess return and the recent 2026-06 counterfactual excess return. Policies that only fix June 2026 are rejected.
