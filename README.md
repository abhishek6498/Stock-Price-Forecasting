# 📈 Stock Forecasting & Portfolio Optimization with LSTM

This project applies deep learning techniques to predict stock prices for 65 companies using LSTM models and identify the top-performing stocks to construct an optimized portfolio. The selected stocks are ranked based on a custom KPI score that integrates return, volatility, and risk-adjusted performance (Sharpe Ratio).

## 🧠 Objective

- Predict stock prices using LSTM neural networks.
- Evaluate the prediction performance using MAPE.
- Compute key financial metrics: Annualized Return, Annualized Volatility, Sharpe Ratio.
- Rank stocks using a custom score formula.
- Select top 10 symbols for portfolio construction.

## ✅ Actions Taken

- **Data Collection**: Historical stock price data for 65 companies.
- **Preprocessing**: Normalization, reshaping for LSTM input.
- **Modeling**: Built and trained LSTM models per stock symbol.
- **Evaluation**: Calculated MAPE for each symbol and retrained models where MAPE > 30%.
- **KPI Computation**: Annualized return, volatility, and Sharpe ratio calculated from test predictions.
- **Scoring**: Combined metrics into a single score:  
  `score = annualized_return - annualized_volatility + sharpe_ratio`
- **Portfolio Selection**: Top 10 symbols selected using the custom score.

## Data:
https://drive.google.com/file/d/1mssybH4Bo34UPPClWSo8-HOXF8qTREGT/view?usp=sharing
