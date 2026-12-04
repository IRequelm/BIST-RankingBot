# Follow-Up Improvement Research

This is research-only. Production follow-up tracking remains fixed and still reads reports/tracking_state.json.

## Policy Summary

| policy_id   | policy_name                   | frequency   |   portfolio_size | total_return   | benchmark_total_return   | cagr   | bist100_cagr   | excess_cagr   | monthly_win_rate_vs_bist100   | average_monthly_excess_return   | max_drawdown   |   average_monthly_turnover |   average_trades_per_month | transaction_cost_impact   | worst_underperformance_month   | worst_underperformance   | best_outperformance_month   | best_outperformance   |   intervals |
|:------------|:------------------------------|:------------|-----------------:|:---------------|:-------------------------|:-------|:---------------|:--------------|:------------------------------|:--------------------------------|:---------------|---------------------------:|---------------------------:|:--------------------------|:-------------------------------|:-------------------------|:----------------------------|:----------------------|------------:|
| A           | Current baseline monthly Top3 | monthly     |                3 | 46.16%         | 42.81%                   | 13.89% | 12.99%         | 0.90%         | 42.86%                        | 0.13%                           | -19.32%        |                    1.26667 |                    3.8     | 13.40%                    | 2024-04                        | -10.59%                  | 2025-04                     | 15.27%                |          36 |
| B           | Weekly rebalance Top3         | weekly      |                3 | -26.29%        | 42.81%                   | -9.92% | 12.99%         | -22.91%       | 41.67%                        | -1.72%                          | -42.13%        |                    3.02778 |                    9.08333 | 18.07%                    | 2024-03                        | -12.42%                  | 2025-03                     | 12.41%                |         153 |
| C           | Weekly rebalance Top5         | weekly      |                5 | -0.19%         | 42.81%                   | -0.07% | 12.99%         | -13.05%       | 47.22%                        | -0.95%                          | -36.45%        |                    2.63889 |                   13.1944  | 20.93%                    | 2024-08                        | -9.16%                   | 2026-09                     | 6.85%                 |         153 |
| D           | Relative Strength Top3        | weekly      |                3 | -5.90%         | 42.81%                   | -2.06% | 12.99%         | -15.05%       | 41.67%                        | -1.11%                          | -39.97%        |                    4.15741 |                   12.4722  | 32.77%                    | 2026-02                        | -14.58%                  | 2026-08                     | 8.57%                 |         153 |
| E           | Benchmark-aware Top3          | weekly      |                3 | -17.06%        | 42.81%                   | -6.21% | 12.99%         | -19.19%       | 38.89%                        | -1.47%                          | -40.89%        |                    4.17593 |                   12.5278  | 29.07%                    | 2026-02                        | -11.73%                  | 2026-08                     | 8.57%                 |         153 |
| F           | Leadership Rotation Overlay   | weekly      |                3 | -19.26%        | 42.81%                   | -7.07% | 12.99%         | -20.05%       | 41.67%                        | -1.49%                          | -42.16%        |                    4.12037 |                   12.3611  | 27.92%                    | 2026-02                        | -11.73%                  | 2026-08                     | 8.44%                 |         153 |

## Decision

- Did weekly rebalance improve excess return? No. Historical excess CAGR delta vs baseline: -23.81%; recent excess delta: -1.20%.
- Did relative strength improve excess return? Recent yes, historical no, so rejected. Historical excess CAGR delta vs baseline: -15.95%; recent excess delta: 16.69%.
- Did benchmark-aware selection improve excess return? Recent yes, historical no, so rejected. Historical excess CAGR delta vs baseline: -20.09%; recent excess delta: 10.81%.
- Did any policy beat BIST100 robustly? No under the current acceptance filter.
- Next paper-trading candidate: none. No policy passed both historical and recent acceptance criteria.
- Current one-month fixed hold should be kept for tracking, while weekly/relative-strength variants remain research-only.

## Acceptance Rule

A policy is only eligible if it improves both historical walk-forward excess return and the recent 2026-06 counterfactual excess return. Policies that only fix June 2026 are rejected.
