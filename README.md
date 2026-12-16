# Regime-Aware VaR and CVaR

Daily 99% VaR and CVaR for a SPY/TLT/GLD/USO portfolio from GARCH(1,1) volatility, a two-state HMM that flags turbulent markets, and macro shock scenarios.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/diegoramfin/Regime-Aware-Risk/blob/main/regime_aware_risk.ipynb)

## Data

Daily adjusted prices from Yahoo Finance, 2010 to 2024.

## What is inside

- A 50/30/10/10 portfolio of SPY, TLT, GLD and USO
- GARCH(1,1) one-step-ahead conditional volatility
- Parametric normal VaR and CVaR with a breach count
- A two-state HMM on portfolio returns, shaded on the VaR chart
- Four instantaneous macro shocks applied to the return distribution

## Results from the saved run

The 99% GARCH VaR is breached on 1.7% of days versus 1% expected, the usual sign that normal tails are too thin. The turbulent HMM state covers 7% of days. The worst scenario, a deflationary crash, costs 13.5% instantly.

## Running it

Open the notebook in Colab and run all cells; the first cell installs what it needs (yfinance, arch, hmmlearn). Locally, install the same packages with pip and run it in Jupyter. Data downloads need an internet connection and no API key.

## Known limitations

- GARCH and the HMM are fitted on the full sample.
- Normal VaR understates tail risk; a Student-t or filtered historical simulation would fit better.
- Scenario shocks are hand-set, not estimated.

## License

MIT
