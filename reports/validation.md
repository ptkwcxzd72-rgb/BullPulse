# BullPulse validation report

Generated 2026-12-02. Price-only composite (50% trend, 50% momentum percentiles within each market); weights fixed in advance. Returns are forward excess returns over the equal-weight average of the same market.

**Caveats.** Each month counts only stocks in their index at the time (point-in-time S&P 500 membership; UK stocks count throughout, as no free history exists). Stocks that left the index and stopped trading have no free prices and are missing (survivorship bias flatters results). News sentiment has no history and is excluded. 3- and 6-month samples overlap; their t-statistics use non-overlapping months only.

## US (498 stocks, 107 month-ends, 2017-11-30 to 2026-09-30)

| Horizon | Q1 (lowest) | Q2 | Q3 | Q4 | Q5 (highest) | Q5 − Q1 | t-stat |
|---|---|---|---|---|---|---|---|
| 1 month | +0.31% | -0.06% | -0.11% | -0.13% | -0.01% | -0.32% | -0.63 |
| 3 months | +0.34% | -0.01% | -0.19% | -0.16% | +0.02% | -0.33% | -0.36 |
| 6 months | +0.92% | -0.08% | -0.69% | -0.37% | +0.22% | -0.70% | -1.25 |

Q5 beat Q1 in 51% of months (1-month horizon). Top-quintile monthly turnover 37%; estimated net monthly excess return of holding Q5 after costs: -0.08%.

Early trend changes (8103 flags): mean excess return +0.02% at 1 month, +0.11% at 3 months, -0.17% at 6 months.

| Year | Mean monthly Q5 − Q1 |
|---|---|
| 2017 | -1.67% |
| 2018 | -1.01% |
| 2019 | -0.39% |
| 2020 | -0.63% |
| 2021 | -1.74% |
| 2022 | -0.38% |
| 2023 | +0.16% |
| 2024 | +1.09% |
| 2025 | -0.09% |
| 2026 | +0.55% |

## UK (346 stocks, 106 month-ends, 2017-12-29 to 2026-09-30)

| Horizon | Q1 (lowest) | Q2 | Q3 | Q4 | Q5 (highest) | Q5 − Q1 | t-stat |
|---|---|---|---|---|---|---|---|
| 1 month | +0.23% | -0.23% | -0.06% | -0.01% | +0.07% | -0.16% | -0.35 |
| 3 months | +0.22% | -0.34% | -0.06% | -0.07% | +0.26% | +0.03% | 0.18 |
| 6 months | +0.60% | -0.47% | -0.08% | -0.42% | +0.38% | -0.22% | -0.26 |

Q5 beat Q1 in 56% of months (1-month horizon). Top-quintile monthly turnover 34%; estimated net monthly excess return of holding Q5 after costs: -0.17%.

Early trend changes (6345 flags): mean excess return -0.06% at 1 month, +0.03% at 3 months, -0.38% at 6 months.

| Year | Mean monthly Q5 − Q1 |
|---|---|
| 2017 | +1.42% |
| 2018 | -0.02% |
| 2019 | +0.77% |
| 2020 | -0.43% |
| 2021 | -1.17% |
| 2022 | -0.44% |
| 2023 | +0.02% |
| 2024 | -0.15% |
| 2025 | +1.19% |
| 2026 | -1.80% |

## Fundamentals (US, 497 companies, 2016-11-30 to 2026-09-30)

Rebuilt at each month-end from SEC filings published by then (point in time). Per-share figures are put on today's split basis and prices are adjusted back for later dividends. Higher quintile = more checks passed / cheaper / less growth priced in.

| Measure | Horizon | Q1 | Q3 | Q5 | Q5 − Q1 | t-stat |
|---|---|---|---|---|---|---|
| Profile (30 checks) | 1 month | +0.29% | -0.11% | +0.05% | -0.24% | -0.95 |
|  | 3 months | +1.11% | -0.42% | -0.12% | -1.23% | -1.41 |
|  | 6 months | +3.35% | -1.06% | -0.36% | -3.71% | -2.33 |
| Price below DCF | 1 month | -0.03% | -0.15% | +0.23% | +0.27% | 0.74 |
|  | 3 months | +0.10% | -0.32% | +0.48% | +0.39% | 0.31 |
|  | 6 months | +0.33% | -0.58% | +0.79% | +0.46% | 0.29 |
| Low implied growth | 1 month | +0.10% | -0.24% | +0.16% | +0.06% | 0.16 |
|  | 3 months | +0.51% | -0.44% | +0.19% | -0.32% | -0.32 |
|  | 6 months | +0.96% | -0.96% | +0.28% | -0.68% | -0.05 |
| Value | 1 month | -0.11% | +0.07% | +0.09% | +0.20% | 0.64 |
|  | 3 months | -0.02% | +0.03% | -0.09% | -0.07% | 0.38 |
|  | 6 months | -0.00% | +0.01% | -0.48% | -0.47% | 0.22 |
| Growth | 1 month | +0.07% | -0.17% | +0.26% | +0.19% | 0.69 |
|  | 3 months | +0.04% | -0.13% | +0.69% | +0.65% | 0.93 |
|  | 6 months | +0.29% | -0.05% | +1.16% | +0.87% | 0.41 |
| Track record | 1 month | +0.12% | -0.12% | +0.05% | -0.08% | -0.30 |
|  | 3 months | +0.66% | -0.32% | -0.00% | -0.66% | -0.56 |
|  | 6 months | +2.32% | -0.91% | -0.08% | -2.40% | -1.56 |
| Health | 1 month | -0.16% | -0.04% | +0.15% | +0.31% | 1.30 |
|  | 3 months | -0.35% | -0.04% | +0.46% | +0.81% | 0.61 |
|  | 6 months | -0.46% | -0.56% | +0.91% | +1.37% | 0.47 |
| Dividends | 1 month | +0.54% | -0.15% | -0.20% | -0.74% | -1.97 |
|  | 3 months | +1.84% | -0.40% | -0.80% | -2.64% | -1.90 |
|  | 6 months | +4.09% | -1.06% | -1.75% | -5.84% | -2.11 |

