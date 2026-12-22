### Luke Ledva

Harvard MBA | Systems Engineer | Former Marine Corps Officer | Quantitative Problem-Solving

- **Harvard Business School**, MBA candidate, Class of 2028
- **U.S. Naval Academy**, B.S. Systems Engineering (Robotics & Control Systems)
- **U.S. Marine Corps**, infantry officer and company commander

I'm interested in financial markets, statistics and building systems that turn data into decisions. I work mainly in Python.

#### Projects

**[Defense Procurement Alpha](https://github.com/luke-ledva/defense-procurement-alpha)**
Does U.S. defense procurement predict the financials of public defence contractors? Lagged, out-of-sample tests on four firms.
- Procurement growth tracks revenue growth at 90 to 180 day lags, but the link disappears once the company's own growth is controlled for, and it does not replicate in the 2024 holdout
- No gain in out-of-sample forecasts from procurement, and no detectable link to abnormal returns
- Holdout re-run after an independent audit; both versions reported. The audit found 14 issues, each fixed or disclosed
- Weekly prospective collection of USAspending snapshots, hashed and never overwritten
- Python (pandas, NumPy, scikit-learn), 21 automated tests, MIT licence

**[Quantitative Investment Research](https://github.com/luke-ledva/quantitative-investment-research)**
Does momentum predict U.S. industry returns? A reproducible study of 100 years of data (1926–2026).
- Signals built with no look-ahead, and a backtester that charges transaction costs on actual turnover
- In-sample results (1927–1989) checked against a held-out period (1990–2026)
- Newey-West t-statistics, Fama-MacBeth regressions, bootstrap confidence intervals
- Overfitting checks: a 144-setting parameter search, deflated Sharpe ratio, walk-forward selection
- Reports negative findings too. The signal is real, but it disappears once you control for stock-level momentum, and it has been weak since 2009.
- Python (pandas, NumPy, SciPy, scikit-learn), 36 automated tests

**[Market-Making Simulator](https://github.com/luke-ledva/market-making-simulator)**
How should a market maker set bid and ask prices while managing inventory risk? A Monte Carlo study of optimal quoting.
- Replicates Avellaneda & Stoikov (2008) and compares it with the exact optimal solution (Guéant, Lehalle & Fernandez-Tapia 2013)
- Simulator validated against the analytic optimum; the paper's approximation trails it on risk-adjusted P&L by 4% at moderate risk aversion and by up to 56% at high risk aversion
- Tests adverse selection, maximum-likelihood calibration of the fill model, and misspecified volatility
- Python (NumPy, SciPy), 22 automated tests

**[Volatility Risk Premium](https://github.com/luke-ledva/volatility-risk-premium)**
Do options sellers earn the gap between implied and realised S&P 500 volatility? A hedged short-straddle backtest, 1990–2026.
- Implied volatility (VIX) exceeds realised volatility in 86% of months; a delta-hedged short straddle earns about 1% of the index per month, in and out of sample
- Crash risk is the cost: negatively skewed returns, worst month −8.5% (September 2008)
- Costs cut the result by about two-thirds at realistic levels, and it breaks even at option bid-asks near 22% of premium
- Validated against the gamma-theta approximation; 18 automated tests

**[Portfolio Risk Engine](https://github.com/luke-ledva/portfolio-risk-engine)**
Portfolio construction on 90 years of U.S. industry returns: six rules, pre-specified hypotheses and a chronological out-of-sample test.
- Two rules reduce risk, as pre-specified. Risk parity's Sharpe advantage is significant only against monthly-rebalanced equal weight
- No Sharpe difference is significant against a cost-fair benchmark, so the project does not show an investable strategy
- Negative results are reported alongside the positive ones

**[Earnings Alpha Research Engine](https://github.com/luke-ledva/earnings-alpha-research)**
Do fundamental signals from 10-K and 10-Q filings predict stock returns over 5, 21 and 63 trading days?
- No fundamental signal passes the multiple-testing correction on the 2020–2025 holdout
- Survivorship bias is disclosed: the sample contains only companies with a ticker today
- Every audit issue and every exclusion is logged

**Project MidKnight** (U.S. Naval Academy capstone)
A 9.8-pound kinetic counter-drone system. It won Best Capstone Project and the Best Weapons Engineering Award. No public code or documentation.
