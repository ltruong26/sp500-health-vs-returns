# Do Financial Ratios Predict Stock Returns? Evidence from the S&P 500

**Author:** Lisa Truong · M.A. Applied Economics, San Jose State University

## Question
Did S&P 500 companies with healthier finances in 2024 beat the market over the next year?

## Data
- **Companies:** S&P 500 list from SPY's official holdings file (State Street)
- **Financials:** latest annual reports as of fall 2024, pulled with yfinance (Yahoo Finance)
- **Returns:** stock prices Nov 2024 – Nov 2025; excess return = stock return − SPY return
- **Final sample:** 412 companies, after cleaning

## Method
OLS regression with heteroskedasticity-robust (HC1) standard errors:

ExcessReturn = β₀ + β₁·Margin + β₂·ROA + β₃·Debt-to-Equity + β₄·Current Ratio + β₅·ln(Assets) + Sector dummies + ε

Also included: SQL summary by sector, outlier checks, winsorizing, and a multicollinearity check (VIF).

## Key Findings
- The S&P 500 returned **20.9%**, and only **29.6%** of companies beat it.
- **None of the financial health ratios** significantly predicted excess returns (5% level).
- **Sector mattered:** Basic Materials, Consumer Defensive, Healthcare and Real Estate significantly lagged Utilities by about 28–32 percentage points.
- The model explains about **14%** of the variation in excess returns (R² = 0.142). The rest likely reflects investor expectations not captured in past reports.

**Bottom line:** financial health did not predict beating the market, but sector did.

## Data Cleaning Highlights
- Filled in blank sector labels from the holdings file using Yahoo Finance
- Removed 32 companies with negative equity (debt-to-equity is meaningless for them)
- Capped extreme ratio values at the 1st/99th percentiles

## Limitations
One year only · survivorship bias (today's S&P 500 list) · banks mostly excluded (no current ratio) · a few extreme winners influence the trend · association, not causation

## Tools
Python (pandas, NumPy, statsmodels, matplotlib, yfinance) · SQL (SQLite) · Google Colab

## Files
- `SP500_Health_vs_Returns.ipynb`: full analysis with code, charts and results
- `sp500_health_returns.csv`: final cleaned dataset
