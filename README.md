# kim.ai
# project name: QuantFlow-Bot

## Introduction
Recovering my lost money in stock. 

## Key Features
Real-Time Stock Data Analysis

Real-time scraping and analysis of key technical indicators (RSI, MACD, moving averages, etc.) and financial statements data

Market trends and stock-specific momentum assessment

Strategy Backtesting

Yields, MDD (Maximum Drop) and win rate simulations of trading strategies using historical data

## Usage
1. Prerequisites
This program runs in a Python environment. You must install the required library and set the Securities Company API key.

Bash
pip install pandas numpy yfinance backtrader requests
2. API Settings (.env)
In the project root directory.Create an env file and account with a securities firm

Running backtesting
To test the historical rate of return of the strategy you created, run the following command.

Bash
python backtest.py --strategy MyCustomStrategy --ticker AAPL --period 5y
4. Run an automatic buy program
Enable bots to monitor the market in real time and make purchases when conditions are met.
Bash
python main.py --run-bot
## license
MIT License
