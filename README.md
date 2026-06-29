README

This repository contains code and data for an MSc dissertation titled Evaluating the Effectiveness of Large Language Model-Based Sentiment Analysis for A-Share Investment Decision-Making in China.

The project studies whether large language models can improve sentiment analysis and trading performance in the Chinese stock market.

The main research includes three parts. First, sentiment classification using multiple models including AliNLP, JD RoBERTa and Qwen-Plus. Second, evaluation of model performance against human labeled data. Third, construction of sentiment based trading strategies and backtesting.

The repository contains two main folders. The data folder includes datasets and experimental outputs for RQ1 and RQ2. The script folder includes all code for data collection, sentiment analysis and trading strategy implementation.

The RQ1 section includes sentiment model implementation and comparison results. The RQ2 section includes trading strategy construction and backtesting code.

The data used in this study comes from StockBar forum posts for CNOOC stock, together with market data from AKShare and related trading calendar data.

To reproduce the results, run the scripts in data collection first, then run RQ1 models, and finally run RQ2 trading strategy scripts.

All results including model outputs, evaluation metrics and backtesting results are stored in the data output folders.

This project is for academic research only and is not investment advice.

The full project can be reproduced using the code and data in this repository.
