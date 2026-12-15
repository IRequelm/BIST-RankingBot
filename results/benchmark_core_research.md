# Benchmark-Core Portfolio Research

Research-only. Production tracking_state.json and live follow-up behavior are unchanged.

## Policy Results

| policy_id   | policy_name                   |   months | total_return   | bist100_total_return   | cagr   | bist100_cagr   | excess_cagr   | max_drawdown   | bist100_max_drawdown   |   sharpe_proxy | monthly_win_rate_vs_bist100   | average_monthly_excess_return   | worst_month   | worst_month_return   | best_month   | best_month_return   | average_turnover   |   total_turnover | active_allocation_average   |   active_overlay_months | transaction_cost_impact   |
|:------------|:------------------------------|---------:|:---------------|:-----------------------|:-------|:---------------|:--------------|:---------------|:-----------------------|---------------:|:------------------------------|:--------------------------------|:--------------|:---------------------|:-------------|:--------------------|:-------------------|-----------------:|:----------------------------|------------------------:|:--------------------------|
| A           | BIST100 only                  |       36 | 42.81%         | 42.81%                 | 12.85% | 12.85%         | 0.00%         | -24.23%        | -24.23%                |       0.608957 | 0.00%                         | 0.00%                           | 2026-09       | -13.92%              | 2026-01      | 18.46%              | 0.00%              |          0       | 0.00%                       |                       0 | 0.00%                     |
| B           | Current active Top3 only      |       36 | 49.63%         | 42.81%                 | 14.65% | 12.85%         | 1.80%         | -19.32%        | -24.23%                |       0.628704 | 44.44%                        | 0.19%                           | 2026-10       | -10.94%              | 2026-01      | 16.86%              | 123.15%            |         44.3333  | 100.00%                     |                      36 | 8.87%                     |
| C           | 80/20 benchmark-core          |       36 | 45.31%         | 42.81%                 | 13.51% | 12.85%         | 0.67%         | -22.11%        | -24.23%                |       0.641456 | 44.44%                        | 0.04%                           | 2026-09       | -11.99%              | 2026-01      | 18.14%              | 24.63%             |          8.86667 | 20.00%                      |                      36 | 1.77%                     |
| D           | 70/30 benchmark-core          |       36 | 46.35%         | 42.81%                 | 13.79% | 12.85%         | 0.94%         | -21.07%        | -24.23%                |       0.652361 | 44.44%                        | 0.06%                           | 2026-09       | -11.02%              | 2026-01      | 17.98%              | 36.94%             |         13.3     | 30.00%                      |                      36 | 2.66%                     |
| E           | 50/50 benchmark-core          |       36 | 48.01%         | 42.81%                 | 14.22% | 12.85%         | 1.38%         | -18.99%        | -24.23%                |       0.662307 | 44.44%                        | 0.09%                           | 2026-10       | -10.73%              | 2026-01      | 17.66%              | 61.57%             |         22.1667  | 50.00%                      |                      36 | 4.43%                     |
| F           | Conditional active overlay    |       36 | 44.98%         | 42.81%                 | 13.42% | 12.85%         | 0.58%         | -21.80%        | -24.23%                |       0.634085 | 19.44%                        | 0.04%                           | 2026-09       | -11.99%              | 2026-01      | 18.14%              | 11.85%             |          4.26667 | 7.22%                       |                      13 | 0.85%                     |
| G           | Drawdown-aware active overlay |       36 | 43.77%         | 42.81%                 | 13.10% | 12.85%         | 0.26%         | -23.91%        | -24.23%                |       0.626614 | 27.78%                        | 0.01%                           | 2026-09       | -11.98%              | 2026-01      | 18.46%              | 18.15%             |          6.53333 | 13.33%                      |                      24 | 1.31%                     |

## Decision

- Is pure active Top3 still worth paper trading? Only as a monitored sleeve. It delivered 1.80% excess CAGR versus BIST100 in this walk-forward.
- Does benchmark-core improve robustness? No. Core policies reduce active drawdown and tracking error mechanically, but must be checked against BIST100 drag.
- Best balance of CAGR, drawdown, and excess return: Policy E — 50/50 benchmark-core (CAGR 14.22%, max drawdown -18.99%, excess CAGR 1.38%).
- Best fixed benchmark-core allocation if an active sleeve must be retained: Policy E — 50/50 benchmark-core (active allocation 50.00%, excess CAGR 1.38%).
- Best dynamic benchmark-core/satellite variant: Policy E — 50/50 benchmark-core (active allocation average 50.00%, excess CAGR 1.38%).
- Next paper-trading candidate: Policy E — 50/50 benchmark-core.
- Active stock-picking should be demoted from main strategy to satellite only unless it regains persistent benchmark-relative edge.

## Acceptance Criteria

A new candidate must improve robustness versus pure active Top3 and avoid material historical underperformance versus BIST100. June 2026 improvement alone is not sufficient.
