# Real Return Report

This report evaluates performance in both TL and USD terms. USD performance is estimated with USDTRY.

## Cash Allocation

- Minimum BUY expected return: 0.00%
- BUY candidates meeting threshold: 1
- Active portfolio slot count: 5
- Implied CASH weight when using equal opportunity slots: 80.00%

## Paper Portfolio TL / USD

- Latest portfolio value TL: 119,950,606.70
- Portfolio TL return: 5184.17%
- USDTRY return over paper period: 11.07%
- Portfolio USD return: 4657.44%
- Benchmark TL return: -21.98%

## Best Model TL / USD

- Model: trend_following
- Portfolio size: 3
- Period in `best_model_results.csv`: all available rows for selected model/size

| metric             |      TL |     USD |   USDTRY |
|:-------------------|--------:|--------:|---------:|
| total_return       | 17.9241 |  0.6649 |  10.3667 |
| avg_monthly_return |  0.0340 |  0.0102 |   0.0258 |
| max_drawdown       | -0.3455 | -0.4140 |  -0.2322 |
| win_rate           |  0.6078 |  0.4902 |          |

Interpretation: USD return converts TL strategy returns by the monthly USDTRY change. When USDTRY rises faster than the TL portfolio, USD-based performance falls.

## Market Reference

- Latest BIST100 close: 10,692.40
