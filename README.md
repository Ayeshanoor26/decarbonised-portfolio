# Decarbonised portfolio: clean energy vs oil & gas vs the market

A Python analysis comparing a clean-energy ETF, an oil & gas ETF and the broad US market over the last five years. It also tests what happens when a market portfolio is tilted towards clean energy ("green") or fossil energy ("brown").

## Question
Has clean energy rewarded investors for its risk compared with fossil energy and the market, and what does a green tilt cost or add to a market portfolio?

## Data
- Daily adjusted closing prices, 5 years, downloaded with [yfinance](https://pypi.org/project/yfinance/)
- `ICLN`: iShares Global Clean Energy ETF
- `XLE`: Energy Select Sector SPDR Fund (oil & gas)
- `SPY`: SPDR S&P 500 ETF (market benchmark)
- Risk-free rate: average 13-week US Treasury bill yield (`^IRX`)

## Methods
- Daily returns, annualised return (CAGR) and volatility
- Sharpe ratio
- CAPM beta against SPY, CAPM expected return and alpha
- Maximum drawdown and correlation
- Three portfolios: 100% SPY, 80% SPY + 20% ICLN (green tilt), 80% SPY + 20% XLE (brown tilt)

## Results
| | Annual return | Volatility | Sharpe | Beta | Alpha | Max drawdown |
|---|---|---|---|---|---|---|
| ICLN | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| XLE | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| SPY | [ ] | [ ] | [ ] | 1.00 | 0.0% | [ ] |
| Green tilt | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |
| Brown tilt | [ ] | [ ] | [ ] | [ ] | [ ] | [ ] |

Period: [start date] to [end date]. Risk-free rate: [ ]%.

![Growth of $10,000](growth_chart.png)

## Key findings
1. [Write your first finding here]
2. [Second finding]
3. [What this means for an investor or bank setting a decarbonisation target]

## Limitations
Five years is a short window and results depend on the start and end dates. Portfolios are rebalanced daily with no transaction costs. Past returns do not predict future returns.

## How to run
Open `decarbonised_portfolio.ipynb` in [Google Colab](https://colab.research.google.com/) and choose **Runtime → Run all**.

## Author
Ayesha Noor, BBA (Banking & Finance), University of the Punjab
