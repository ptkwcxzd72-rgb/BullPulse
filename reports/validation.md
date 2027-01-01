# BullPulse validation report

Generated 2027-01-01. Price-only composite (50% trend, 50% momentum percentiles within each market); weights fixed in advance. Returns are forward excess returns over the equal-weight average of the same market.

**Caveats.** Each month counts only stocks in their index at the time (point-in-time S&P 500 membership; UK stocks count throughout, as no free history exists). Stocks that left the index and stopped trading have no free prices and are missing (survivorship bias flatters results). News sentiment has no history and is excluded. 3- and 6-month samples overlap; their t-statistics use non-overlapping months only.

## US (498 stocks, 107 month-ends, 2018-01-31 to 2026-11-30)

| Horizon | Q1 (lowest) | Q2 | Q3 | Q4 | Q5 (highest) | Q5 − Q1 | t-stat |
|---|---|---|---|---|---|---|---|
| 1 month | +0.30% | -0.06% | -0.10% | -0.12% | -0.02% | -0.32% | -0.63 |
| 3 months | +0.42% | +0.04% | -0.15% | -0.18% | -0.13% | -0.54% | 0.12 |
| 6 months | +0.99% | -0.02% | -0.63% | -0.48% | +0.13% | -0.86% | 0.60 |

Q5 beat Q1 in 51% of months (1-month horizon). Top-quintile monthly turnover 36%; estimated net monthly excess return of holding Q5 after costs: -0.09%.

Early trend changes (8261 flags): mean excess return +0.02% at 1 month, +0.15% at 3 months, -0.18% at 6 months.

| Year | Mean monthly Q5 − Q1 |
|---|---|
| 2018 | -1.01% |
| 2019 | -0.39% |
| 2020 | -0.63% |
| 2021 | -1.75% |
| 2022 | -0.38% |
| 2023 | +0.15% |
| 2024 | +1.11% |
| 2025 | -0.09% |
| 2026 | +0.15% |

## UK (345 stocks, 107 month-ends, 2018-01-31 to 2026-11-30)

| Horizon | Q1 (lowest) | Q2 | Q3 | Q4 | Q5 (highest) | Q5 − Q1 | t-stat |
|---|---|---|---|---|---|---|---|
| 1 month | +0.21% | -0.20% | -0.06% | +0.00% | +0.05% | -0.16% | -0.35 |
| 3 months | +0.27% | -0.29% | -0.08% | -0.09% | +0.19% | -0.08% | 0.20 |
| 6 months | +0.73% | -0.39% | -0.13% | -0.45% | +0.25% | -0.48% | -0.27 |

Q5 beat Q1 in 55% of months (1-month horizon). Top-quintile monthly turnover 34%; estimated net monthly excess return of holding Q5 after costs: -0.19%.

Early trend changes (6389 flags): mean excess return -0.06% at 1 month, +0.06% at 3 months, -0.28% at 6 months.

| Year | Mean monthly Q5 − Q1 |
|---|---|
| 2018 | -0.04% |
| 2019 | +0.72% |
| 2020 | -0.42% |
| 2021 | -1.21% |
| 2022 | -0.42% |
| 2023 | +0.02% |
| 2024 | -0.15% |
| 2025 | +1.27% |
| 2026 | -1.35% |

## Fundamentals (US, 497 companies, 2017-01-31 to 2026-11-30)

Rebuilt at each month-end from SEC filings published by then (point in time). Per-share figures are put on today's split basis and prices are adjusted back for later dividends. Higher quintile = more checks passed / cheaper / less growth priced in.

| Measure | Horizon | Q1 | Q3 | Q5 | Q5 − Q1 | t-stat |
|---|---|---|---|---|---|---|
| Profile (30 checks) | 1 month | +0.27% | -0.09% | +0.05% | -0.22% | -0.88 |
|  | 3 months | +1.08% | -0.41% | -0.11% | -1.20% | -1.93 |
|  | 6 months | +3.37% | -1.11% | -0.27% | -3.64% | -2.53 |
| Price below DCF | 1 month | -0.05% | -0.12% | +0.18% | +0.23% | 0.62 |
|  | 3 months | -0.03% | -0.22% | +0.43% | +0.46% | 0.24 |
|  | 6 months | +0.17% | -0.59% | +0.88% | +0.71% | 0.05 |
| Low implied growth | 1 month | +0.11% | -0.23% | +0.11% | -0.00% | -0.00 |
|  | 3 months | +0.36% | -0.38% | +0.18% | -0.18% | -0.29 |
|  | 6 months | +0.78% | -0.96% | +0.36% | -0.42% | -0.47 |
| Value | 1 month | -0.12% | +0.07% | +0.06% | +0.19% | 0.60 |
|  | 3 months | -0.11% | +0.04% | -0.07% | +0.05% | -0.52 |
|  | 6 months | -0.14% | +0.05% | -0.40% | -0.26% | -0.81 |
| Growth | 1 month | +0.06% | -0.18% | +0.28% | +0.21% | 0.76 |
|  | 3 months | +0.11% | -0.12% | +0.57% | +0.45% | 0.44 |
|  | 6 months | +0.38% | -0.07% | +1.03% | +0.66% | 0.09 |
| Track record | 1 month | +0.10% | -0.12% | +0.07% | -0.03% | -0.11 |
|  | 3 months | +0.66% | -0.32% | +0.03% | -0.63% | -0.86 |
|  | 6 months | +2.37% | -0.95% | -0.04% | -2.42% | -0.79 |
| Health | 1 month | -0.18% | -0.02% | +0.15% | +0.34% | 1.40 |
|  | 3 months | -0.34% | +0.02% | +0.38% | +0.72% | 1.11 |
|  | 6 months | -0.47% | -0.52% | +0.87% | +1.34% | 0.63 |
| Dividends | 1 month | +0.56% | -0.12% | -0.21% | -0.76% | -2.03 |
|  | 3 months | +1.74% | -0.38% | -0.71% | -2.44% | -2.63 |
|  | 6 months | +4.03% | -1.06% | -1.67% | -5.70% | -2.61 |

