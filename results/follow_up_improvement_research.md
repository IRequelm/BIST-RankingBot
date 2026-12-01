# Follow-Up Improvement Research

This is research-only. Production follow-up tracking remains fixed and still reads reports/tracking_state.json.

## Policy Summary

| policy_id   | policy_name                   | frequency   |   portfolio_size | total_return   | benchmark_total_return   | cagr    | bist100_cagr   | excess_cagr   | monthly_win_rate_vs_bist100   | average_monthly_excess_return   | max_drawdown   |   average_monthly_turnover |   average_trades_per_month | transaction_cost_impact   | worst_underperformance_month   | worst_underperformance   | best_outperformance_month   | best_outperformance   |   intervals |
|:------------|:------------------------------|:------------|-----------------:|:---------------|:-------------------------|:--------|:---------------|:--------------|:------------------------------|:--------------------------------|:---------------|---------------------------:|---------------------------:|:--------------------------|:-------------------------------|:-------------------------|:----------------------------|:----------------------|------------:|
| A           | Current baseline monthly Top3 | monthly     |                3 | 44.52%         | 43.55%                   | 13.49%  | 13.23%         | 0.26%         | 44.12%                        | 0.09%                           | -19.32%        |                    1.2451  |                    3.73529 | 12.63%                    | 2024-04                        | -10.59%                  | 2025-04                     | 15.27%                |          35 |
| B           | Weekly rebalance Top3         | weekly      |                3 | -26.65%        | 43.55%                   | -10.10% | 13.23%         | -23.33%       | 40.00%                        | -1.80%                          | -42.13%        |                    3.09524 |                    9.28571 | 17.86%                    | 2024-03                        | -12.42%                  | 2025-03                     | 12.41%                |         152 |
| C           | Weekly rebalance Top5         | weekly      |                5 | -0.44%         | 43.55%                   | -0.15%  | 13.23%         | -13.38%       | 45.71%                        | -1.00%                          | -36.45%        |                    2.70286 |                   13.5143  | 20.78%                    | 2024-08                        | -9.16%                   | 2026-09                     | 6.85%                 |         152 |
| D           | Relative Strength Top3        | weekly      |                3 | -5.68%         | 43.55%                   | -1.99%  | 13.23%         | -15.22%       | 40.00%                        | -1.15%                          | -39.97%        |                    4.25714 |                   12.7714  | 32.67%                    | 2026-02                        | -14.58%                  | 2026-08                     | 8.57%                 |         152 |
| E           | Benchmark-aware Top3          | weekly      |                3 | -16.86%        | 43.55%                   | -6.15%  | 13.23%         | -19.38%       | 37.14%                        | -1.52%                          | -40.89%        |                    4.27619 |                   12.8286  | 28.99%                    | 2026-02                        | -11.73%                  | 2026-08                     | 8.57%                 |         152 |
| F           | Leadership Rotation Overlay   | weekly      |                3 | -19.07%        | 43.55%                   | -7.01%  | 13.23%         | -20.24%       | 40.00%                        | -1.54%                          | -42.16%        |                    4.21905 |                   12.6571  | 27.84%                    | 2026-02                        | -11.73%                  | 2026-08                     | 8.44%                 |         152 |

## Decision

- Did weekly rebalance improve excess return? No. Historical excess CAGR delta vs baseline: -23.59%; recent excess delta: -3.25%.
- Did relative strength improve excess return? Recent yes, historical no, so rejected. Historical excess CAGR delta vs baseline: -15.48%; recent excess delta: 15.27%.
- Did benchmark-aware selection improve excess return? Recent yes, historical no, so rejected. Historical excess CAGR delta vs baseline: -19.64%; recent excess delta: 9.38%.
- Did any policy beat BIST100 robustly? No under the current acceptance filter.
- Next paper-trading candidate: none. No policy passed both historical and recent acceptance criteria.
- Current one-month fixed hold should be kept for tracking, while weekly/relative-strength variants remain research-only.

## Acceptance Rule

A policy is only eligible if it improves both historical walk-forward excess return and the recent 2026-06 counterfactual excess return. Policies that only fix June 2026 are rejected.
