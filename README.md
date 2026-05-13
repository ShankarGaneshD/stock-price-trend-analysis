# 📈 HDFC Bank Stock Price Trend Analysis & Forecasting

> An end-to-end time series analysis and forecasting project on HDFC Bank (NSE: HDFCBANK)
> using **7,000+ trading days** of historical data spanning **30 years (1995 – Present)**

---

## 🎯 Project Objective

HDFC Bank is one of India's most consistently performing large-cap banking stocks.
This project aims to:

- Analyze 30 years of historical price behavior and identify long-term trend patterns
- Measure volatility, daily returns and seasonal patterns across months and years
- Build an interactive candlestick chart for recent price action analysis
- Forecast future stock prices using Facebook Prophet with 95% confidence intervals
- Decompose the forecast to validate what the model learned independently

---

## 🔑 Key Findings at a Glance

| Finding | Value |
|---|---|
| Total Trading Days Analyzed | 7,000+ |
| Period Covered | 1995 – Present (30 Years) |
| Total Growth Since Listing | **67,802%** |
| ₹1 Lakh Invested in 1995 = | **₹6.78 Crores Today** |
| Positive Trading Days | Majority (>50%) |
| Major Volatility Events in 30 Years | Only **2** |
| Strongest Month Historically | **April** |
| Weakest Month Historically | **February** |
| Prophet 1-Year Forecast Return | **+32.3%** |

---

## 📊 The 5 Most Important Analytical Findings

### Finding 1 — 67,802% Total Growth Since Listing
HDFC Bank has delivered one of the most extraordinary wealth creation stories
in Indian stock market history. From its listing price to today, the stock has
grown 67,802% — turning ₹1 Lakh into ₹6.78 Crores over 30 years.

### Finding 2 — Higher Highs & Higher Lows Pattern (Long Term Uptrend)
Every major crash in HDFC Bank's history was followed by a recovery that
surpassed the previous all-time high. This pattern — called Higher Highs and
Higher Lows — is the textbook definition of a long-term uptrend and was
independently confirmed by the 200-day Moving Average remaining intact
throughout the stock's history except during one major crisis event.

### Finding 3 — Only 2 Volatility Events in 30 Years
Despite being a 30-year-old stock, HDFC Bank experienced significant volatility
spikes on only 2 occasions:
- **2004** — Indian General Election shock crash (market fell ~17% in a single day)
- **2020** — COVID-19 pandemic global market crash

Both events were followed by complete recovery and new all-time highs — confirming
the stock's fundamental strength.

### Finding 4 — Current Setup: Classic Accumulation Zone
At the time of analysis:
- Price is **below the 50-day MA** — short term bearish momentum
- Price is **above the 200-day MA** — long term uptrend intact
- 2024 recorded the **highest average price in 30 year history**
- Stock is currently in a pullback from 2024 highs

Every similar setup (below 50 MA but above 200 MA) in HDFC Bank's history
has preceded a recovery and reclaim of the 50 MA — suggesting the current
pullback may represent a potential accumulation zone.

### Finding 5 — Calendar Seasonality Driven by India's Financial Year
- **April is historically the strongest month** — driven by new financial year
  institutional inflows, Q4 earnings releases, and FII portfolio rebalancing
- **February is historically the weakest month** — driven by pre-Union Budget
  uncertainty causing institutional selling in banking stocks
- **Interesting discrepancy:** Prophet's yearly component showed March-May as
  the weakest period (vs February from simple averages) — revealing that ML
  seasonal decomposition and descriptive statistics capture different layers
  of the same underlying pattern

---

## 🛠️ Tools & Libraries

| Tool | Purpose |
|---|---|
| `yfinance` | Fetch real historical stock data directly from Yahoo Finance — free, no API key |
| `pandas` | Data manipulation, feature engineering, groupby analysis |
| `numpy` | Numerical calculations behind the scenes |
| `matplotlib` | Core chart plotting library |
| `seaborn` | Enhanced chart styling and aesthetics |
| `plotly` | Interactive candlestick chart with zoom and hover |
| `prophet` | Facebook's time series forecasting — trend + seasonality decomposition |

---

## 📁 Project Structure

```
stock-price-trend-analysis/
│
├── stock_analysis.ipynb           # Complete analysis notebook (15 sections)
├── requirements.txt               # All Python dependencies with versions
├── README.md                      # This file
│
└── images/                        # All exported chart images
    ├── 01_price_history.png       # 30 year closing price history
    ├── 02_moving_averages.png     # 20, 50, 200-day MA (last 3 years)
    ├── 03_returns_volatility.png  # Returns distribution + volatility
    ├── 04_seasonality.png         # Year-wise and month-wise analysis
    ├── 05_forecast.png            # Prophet 1-year forecast
    └── 06_components.png          # Trend + weekly + yearly decomposition
```

---

