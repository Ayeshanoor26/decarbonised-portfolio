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
| ICLN (clean energy) | -7.0% | 28.3% | -0.39 | 0.95 | -16.8% | -53.8% |
| XLE (oil & gas) | 20.4% | 25.6% | 0.65 | 0.53 | +13.2% | -26.0% |
| SPY (market) | 10.1% | 17.6% | 0.35 | 1.00 | 0.0% | -24.5% |
| Green tilt (80% SPY + 20% ICLN) | 6.9% | 18.0% | 0.17 | 0.99 | -3.2% | -22.6% |
| Brown tilt (80% SPY + 20% XLE) | 12.7% | 16.6% | 0.53 | 0.91 | +3.1% | -18.3% |

Period: December 2021 to December 2026 (5 years of daily data). Risk-free rate: about 4% a year (average 13-week T-bill yield).

![Growth of $10,000](growth_chart.png)

## Key findings
1. **Oil & gas beat clean energy by a wide margin.** XLE returned 20.4% a year with the best Sharpe ratio (0.65), while ICLN lost 7.0% a year, had a negative Sharpe ratio (-0.39) and fell 53.8% from its peak. $10,000 in XLE grew to about $25,000, while the same amount in ICLN shrank to about $7,000.
2. **Clean energy carried market-like risk without the reward.** ICLN's beta was close to 1 (0.95), so CAPM expected a return of about 9.8% a year; its actual return was 16.8 points lower (negative alpha). XLE had a low beta (0.53) and a large positive alpha (+13.2%), because oil and gas prices follow their own cycle.
3. **A green tilt cost about 3 percentage points a year.** Moving 20% of a market portfolio into clean energy cut annual return from 10.1% to 6.9% and slightly raised volatility. A 20% brown tilt raised return to 12.7% and lowered volatility and drawdown, helped by XLE's low correlation with the market.
4. **What it means for climate finance.** The period covers the 2022 energy-price shock after Russia's invasion of Ukraine, which lifted fossil-fuel profits, and rising interest rates, which hurt capital-heavy renewable companies. Clean energy recovered strongly in 2025–26, but not enough to make up for earlier losses. For a bank or investor setting a decarbonisation target, the lesson is that a green portfolio can underperform over five years, so climate targets need a long horizon, diversification and an assessment of transition risk rather than a bet on short-term returns.

## Limitations
Five years is a short window and results depend on the start and end dates. Portfolios are rebalanced daily with no transaction costs. Past returns do not predict future returns.

## How to run
Open `decarbonised_portfolio.ipynb` in [Google Colab](https://colab.research.google.com/) and choose **Runtime → Run all**.

## Author
Ayesha Noor, BBA (Banking & Finance), University of the Punjab
