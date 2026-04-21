# ESG Portfolio Screener

Rules-based ESG screening applied to a 110-stock S&P 500 universe,
comparing risk-adjusted performance of screened vs unscreened portfolios
over a 5-year period (2020–2024).

## Screening Methodology

22 companies excluded across 5 ESG criteria:

| Criterion | Companies Excluded |
|-----------|-------------------|
| Fossil Fuels | 10 |
| Controversial Weapons | 4 |
| High Carbon Utilities | 4 |
| Tobacco | 2 |
| Gambling | 2 |

Energy sector drove the majority of exclusions (45% of total).

## Results

| Metric | Unscreened | ESG Screened | Difference |
|--------|-----------|--------------|------------|
| Annualised Return | 14.59% | 15.01% | +42bps |
| Annualised Volatility | 20.93% | 20.64% | -29bps |
| Sharpe Ratio | 0.46 | 0.48 | +0.02 |
| Cumulative Return | 97.16% | 100.74% | +3.58% |
| Max Drawdown | -36.21% | -32.80% | +341bps |
| Tracking Error | — | 3.42% | — |

## Key Finding

ESG screening improved annualised returns by 42bps while reducing
maximum drawdown by 341bps over 2020–2024. This challenges the
conventional assumption that ESG exclusions sacrifice performance —
the screened portfolio delivered superior risk-adjusted returns across
the full period including the COVID crash of 2020.

The outperformance is partly explained by the exclusion of Energy
sector stocks, which underperformed significantly during 2020 and
faced structural headwinds from the energy transition.

## Files

- `esg_screener.ipynb` — full analysis notebook
- `esg_screener_results.png` — four-panel performance dashboard

## Tech Stack

Python, Pandas, NumPy, yfinance, Matplotlib
