# Algorithmic Trading Backtesting Platform
### HW2 — Alpaca Historical Market Data

Backtests three algorithmic trading strategies on 5+ years of daily OHLCV data
fetched from the [Alpaca Markets API](https://alpaca.markets) and answers:
**Which strategy performs best on a risk-adjusted basis?**

---

## Strategies

| # | Strategy | Indicators | Categories |
|---|----------|-----------|------------|
| 1 | Trend Following | MACD, SMA-50, EMA-20/50 | Trend |
| 2 | Mean Reversion | RSI, Bollinger Bands | Momentum + Volatility |
| 3 | Custom (EMA × OBV × RSI × ATR) | EMA-20/50, OBV, RSI, ATR | Trend + Volume + Momentum + Volatility |
| — | Buy & Hold baseline | — | — |

**7 technical indicators implemented** across all four required categories:

| Category | Indicators |
|----------|-----------|
| Trend | SMA (20, 50), EMA (20, 50), MACD (12/26/9) |
| Momentum | RSI (14) |
| Volatility | Bollinger Bands (20, 2σ), ATR (14) |
| Volume | OBV |

---

## Quick Start

### 1. Install dependencies
```bash
pip install -r requirements.txt
```

### 2. Set up API credentials
Create a `.env` file in this directory (same format as hw1):
```
ALPACA_API_KEY=your_key_here
ALPACA_SECRET_KEY=your_secret_here
```

Or symlink your existing hw1 `.env`:
```bash
ln -s ../project_alpaca_hw1/.env .env
```

### 3. Launch the notebook
```bash
jupyter notebook backtesting_platform.ipynb
```

Run all cells top-to-bottom. Change `TICKER` in cell 2 to test different symbols
(AAPL, MSFT, SPY, QQQ, NVDA).

---

## Project Structure

```
project_alpaca_hw2/
├── backtesting_platform.ipynb   ← Main notebook (run this)
├── build_notebook.py            ← Script that generates the .ipynb
├── src/
│   ├── data_fetcher.py          ← Alpaca API wrapper
│   ├── indicators.py            ← 7 technical indicator functions
│   ├── strategies.py            ← Signal generators for all 3 strategies
│   ├── backtester.py            ← Reusable backtesting engine
│   ├── metrics.py               ← Performance metric calculations
│   └── visualizations.py       ← Chart generation
├── charts/                      ← Saved PNG charts (auto-generated)
├── data/                        ← Cached CSV data (auto-generated)
├── requirements.txt
└── README.md
```

---

## Backtesting Assumptions

- **Initial capital:** $100,000
- **Position sizing:** Long-only, full capital deployment
- **Execution:** Signals execute at the *next* bar's open (no look-ahead bias)
- **Leverage:** None
- **Commissions:** None (can be added via `commission` parameter in `run_backtest`)

---

## Performance Metrics

| Metric | Description |
|--------|-------------|
| Total Return | (Final − Initial) / Initial |
| CAGR | Compound Annual Growth Rate |
| Volatility | Annualised std dev of daily returns |
| Sharpe Ratio | Excess return / volatility (rf = 5%) |
| Sortino Ratio | Excess return / downside deviation |
| Max Drawdown | Largest peak-to-trough decline |
| Win Rate | % of trades that were profitable |

---

## Charts Generated

| File | Description |
|------|-------------|
| `{TICKER}_trend_following.png` | Price + MACD + RSI with buy/sell markers |
| `{TICKER}_mean_reversion.png` | Price + BB + RSI with signals |
| `{TICKER}_custom_strategy.png` | Price + MACD + RSI with signals |
| `{TICKER}_equity_curves.png` | Normalised portfolio value comparison |
| `{TICKER}_drawdowns.png` | Drawdown comparison for all strategies |
| `{TICKER}_metrics_bars.png` | Side-by-side metric bar charts |
