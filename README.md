# Shipping Market Data Tracker  
### Baltic Dry Index Time-Series Analysis

## Business Context

This project simulates the work of a Junior Data Analyst at a freight brokerage firm.

The objective is to monitor global freight rate dynamics using the Baltic Dry Index (BDI) and identify structural patterns that may support trading and risk decisions.

---

## Business Question

- How are global freight rates evolving over time?
- Do freight rates exhibit momentum?
- Is volatility persistent?
- Can short-term returns be forecasted using simple time-series models?

---

## Key Metrics (KPIs)

- Daily Freight Rate
- Daily Percentage Change (Returns)
- 7-Day Moving Average
- 30-Day Rolling Volatility
- AR(1) Momentum Coefficient
- Forecast Error (MSE)

---

## Methodology

1. Data cleaning and preprocessing  
2. Feature engineering (moving average & rolling volatility)  
3. Distribution analysis (skewness & kurtosis)  
4. Autocorrelation and volatility clustering analysis  
5. AR(1) regression modeling  
6. Rolling window momentum analysis  
7. Out-of-sample forecast evaluation  

---

## Key Findings

- BDI returns exhibit heavy tails and non-normal behavior.
- Volatility clustering is present.
- Strong short-term momentum exists (β ≈ 0.68).
- Momentum weakens gradually over time.
- AR(1) improves forecast accuracy relative to a naive benchmark.
- Predictability persists across volatility regimes.

---

## Tools Used

- Python
- Pandas
- NumPy
- Matplotlib
- Statsmodels
- Scikit-learn

---

## How to Run

1. Clone the repository  
2. Install required libraries  
3. Open `bdi_time_series_analysis.ipynb`  
4. Run all cells  