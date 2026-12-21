# Does Financial Health Predict Stock Returns? S&P 500, 2024–2025

**Lisa Truong** · M.A. Applied Economics, San José State University

## Question
Did S&P 500 companies with stronger financial health in their most recent annual report (published before November 2024) beat the market over the following year?

## Data
| Data | Source |
|---|---|
| S&P 500 constituents | SPY daily holdings file, State Street Global Advisors |
| Annual financial statements (7 line items) | Yahoo Finance via `yfinance` |
| Adjusted daily prices, Nov 2024 – Nov 2025 | Yahoo Finance via `yfinance` |
| Sector classification | Yahoo Finance via `yfinance` |

Final sample: 412 companies (after removing negative-equity firms, firms without a full year of prices, and banks/insurers without a current ratio).

## Method
Cross-sectional OLS with heteroskedasticity-robust (HC1) standard errors:

`ExcessReturn = β0 + β1·Margin + β2·ROA + β3·Debt/Equity + β4·CurrentRatio + β5·ln(Assets) + sector dummies`

Excess return = stock return minus SPY return over the same window. Ratios are winsorized at the 1st/99th percentiles. Robustness checks: winsorized, trimmed, and log returns; median (quantile) regression; no sector controls; excluding financials and real estate.

## Key Results
- SPY returned **20.9%**; only **29.6%** of sample companies beat it.
- **Baseline OLS:** no health ratio is significant at 5%; the four ratios are not jointly significant (F = 1.55, p = 0.19). R² = 0.14.
- **Sectors matter more:** relative to Utilities, Basic Materials, Consumer Defensive, Healthcare, and Real Estate underperformed by about 28–32 percentage points (p < 0.05).
- **Robustness:** excess returns are extremely skewed (skewness ≈ 10; one firm above +1,200%). After limiting the influence of extreme winners, **profit margin is negatively and significantly related to excess returns** (winsorized: −0.76, p = 0.03; trimmed: −0.60, p = 0.02; median regression: −0.65, p = 0.001). More profitable firms underperformed in this period.
- **Interpretation:** the period rewarded high-growth, lower-margin firms (half of the top 10 performers had negative margins). Survivorship bias from using a post-period constituent list likely contributes.

| Specification | Profit margin coef. | p-value |
|---|---|---|
| Main OLS | −1.17 | 0.105 |
| Winsorized returns | −0.76 | 0.033 |
| Trimmed 1% tails | −0.60 | 0.016 |
| Log excess return | −0.53 | 0.082 |
| Median regression | −0.65 | 0.001 |
| No sector controls | −1.20 | 0.017 |
| Excl. Financials & Real Estate | −0.60 | 0.170 |

## Files
| File | Description |
|---|---|
| `SP500_Health_vs_Returns.ipynb` | Full analysis: data construction, descriptive statistics, regressions, robustness, discussion |

## Reproducing
Open the notebook in Google Colab and run all cells. Data are downloaded automatically (SPY holdings from State Street; financials, prices, and sectors via `yfinance`) and cached to Google Drive.

## Limitations
One-year window; survivorship bias from a post-period constituent list; negative-equity firms and most financials excluded; `yfinance` is an unofficial data source; association, not causation.

## Tools
Python (pandas, statsmodels, matplotlib, yfinance), SQL (sqlite3), Google Colab
