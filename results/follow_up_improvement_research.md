# Follow-Up Improvement Research

This is research-only. Production follow-up tracking remains fixed and still reads reports/tracking_state.json.

## Policy Summary

| policy_id   | policy_name                   | frequency   |   portfolio_size | total_return   | benchmark_total_return   | cagr    | bist100_cagr   | excess_cagr   | monthly_win_rate_vs_bist100   | average_monthly_excess_return   | max_drawdown   |   average_monthly_turnover |   average_trades_per_month | transaction_cost_impact   | worst_underperformance_month   | worst_underperformance   | best_outperformance_month   | best_outperformance   |   intervals |
|:------------|:------------------------------|:------------|-----------------:|:---------------|:-------------------------|:--------|:---------------|:--------------|:------------------------------|:--------------------------------|:---------------|---------------------------:|---------------------------:|:--------------------------|:-------------------------------|:-------------------------|:----------------------------|:----------------------|------------:|
| A           | Current baseline monthly Top3 | monthly     |                3 | 44.91%         | 43.26%                   | 13.54%  | 13.10%         | 0.44%         | 42.86%                        | 0.10%                           | -19.32%        |                    1.26667 |                    3.8     | 13.29%                    | 2024-04                        | -10.59%                  | 2025-04                     | 15.27%                |          36 |
| B           | Weekly rebalance Top3         | weekly      |                3 | -26.92%        | 43.26%                   | -10.18% | 13.10%         | -23.27%       | 38.89%                        | -1.75%                          | -42.13%        |                    3.02778 |                    9.08333 | 17.91%                    | 2024-03                        | -12.42%                  | 2025-03                     | 12.41%                |         153 |
| C           | Weekly rebalance Top5         | weekly      |                5 | -1.34%         | 43.26%                   | -0.46%  | 13.10%         | -13.55%       | 44.44%                        | -0.99%                          | -36.45%        |                    2.63889 |                   13.1944  | 20.69%                    | 2024-08                        | -9.16%                   | 2026-09                     | 6.85%                 |         153 |
| D           | Relative Strength Top3        | weekly      |                3 | -5.67%         | 43.26%                   | -1.98%  | 13.10%         | -15.07%       | 41.67%                        | -1.11%                          | -39.97%        |                    4.15741 |                   12.4722  | 32.85%                    | 2026-02                        | -14.58%                  | 2026-08                     | 8.57%                 |         153 |
| E           | Benchmark-aware Top3          | weekly      |                3 | -16.85%        | 43.26%                   | -6.12%  | 13.10%         | -19.22%       | 38.89%                        | -1.48%                          | -40.89%        |                    4.17593 |                   12.5278  | 29.15%                    | 2026-02                        | -11.73%                  | 2026-08                     | 8.57%                 |         153 |
| F           | Leadership Rotation Overlay   | weekly      |                3 | -19.06%        | 43.26%                   | -6.98%  | 13.10%         | -20.08%       | 41.67%                        | -1.49%                          | -42.16%        |                    4.12037 |                   12.3611  | 27.98%                    | 2026-02                        | -11.73%                  | 2026-08                     | 8.44%                 |         153 |

## Decision

- Did weekly rebalance improve excess return? No. Historical excess CAGR delta vs baseline: -23.72%; recent excess delta: -1.54%.
- Did relative strength improve excess return? Recent yes, historical no, so rejected. Historical excess CAGR delta vs baseline: -15.52%; recent excess delta: 17.27%.
- Did benchmark-aware selection improve excess return? Recent yes, historical no, so rejected. Historical excess CAGR delta vs baseline: -19.66%; recent excess delta: 11.38%.
- Did any policy beat BIST100 robustly? No under the current acceptance filter.
- Next paper-trading candidate: none. No policy passed both historical and recent acceptance criteria.
- Current one-month fixed hold should be kept for tracking, while weekly/relative-strength variants remain research-only.

## Acceptance Rule

A policy is only eligible if it improves both historical walk-forward excess return and the recent 2026-06 counterfactual excess return. Policies that only fix June 2026 are rejected.
