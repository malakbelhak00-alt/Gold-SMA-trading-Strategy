# Quantitative Gold Market & SMA Crossover Strategy Analysis

A quantitative finance project analyzing historical Gold Futures (`GC=F`) data over a 5-year period and backtesting a Simple Moving Average (SMA 50 / SMA 200) crossover trading strategy against a standard Buy & Hold benchmark.

## 📊 Project Overview

This notebook implements an end-to-end quantitative analysis pipeline in Python, covering data extraction, risk-adjusted return metrics, technical signal generation, and performance visualization.

### Key Analytical Steps
1. **Data Acquisition:** Automated retrieval of 5 years of daily historical price data for Gold Futures (`GC=F`) via `yfinance`.
2. **Return Metrics:** Computation of daily simple returns and logarithmic returns.
3. **Risk & Performance Evaluation:**
   - Annualized Return & Annualized Volatility
   - Sharpe Ratio (risk-adjusted performance)
   - Maximum Drawdown (downside risk assessment)
4. **Technical Indicators & Signals:**
   - Calculation of 50-day (`SMA 50`) and 200-day (`SMA 200`) moving averages.
   - Identification of **Golden Cross** (bullish) and **Death Cross** (bearish) trading signals.
5. **Strategy Backtesting:** Comparative performance evaluation between the **SMA Crossover Strategy** and a passive **Buy & Hold** approach.
6. **Data Visualization:** Multi-panel financial charts displaying price action, moving average crossovers, and cumulative returns.

## 🛠️ Technologies & Libraries

- **Python 3**
- **yfinance** – Financial market data extraction
- **Pandas & NumPy** – Time-series manipulation and quantitative calculations
- **Matplotlib** – Financial charting and performance visualization

## 🚀 How to Run

1. Open `Gold_Trading_Strategy.ipynb` directly in Google Colab using the **Open in Colab** badge inside the notebook.
2. Run all cells (`Runtime` -> `Run all`) to fetch the latest market data and reproduce the metrics and charts.
3. 
