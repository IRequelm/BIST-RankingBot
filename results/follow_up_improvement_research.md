# Follow-Up Improvement Research

This is research-only. Production follow-up tracking remains fixed and still reads reports/tracking_state.json.

## Policy Summary

| policy_id   | policy_name                   | frequency   |   portfolio_size | total_return   | benchmark_total_return   | cagr   | bist100_cagr   | excess_cagr   | monthly_win_rate_vs_bist100   | average_monthly_excess_return   | max_drawdown   |   average_monthly_turnover |   average_trades_per_month | transaction_cost_impact   | worst_underperformance_month   | worst_underperformance   | best_outperformance_month   | best_outperformance   |   intervals |
|:------------|:------------------------------|:------------|-----------------:|:---------------|:-------------------------|:-------|:---------------|:--------------|:------------------------------|:--------------------------------|:---------------|---------------------------:|---------------------------:|:--------------------------|:-------------------------------|:-------------------------|:----------------------------|:----------------------|------------:|
| A           | Current baseline monthly Top3 | monthly     |                3 | 50.07%         | 41.34%                   | 14.80% | 12.49%         | 2.32%         | 45.71%                        | 0.23%                           | -19.32%        |                    1.26667 |                    3.8     | 13.74%                    | 2024-04                        | -10.59%                  | 2025-04                     | 15.27%                |          36 |
| B           | Weekly rebalance Top3         | weekly      |                3 | -24.06%        | 41.34%                   | -8.94% | 12.49%         | -21.42%       | 41.67%                        | -1.61%                          | -42.18%        |                    3.0463  |                    9.13889 | 18.74%                    | 2024-03                        | -12.42%                  | 2025-03                     | 12.41%                |         154 |
| C           | Weekly rebalance Top5         | weekly      |                5 | -0.96%         | 41.34%                   | -0.33% | 12.49%         | -12.81%       | 47.22%                        | -0.94%                          | -36.45%        |                    2.65    |                   13.25    | 20.86%                    | 2024-08                        | -9.16%                   | 2026-09                     | 6.85%                 |         154 |
| D           | Relative Strength Top3        | weekly      |                3 | -6.03%         | 41.34%                   | -2.09% | 12.49%         | -14.58%       | 41.67%                        | -1.08%                          | -39.97%        |                    4.17593 |                   12.5278  | 32.89%                    | 2026-02                        | -14.58%                  | 2026-08                     | 8.57%                 |         154 |
| E           | Benchmark-aware Top3          | weekly      |                3 | -17.17%        | 41.34%                   | -6.20% | 12.49%         | -18.69%       | 38.89%                        | -1.45%                          | -40.89%        |                    4.19444 |                   12.5833  | 29.19%                    | 2026-02                        | -11.73%                  | 2026-08                     | 8.57%                 |         154 |
| F           | Leadership Rotation Overlay   | weekly      |                3 | -19.36%        | 41.34%                   | -7.06% | 12.49%         | -19.54%       | 41.67%                        | -1.46%                          | -42.16%        |                    4.13889 |                   12.4167  | 28.02%                    | 2026-02                        | -11.73%                  | 2026-08                     | 8.44%                 |         154 |

## Decision

- Did weekly rebalance improve excess return? Recent yes, historical no, so rejected. Historical excess CAGR delta vs baseline: -23.74%; recent excess delta: 2.71%.
- Did relative strength improve excess return? Recent yes, historical no, so rejected. Historical excess CAGR delta vs baseline: -16.90%; recent excess delta: 18.03%.
- Did benchmark-aware selection improve excess return? Recent yes, historical no, so rejected. Historical excess CAGR delta vs baseline: -21.01%; recent excess delta: 12.16%.
- Did any policy beat BIST100 robustly? No under the current acceptance filter.
- Next paper-trading candidate: none. No policy passed both historical and recent acceptance criteria.
- Current one-month fixed hold should be kept for tracking, while weekly/relative-strength variants remain research-only.

## Acceptance Rule

A policy is only eligible if it improves both historical walk-forward excess return and the recent 2026-06 counterfactual excess return. Policies that only fix June 2026 are rejected.
