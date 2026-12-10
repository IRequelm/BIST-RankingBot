# Real Return Report

This report evaluates performance in both TL and USD terms. USD performance is estimated with USDTRY.

## Cash Allocation

- Minimum BUY expected return: 0.00%
- BUY candidates meeting threshold: 2
- Active portfolio slot count: 5
- Implied CASH weight when using equal opportunity slots: 60.00%

## Paper Portfolio TL / USD

- Latest portfolio value TL: 120,882,734.95
- Portfolio TL return: 5225.23%
- USDTRY return over paper period: 11.26%
- Portfolio USD return: 4686.39%
- Benchmark TL return: -21.10%

## Best Model TL / USD

- Model: trend_following
- Portfolio size: 3
- Period in `best_model_results.csv`: all available rows for selected model/size

| metric             |      TL |     USD |   USDTRY |
|:-------------------|--------:|--------:|---------:|
| total_return       | 17.8496 |  0.6583 |  10.3667 |
| avg_monthly_return |  0.0339 |  0.0102 |   0.0258 |
| max_drawdown       | -0.3455 | -0.4140 |  -0.2322 |
| win_rate           |  0.6078 |  0.4902 |          |

Interpretation: USD return converts TL strategy returns by the monthly USDTRY change. When USDTRY rises faster than the TL portfolio, USD-based performance falls.

## Market Reference

- Latest BIST100 close: 10,812.20
