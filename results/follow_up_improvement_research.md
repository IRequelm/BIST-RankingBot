# Follow-Up Improvement Research

This is research-only. Production follow-up tracking remains fixed and still reads reports/tracking_state.json.

## Policy Summary

| policy_id   | policy_name                   | frequency   |   portfolio_size | total_return   | benchmark_total_return   | cagr   | bist100_cagr   | excess_cagr   | monthly_win_rate_vs_bist100   | average_monthly_excess_return   | max_drawdown   |   average_monthly_turnover |   average_trades_per_month | transaction_cost_impact   | worst_underperformance_month   | worst_underperformance   | best_outperformance_month   | best_outperformance   |   intervals |
|:------------|:------------------------------|:------------|-----------------:|:---------------|:-------------------------|:-------|:---------------|:--------------|:------------------------------|:--------------------------------|:---------------|---------------------------:|---------------------------:|:--------------------------|:-------------------------------|:-------------------------|:----------------------------|:----------------------|------------:|
| A           | Current baseline monthly Top3 | monthly     |                3 | 46.67%         | 46.12%                   | 14.05% | 13.90%         | 0.15%         | 42.86%                        | 0.07%                           | -19.32%        |                    1.20952 |                    3.62857 | 12.81%                    | 2024-04                        | -10.59%                  | 2025-04                     | 15.27%                |          35 |
| B           | Weekly rebalance Top3         | weekly      |                3 | -26.33%        | 46.12%                   | -9.96% | 13.90%         | -23.86%       | 38.89%                        | -1.79%                          | -42.13%        |                    3.02778 |                    9.08333 | 18.06%                    | 2024-03                        | -12.42%                  | 2025-03                     | 12.41%                |         153 |
| C           | Weekly rebalance Top5         | weekly      |                5 | 0.04%          | 46.12%                   | 0.01%  | 13.90%         | -13.89%       | 44.44%                        | -1.01%                          | -36.45%        |                    2.63889 |                   13.1944  | 20.97%                    | 2024-08                        | -9.16%                   | 2026-09                     | 6.85%                 |         153 |
| D           | Relative Strength Top3        | weekly      |                3 | -5.33%         | 46.12%                   | -1.86% | 13.90%         | -15.77%       | 38.89%                        | -1.16%                          | -39.97%        |                    4.15741 |                   12.4722  | 32.97%                    | 2026-02                        | -14.58%                  | 2026-08                     | 8.57%                 |         153 |
| E           | Benchmark-aware Top3          | weekly      |                3 | -16.55%        | 46.12%                   | -6.02% | 13.90%         | -19.93%       | 36.11%                        | -1.52%                          | -40.89%        |                    4.17593 |                   12.5278  | 29.25%                    | 2026-02                        | -11.73%                  | 2026-08                     | 8.57%                 |         153 |
| F           | Leadership Rotation Overlay   | weekly      |                3 | -18.76%        | 46.12%                   | -6.88% | 13.90%         | -20.79%       | 38.89%                        | -1.54%                          | -42.16%        |                    4.12037 |                   12.3611  | 28.09%                    | 2026-02                        | -11.73%                  | 2026-08                     | 8.44%                 |         153 |

## Decision

- Did weekly rebalance improve excess return? No. Historical excess CAGR delta vs baseline: -24.01%; recent excess delta: -1.96%.
- Did relative strength improve excess return? Recent yes, historical no, so rejected. Historical excess CAGR delta vs baseline: -15.91%; recent excess delta: 16.57%.
- Did benchmark-aware selection improve excess return? Recent yes, historical no, so rejected. Historical excess CAGR delta vs baseline: -20.08%; recent excess delta: 10.66%.
- Did any policy beat BIST100 robustly? No under the current acceptance filter.
- Next paper-trading candidate: none. No policy passed both historical and recent acceptance criteria.
- Current one-month fixed hold should be kept for tracking, while weekly/relative-strength variants remain research-only.

## Acceptance Rule

A policy is only eligible if it improves both historical walk-forward excess return and the recent 2026-06 counterfactual excess return. Policies that only fix June 2026 are rejected.