## 📈 Charts Built — What Each Shows

### Chart 1 — Full Price History (1995 to Present)
The complete 30-year closing price journey of HDFC Bank. The exponential
growth curve visually demonstrates the 67,802% total return since listing.
Sharp drops in 2004, 2008, 2020 are clearly visible — and so is the full
recovery after each one.

![Price History](images/01_price_history.png)

---

### Chart 2 — Moving Averages (Last 3 Years)
Plots the 20-day, 50-day, and 200-day moving averages alongside the closing price.
Key observations:
- 20 & 50 MA crossovers are frequent — used for short term trade signals
- 200 MA crossed the price only once in 30 years — during COVID crash
- Current price is below the 50 MA but above the 200 MA — pullback in uptrend

![Moving Averages](images/02_moving_averages.png)

---

### Chart 3 — Daily Returns & Volatility
Two charts side by side:
- **Left:** Distribution of daily returns — near-normal bell curve centered
  slightly above zero, confirming positive drift across 30 years
- **Right:** 20-day rolling volatility over time — flat baseline with only 2
  sharp spikes (2004 and 2020) showing volatility is rare and event-driven

![Returns Volatility](images/03_returns_volatility.png)

---

### Chart 4 — Seasonality Analysis
Two charts side by side:
- **Left:** Year-wise average closing price — clear upward staircase pattern
  with 2024 as the highest year on record, currently pulling back
- **Right:** Month-wise average daily returns — April as strongest (green),
  February as weakest (red), driven by India's financial year cycle

![Seasonality](images/04_seasonality.png)

---

### Chart 5 — Interactive Candlestick Chart (Last 6 Months)
Built with Plotly — professional trading platform style:
- OHLC candlesticks (green = up day, red = down day)
- Volume bars color-coded to match price direction
- 20 and 50-day MA lines overlaid
- Fully interactive — zoom, hover, click legend to show/hide

*(Run the notebook to interact with this chart)*

---

### Chart 6 — 1 Year Prophet Forecast
- Blue line = 30 years of actual historical price
- Orange line = Prophet's 1 year price forecast (+32.3%)
- Shaded band = 95% confidence interval (widens further into future)
- Dashed vertical line = exact point where history ends and forecast begins

![Forecast](images/05_forecast.png)

---

### Chart 7 — Prophet Forecast Components
What the model learned independently from 30 years of data:
- **Trend:** Smooth long-term upward curve with recent flattening near 2024 peak
- **Weekly:** Minimal variation across trading days
- **Yearly:** March-May trough, December-January peak — partially differs from
  Chart 4 average returns, revealing that different methods uncover different
  layers of the same seasonality

![Components](images/06_components.png)

---

## 🚀 How to Run

### Option 1 — Jupyter Notebook (Recommended)
```bash
# Clone the repository
git clone https://github.com/ShankarGaneshD/stock-price-trend-analysis.git

# Navigate into the folder
cd stock-price-trend-analysis

# Create images folder
mkdir images

# Install dependencies
pip install -r requirements.txt

# Launch Jupyter
jupyter notebook stock_analysis.ipynb
```

### Option 2 — Google Colab
1. Go to [colab.research.google.com](https://colab.research.google.com)
2. Click **File → Upload Notebook**
3. Upload `stock_analysis.ipynb`
4. Run all cells top to bottom

---

## 💡 Key Concepts Covered

| Concept | What It Means |
|---|---|
| Moving Average | Smooths price data to reveal underlying trend direction |
| Golden Cross | Short MA crosses above Long MA — bullish signal |
| Death Cross | Short MA crosses below Long MA — bearish signal |
| Daily Return | Percentage price change from previous trading day |
| Volatility | Standard deviation of daily returns — measures risk |
| Positive Drift | More up days than down days — sign of a healthy long term stock |
| Mean Reversion | Price pulls back toward average after extreme moves |
| Accumulation Zone | Price area where long term buyers typically enter positions |
| Prophet | Meta's open source time series forecasting library |
| Confidence Interval | Range within which actual outcome falls with 95% probability |
| Seasonality | Recurring patterns tied to specific calendar periods |
| Higher Highs & Lows | Each peak and trough is higher than the previous — uptrend pattern |

---

## ⚠️ Disclaimer

This project is built for **educational and portfolio purposes only**.
All price forecasts are statistical projections based on historical patterns.
This analysis does **not** constitute financial advice of any kind.
Past performance is not indicative of future results.
Always consult a **SEBI-registered investment advisor** before making
any investment decisions.

---

## 👤 About

**Shankar Ganesh D**
BCA Data Science — Amrita Vishwa Vidyapeetham, Mysuru
Pursuing Master of Data Science — Deakin University (via Great Lakes Institute)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue)](https://linkedin.com/in/shankar-ganesh-d-aa09a6280)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black)](https://github.com/ShankarGaneshD)
