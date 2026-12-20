### Luke Ledva

Harvard MBA | Systems Engineer | Former Marine Corps Officer | Quantitative Problem-Solving

- **Harvard Business School**, MBA candidate, Class of 2028
- **U.S. Naval Academy**, B.S. Systems Engineering (Robotics & Control Systems)
- **U.S. Marine Corps**, infantry officer and company commander

I'm interested in financial markets, statistics and building systems that turn data into decisions. I work mainly in Python.

#### Projects

**[Quantitative Investment Research](https://github.com/luke-ledva/quantitative-investment-research)**
Does momentum predict U.S. industry returns? A reproducible study of 100 years of data (1926–2026).
- Signals built with no look-ahead, and a backtester that charges transaction costs on actual turnover
- In-sample results (1927–1989) checked against a held-out period (1990–2026)
- Newey-West t-statistics, Fama-MacBeth regressions, bootstrap confidence intervals
- Overfitting checks: a 144-setting parameter search, deflated Sharpe ratio, walk-forward selection
- Reports negative findings too. The signal is real, but it disappears once you control for stock-level momentum, and it has been weak since 2009.
- Python (pandas, NumPy, SciPy, scikit-learn), 36 automated tests

**Project MidKnight** (U.S. Naval Academy capstone)
A 9.8-pound kinetic counter-drone system. It won Best Capstone Project and the Best Weapons Engineering Award. No public code or documentation.
