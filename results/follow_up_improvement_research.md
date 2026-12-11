# Follow-Up Improvement Research

This is research-only. Production follow-up tracking remains fixed and still reads reports/tracking_state.json.

## Policy Summary

| policy_id   | policy_name                   | frequency   |   portfolio_size | total_return   | benchmark_total_return   | cagr    | bist100_cagr   | excess_cagr   | monthly_win_rate_vs_bist100   | average_monthly_excess_return   | max_drawdown   |   average_monthly_turnover |   average_trades_per_month | transaction_cost_impact   | worst_underperformance_month   | worst_underperformance   | best_outperformance_month   | best_outperformance   |   intervals |
|:------------|:------------------------------|:------------|-----------------:|:---------------|:-------------------------|:--------|:---------------|:--------------|:------------------------------|:--------------------------------|:---------------|---------------------------:|---------------------------:|:--------------------------|:-------------------------------|:-------------------------|:----------------------------|:----------------------|------------:|
| A           | Current baseline monthly Top3 | monthly     |                3 | 43.42%         | 42.17%                   | 13.06%  | 12.72%         | 0.34%         | 42.86%                        | 0.09%                           | -19.32%        |                    1.26667 |                    3.8     | 13.16%                    | 2024-04                        | -10.59%                  | 2025-04                     | 15.27%                |          36 |
| B           | Weekly rebalance Top3         | weekly      |                3 | -27.13%        | 42.17%                   | -10.21% | 12.72%         | -22.94%       | 41.67%                        | -1.74%                          | -42.18%        |                    3.0463  |                    9.13889 | 17.98%                    | 2024-03                        | -12.42%                  | 2025-03                     | 12.41%                |         154 |
| C           | Weekly rebalance Top5         | weekly      |                5 | -2.79%         | 42.17%                   | -0.96%  | 12.72%         | -13.68%       | 44.44%                        | -1.01%                          | -36.45%        |                    2.65    |                   13.25    | 20.48%                    | 2024-08                        | -9.16%                   | 2026-09                     | 6.85%                 |         154 |
| D           | Relative Strength Top3        | weekly      |                3 | -6.62%         | 42.17%                   | -2.31%  | 12.72%         | -15.03%       | 38.89%                        | -1.12%                          | -39.97%        |                    4.17593 |                   12.5278  | 32.69%                    | 2026-02                        | -14.58%                  | 2026-08                     | 8.57%                 |         154 |
| E           | Benchmark-aware Top3          | weekly      |                3 | -17.69%        | 42.17%                   | -6.41%  | 12.72%         | -19.14%       | 36.11%                        | -1.48%                          | -40.89%        |                    4.19444 |                   12.5833  | 29.00%                    | 2026-02                        | -11.73%                  | 2026-08                     | 8.57%                 |         154 |
| F           | Leadership Rotation Overlay   | weekly      |                3 | -19.87%        | 42.17%                   | -7.26%  | 12.72%         | -19.99%       | 38.89%                        | -1.50%                          | -42.16%        |                    4.13889 |                   12.4167  | 27.85%                    | 2026-02                        | -11.73%                  | 2026-08                     | 8.44%                 |         154 |

## Decision

- Did weekly rebalance improve excess return? No. Historical excess CAGR delta vs baseline: -23.27%; recent excess delta: -1.83%.
- Did relative strength improve excess return? Recent yes, historical no, so rejected. Historical excess CAGR delta vs baseline: -15.37%; recent excess delta: 16.22%.
- Did benchmark-aware selection improve excess return? Recent yes, historical no, so rejected. Historical excess CAGR delta vs baseline: -19.47%; recent excess delta: 10.39%.
- Did any policy beat BIST100 robustly? No under the current acceptance filter.
- Next paper-trading candidate: none. No policy passed both historical and recent acceptance criteria.
- Current one-month fixed hold should be kept for tracking, while weekly/relative-strength variants remain research-only.

## Acceptance Rule

A policy is only eligible if it improves both historical walk-forward excess return and the recent 2026-06 counterfactual excess return. Policies that only fix June 2026 are rejected.
