# japan-equity-capm-analysis
CAPM beta and equity risk premium estimation for SoftBank Group (9984.T) against TOPIX (1306.T) using Python. Includes regression, visualization, and market interpretation.
# CAPM Beta and Risk Premium Estimation – SoftBank Group (9984.T)

This project estimates the **CAPM beta** and **equity risk premium** of  
**SoftBank Group (9984.T)** relative to the **TOPIX index (1306.T)** using Python.  
It applies regression analysis on daily excess returns, visualizes the results, and interprets the findings in the context of the Japanese equity market.

---

## Overview

- **Objective:** Quantify the market sensitivity (β) and equity risk premium of SoftBank Group in comparison to TOPIX.
- **Model:** Capital Asset Pricing Model (CAPM)  
  \[
  R_i - R_f = \alpha + \beta (R_m - R_f) + \varepsilon
  \]
- **Market Proxy:** TOPIX ETF (1306.T)  
- **Risk-free Rate:** Constant (0%) assumption  
- **Language:** Python (`pandas`, `statsmodels`, `yfinance`, `matplotlib`)
- **Period:** 2018–2025 (daily data)

---

## Methodology

1. Fetch daily adjusted closing prices of **SoftBank Group (9984.T)** and **TOPIX ETF (1306.T)** via Yahoo Finance.  
2. Compute daily log returns and excess returns (over the assumed risk-free rate).  
3. Perform an OLS regression to estimate α, β, and R².  
4. Calculate the annualized equity risk premium (mean of market excess return).  
5. Visualize regression line and scatter of excess returns.

---

## Results (Sample Output)

| Metric | Value |
|---------|--------|
| **β (Market Sensitivity)** | 1.36 |
| **α (Annualized)** | -0.43% |
| **R²** | 0.33 |
| **Equity Risk Premium (Annualized)** | 8.6% |

**Interpretation:**
- SoftBank Group shows **high sensitivity** to market movements (β ≈ 1.36).  
- Slightly **negative α**, suggesting minor underperformance relative to CAPM expectation.  
- Estimated **Japanese equity risk premium ≈ 8.6%**, reflecting high volatility in recent years.

---

## Key Insights

- CAPM regression captures how SoftBank’s returns co-move with the Japanese equity market.  
- A β above 1 implies **leveraged exposure** to market trends.  
- The elevated risk premium highlights the **volatile nature** of Japan’s recent equity environment.  
- This project demonstrates practical application of **quantitative finance and econometric modeling**.

---

## Tools & Libraries

- **Python 3.12+**
- `pandas`, `numpy` — data handling
- `yfinance` — market data collection
- `statsmodels` — regression analysis
- `matplotlib` — visualization

---

## How to Run

```bash
# clone the repository
git clone https://github.com/your-username/capm-softbank-topix.git
cd capm-softbank-topix

# create and activate virtual environment
python3 -m venv .venv
source .venv/bin/activate

# install dependencies
pip install -r requirements.txt

# run the script
python capm_softbank.py
