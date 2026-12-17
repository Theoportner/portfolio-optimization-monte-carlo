# Portfolio Optimization & Monte Carlo Simulation

## Overview

This project explores quantitative portfolio construction and risk-return analysis using Python, applying concepts learned during the CFA Institute Python Programming Fundamentals Practical Skills Module.

## Methodology

- Historical equity data acquisition using Yahoo Finance
- Financial data cleaning and exploratory analysis
- Daily returns and correlation analysis
- Portfolio construction and asset allocation
- Monte Carlo simulation of 10,000 portfolio allocations
- Sharpe ratio maximization among sampled portfolios
- Financial data visualization

## Results Visualization

![Monte Carlo Portfolio Simulation](risk_return.png)

## Parameters

- Investment universe: 10 US-listed equities
- Historical portfolio analysis: 2014–2025
- Initial investment: $1,000,000
- Assumed annual risk-free rate: 3%

## Technologies

Python, Pandas, NumPy, Plotly, Matplotlib, Seaborn and yfinance.

## Limitations

The analysis is based on historical data and does not include out-of-sample validation, transaction costs or taxes. The best sampled portfolio is not necessarily a globally optimal allocation.

## Author

Théo Portner
