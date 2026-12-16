# Miscellaneous Projects
This repository contains a selection of applied projects in statistics, data analysis, and quantitative modeling. The projects span class assignments, organizational analyses, and personal explorations, demonstrating reproducible workflows, data visualization, and analytical problem-solving across different domains.

## Projects
### 1. Austin Animal Shelter Intake Analysis

A comprehensive class project analyzing seasonal trends in over 150,000 animal intakes at the Austin Animal Center, focusing on seasonal and species-specific patterns. Correlation and regression analyses revealed temperature as a key driver of intake trends, providing insights for data-driven resource allocation and operational planning.

### 2. SIG Financial Forecasting

This notebook highlights financial forecasting material that I taught during my time as Director of Quantitative Analysis for the Sustainable Investment Group (SIG) at UCSD. It includes modules on **GARCH and ARIMA modeling** for volatility and returns forecasting, as well as **Sharpe Ratio and Beta analysis** for portfolio and risk evaluation. The workflows showcase forecasting methods, data manipulation, and teaching-oriented examples of applied finance. 

*Example GARCH model, reproducible via [SIG Financial Forecasting.ipynb](SIG-Financial-Forecasting.ipynb)*  
<img src="SIG-GARCH-forecast.png" alt="Example GARCH Model" width="500">

### 3. S&P Winner/Loser Quantitative Backtest

A personal exploration testing whether yesterday's biggest S&P 500 mover is worth buying. Each day the strategy puts $10 into the stock with the largest one-day gain (winner) or largest one-day loss (loser), enters at the next close and holds for 0 to 30 trading days, then compares the result with SPY and Treasury bills (BIL) traded on the same dates and with random-pick baselines. A rolling test repeats the backtest across monthly-shifted 6-month windows from 2010 to 2026 to see how often each version beats the market, and how that changes in up and down markets.

*Example GARCH model, reproducible via [SIG Financial Forecasting.ipynb](filler)*  
<img src="filler" alt="filler" width="500">
