# Follow-Up Improvement Research

This is research-only. Production follow-up tracking remains fixed and still reads reports/tracking_state.json.

## Policy Summary

| policy_id   | policy_name                   | frequency   |   portfolio_size | total_return   | benchmark_total_return   | cagr   | bist100_cagr   | excess_cagr   | monthly_win_rate_vs_bist100   | average_monthly_excess_return   | max_drawdown   |   average_monthly_turnover |   average_trades_per_month | transaction_cost_impact   | worst_underperformance_month   | worst_underperformance   | best_outperformance_month   | best_outperformance   |   intervals |
|:------------|:------------------------------|:------------|-----------------:|:---------------|:-------------------------|:-------|:---------------|:--------------|:------------------------------|:--------------------------------|:---------------|---------------------------:|---------------------------:|:--------------------------|:-------------------------------|:-------------------------|:----------------------------|:----------------------|------------:|
| A           | Current baseline monthly Top3 | monthly     |                3 | 56.43%         | 54.28%                   | 16.11% | 15.58%         | 0.54%         | 42.86%                        | 0.10%                           | -19.32%        |                    1.26667 |                     3.8    | 14.30%                    | 2024-04                        | -10.59%                  | 2025-04                     | 15.27%                |          36 |
| B           | Weekly rebalance Top3         | weekly      |                3 | -18.34%        | 54.28%                   | -6.54% | 15.58%         | -22.12%       | 41.67%                        | -1.64%                          | -42.18%        |                    3.08333 |                     9.25   | 20.41%                    | 2024-03                        | -12.42%                  | 2025-03                     | 12.41%                |         157 |
| C           | Weekly rebalance Top5         | weekly      |                5 | 5.75%          | 54.28%                   | 1.89%  | 15.58%         | -13.69%       | 44.44%                        | -1.00%                          | -36.45%        |                    2.68333 |                    13.4167 | 22.58%                    | 2024-08                        | -9.16%                   | 2026-09                     | 6.85%                 |         157 |
| D           | Relative Strength Top3        | weekly      |                3 | 1.69%          | 54.28%                   | 0.56%  | 15.58%         | -15.01%       | 41.67%                        | -1.11%                          | -39.97%        |                    4.25    |                    12.75   | 36.31%                    | 2026-02                        | -14.58%                  | 2026-08                     | 8.57%                 |         157 |
| E           | Benchmark-aware Top3          | weekly      |                3 | -10.36%        | 54.28%                   | -3.59% | 15.58%         | -19.16%       | 38.89%                        | -1.47%                          | -40.89%        |                    4.26852 |                    12.8056 | 32.21%                    | 2026-02                        | -11.73%                  | 2026-08                     | 8.57%                 |         157 |
| F           | Leadership Rotation Overlay   | weekly      |                3 | -10.04%        | 54.28%                   | -3.47% | 15.58%         | -19.05%       | 41.67%                        | -1.39%                          | -42.16%        |                    4.19444 |                    12.5833 | 31.73%                    | 2026-02                        | -11.73%                  | 2026-08                     | 8.44%                 |         157 |

## Decision

- Did weekly rebalance improve excess return? Recent yes, historical no, so rejected. Historical excess CAGR delta vs baseline: -22.65%; recent excess delta: 0.78%.
- Did relative strength improve excess return? Recent yes, historical no, so rejected. Historical excess CAGR delta vs baseline: -15.55%; recent excess delta: 17.92%.
- Did benchmark-aware selection improve excess return? Recent yes, historical no, so rejected. Historical excess CAGR delta vs baseline: -19.70%; recent excess delta: 11.57%.
- Did any policy beat BIST100 robustly? No under the current acceptance filter.
- Next paper-trading candidate: none. No policy passed both historical and recent acceptance criteria.
- Current one-month fixed hold should be kept for tracking, while weekly/relative-strength variants remain research-only.

## Acceptance Rule

A policy is only eligible if it improves both historical walk-forward excess return and the recent 2026-06 counterfactual excess return. Policies that only fix June 2026 are rejected.
