# Quantitative Analysis & Strategy Backtesting: Gold Futures (GC=F) Over a 5-Year Horizon

## 1. Abstract
This study conducts a quantitative evaluation of Gold Futures (`GC=F`) price dynamics over a 5-year historical period. The primary objective is to test the efficacy of a trend-following algorithmic strategy—specifically the **Simple Moving Average (SMA 50 / SMA 200) Crossover**—against a passive **Buy & Hold** benchmark. By examining risk-adjusted return metrics, volatility, and drawdown exposure, this research highlights the trade-offs between capturing maximum upside momentum and preserving capital during market downturns.

---

## 2. Methodology & Analytical Framework
The empirical analysis is structured around daily historical price data retrieved via the Yahoo Finance API (`yfinance`). The quantitative pipeline executes the following steps:

* **Return Computation:** Calculation of both daily arithmetic returns and logarithmic returns to normalize price series and measure compounding growth.
* **Risk & Performance Metrics:**
  * **Annualized Return & Volatility:** Standardized metrics to assess yearly growth rates relative to price dispersion.
  * **Sharpe Ratio:** Measurement of excess return per unit of total volatility, evaluating risk-adjusted efficiency.
  * **Maximum Drawdown (MDD):** Identification of the largest peak-to-trough decline to quantify downside risk exposure.
* **Algorithmic Signal Generation:** Implementation of a dual moving average system:
  * **Golden Cross (Bullish Signal):** Triggered when the short-term `SMA 50` crosses above the long-term `SMA 200`, initiating a long position.
  * **Death Cross (Bearish Signal):** Triggered when the `SMA 50` crosses below the `SMA 200`, liquidating the position to avoid prolonged downtrends.

---

## 3. Empirical Findings & Market Behavior (5-Year Review)

### A. Macro Trend Dynamics
Over the 5-year observation window, Gold Futures exhibited a pronounced structural uptrend, particularly accelerating in the latter half of the period. The asset experienced sustained bullish momentum punctuated by periodic consolidation phases and short-term corrections.

### B. Signal Frequency & Execution
The `SMA 50 / SMA 200` model generated a total of **4 primary regime signals** (2 Golden Cross buy signals and 2 Death Cross exit signals). This low-frequency signal generation confirms that the strategy filters out short-term market noise and focuses exclusively on major macroeconomic trend shifts.

### C. Comparative Strategy Performance

| Evaluation Dimension | Passive Benchmark (Buy & Hold) | Algorithmic Strategy (SMA 50/200) |
| :--- | :--- | :--- |
| **Cumulative Return** | **Superior** (Captured the entirety of the 5-year secular bull run). | **Moderate** (Lagging indicators delayed entry and exit points). |
| **Downside Protection** | **Exposed** (Fully absorbed all market corrections and drawdowns). | **Defensive** (Exited the market into cash during bearish regimes). |
| **Trading Frequency** | Single entry at inception. | Low-frequency (4 major structural trades). |

---

## 4. Conclusion & Quantitative Takeaways
The empirical results demonstrate a classic quantitative finance trade-off:
1. **Trend Capture vs. Indicator Lag:** In a strongly trending bull market, a passive **Buy & Hold** approach outperforms moving average crossover systems. Because `SMA 50` and `SMA 200` are lagging indicators, the algorithm sacrifices the initial phase of a rally before confirming an uptrend and surrenders a portion of peak profits before confirming a reversal.
2. **Capital Preservation:** Despite lower absolute returns, the **SMA Crossover Strategy** serves as an effective risk-management mechanism. By stepping out of the market during Death Cross regimes, the algorithm stabilizes the equity curve and mitigates severe drawdown risk.

### Future Research Directions
To improve risk-adjusted returns (Sharpe Ratio) and reduce entry lag, subsequent iterations of this research will explore:
* Replacing Simple Moving Averages with **Exponential Moving Averages (EMA)** to assign greater weight to recent price action.
* Integrating volatility filters (such as **ATR** or **Bollinger Bands**) to avoid false signals during sideways market consolidation.
* 
