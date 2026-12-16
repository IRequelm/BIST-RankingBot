# Follow-Up Improvement Research

This is research-only. Production follow-up tracking remains fixed and still reads reports/tracking_state.json.

## Policy Summary

| policy_id   | policy_name                   | frequency   |   portfolio_size | total_return   | benchmark_total_return   | cagr   | bist100_cagr   | excess_cagr   | monthly_win_rate_vs_bist100   | average_monthly_excess_return   | max_drawdown   |   average_monthly_turnover |   average_trades_per_month | transaction_cost_impact   | worst_underperformance_month   | worst_underperformance   | best_outperformance_month   | best_outperformance   |   intervals |
|:------------|:------------------------------|:------------|-----------------:|:---------------|:-------------------------|:-------|:---------------|:--------------|:------------------------------|:--------------------------------|:---------------|---------------------------:|---------------------------:|:--------------------------|:-------------------------------|:-------------------------|:----------------------------|:----------------------|------------:|
| A           | Current baseline monthly Top3 | monthly     |                3 | 49.63%         | 42.81%                   | 14.65% | 12.85%         | 1.80%         | 45.71%                        | 0.20%                           | -19.32%        |                    1.26667 |                    3.8     | 13.70%                    | 2024-04                        | -10.59%                  | 2025-04                     | 15.27%                |          36 |
| B           | Weekly rebalance Top3         | weekly      |                3 | -23.31%        | 42.81%                   | -8.61% | 12.85%         | -21.45%       | 41.67%                        | -1.61%                          | -42.18%        |                    3.0463  |                    9.13889 | 18.92%                    | 2024-03                        | -12.42%                  | 2025-03                     | 12.41%                |         154 |
| C           | Weekly rebalance Top5         | weekly      |                5 | -0.16%         | 42.81%                   | -0.06% | 12.85%         | -12.90%       | 47.22%                        | -0.95%                          | -36.45%        |                    2.65    |                   13.25    | 21.03%                    | 2024-08                        | -9.16%                   | 2026-09                     | 6.85%                 |         154 |
| D           | Relative Strength Top3        | weekly      |                3 | -4.59%         | 42.81%                   | -1.58% | 12.85%         | -14.43%       | 41.67%                        | -1.07%                          | -39.97%        |                    4.17593 |                   12.5278  | 33.39%                    | 2026-02                        | -14.58%                  | 2026-08                     | 8.57%                 |         154 |
| E           | Benchmark-aware Top3          | weekly      |                3 | -15.90%        | 42.81%                   | -5.70% | 12.85%         | -18.55%       | 38.89%                        | -1.43%                          | -40.89%        |                    4.19444 |                   12.5833  | 29.63%                    | 2026-02                        | -11.73%                  | 2026-08                     | 8.57%                 |         154 |
| F           | Leadership Rotation Overlay   | weekly      |                3 | -18.13%        | 42.81%                   | -6.56% | 12.85%         | -19.40%       | 41.67%                        | -1.45%                          | -42.16%        |                    4.13889 |                   12.4167  | 28.45%                    | 2026-02                        | -11.73%                  | 2026-08                     | 8.44%                 |         154 |

## Decision

- Did weekly rebalance improve excess return? Recent yes, historical no, so rejected. Historical excess CAGR delta vs baseline: -23.25%; recent excess delta: 2.14%.
- Did relative strength improve excess return? Recent yes, historical no, so rejected. Historical excess CAGR delta vs baseline: -16.23%; recent excess delta: 18.15%.
- Did benchmark-aware selection improve excess return? Recent yes, historical no, so rejected. Historical excess CAGR delta vs baseline: -20.35%; recent excess delta: 12.19%.
- Did any policy beat BIST100 robustly? No under the current acceptance filter.
- Next paper-trading candidate: none. No policy passed both historical and recent acceptance criteria.
- Current one-month fixed hold should be kept for tracking, while weekly/relative-strength variants remain research-only.

## Acceptance Rule

A policy is only eligible if it improves both historical walk-forward excess return and the recent 2026-06 counterfactual excess return. Policies that only fix June 2026 are rejected.
