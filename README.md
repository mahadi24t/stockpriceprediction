# Enhancing Stock Market Prediction on Big Data: A Hybrid Deep Learning Model Integrating Time-Series and Sentiment Analysis

---

## Domain Selection and Dataset Acquisition

**Domain:** Quantitative Finance & Predictive Analytics

This project addresses the complex challenge of stock market forecasting by combining two large, distinct, and heterogeneous datasets:

1. **Structured Time-Series Data:** Historical daily stock data for 80 major stocks across four key sectors (Technology, Financial, Healthcare, and Consumer & Retail) spanning January 2009 - December 2020. Data sourced from Yahoo Finance API, containing over 230,000 records with features like Open, High, Low, Close, Volume, and engineered technical indicators (e.g., SMA, Volatility).

2. **Unstructured Text Data:** Financial news dataset from Kaggle ("Daily Financial News for 6000+ Stocks") containing over 1.4 million news headlines from 2009 to mid-2020. This unstructured text data is processed to extract meaningful sentiment signals.

The combination of high **Volume**, **Variety**, and **Velocity** establishes this as a Big Data project.

---

## Problem Statement

Traditional stock market forecasting models face several limitations:

- Exclusive reliance on price and volume data, ignoring public and investor sentiment.
- Difficulty integrating unstructured text data such as financial news headlines.
- Research gap identified in academic literature for integrating sentiment data to enhance predictive power.

This project aims to design and implement a scalable Big Data solution that enriches historical price data with sentiment, enabling nuanced machine learning models to forecast both stock price (regression) and next-day direction (classification).

---

## Project Objectives

1. **Engineer a Big Data Integration Pipeline:** Acquire, clean, and merge large-scale structured and unstructured datasets into a feature-rich master dataset.

2. **Implement Scalable Processing with Apache Spark:** Utilize Spark to manage and process large integrated data with a partitioning strategy by `Symbol` and `Year` for high performance.

3. **Develop Hybrid Predictive Models:**
   - Random Forest classifier to predict next-day stock price direction (Up/Down).
   - Hybrid CNN-LSTM deep learning model to predict actual stock price.

4. **Conduct Rigorous Model Evaluation:** Evaluate models using metrics like Accuracy, Precision, Recall (classification), RMSE (regression), and perform Exploratory Data Analysis (EDA) for insights.

---

## Data Mining Goals

- **Prediction (Classification):** Predict if a stock's closing price will be higher (1) or lower/same (0) the next day.
- **Prediction (Regression):** Predict the exact next-day closing price.
- **Pattern Discovery (EDA):** Identify volatile stocks, correlation between sentiment and returns, and sector performance trends.

---

## Installation and Setup

Install necessary libraries for data processing, Spark, and deep learning:

```bash
pip install pyspark pandas tensorflow vaderSentiment scikit-learn matplotlib seaborn yfinance
```

---

## Data Acquisition and Processing

- Download historical stock data for 80 major stocks (2009-2020) using Yahoo Finance API.
- Process financial news headlines dataset from Kaggle, filter relevant stocks, and clean data.
- Merge stock data with news headlines, calculate technical indicators and sentiment scores using VADER.
- Partition data using Apache Spark by `Symbol` and `Year` for scalable processing.
- Prepare model-ready datasets with feature scaling and sequence creation for time-series modeling.

---

## Modeling Approach

### Classification Model

- Random Forest classifier trained to predict next-day price direction.
- Features include technical indicators and sentiment scores.
- Evaluated using accuracy, precision, recall, and confusion matrix.

### Regression Model

- Hybrid CNN-LSTM deep learning model to predict next-day closing price.
- Captures spatial patterns (CNN) and temporal dependencies (LSTM).
- Trained with early stopping to prevent overfitting.
- Evaluated using RMSE and MAE metrics.

---

## Model Evaluation and Results

- Classification model achieved directional accuracy of approximately 51.75%, indicating a predictive edge over random chance.
- Regression model achieved low RMSE and MAE, accurately capturing price trends.
- Visualizations include confusion matrix, training loss curves, and actual vs predicted price plots.

---

## Exploratory Data Analysis (EDA)

- Average sentiment scores and volatility by stock.
- Correlation between sentiment and daily returns.
- News volume distribution among top stocks.
- Market trends over time and sector performance.
- Monthly returns heatmap and trading volume vs volatility analysis.
- Demonstrated performance improvements from data partitioning.

---

## Conclusion

This project successfully engineered a robust, scalable Big Data pipeline integrating structured stock data with unstructured news sentiment. The use of Apache Spark and hybrid modeling techniques resulted in effective predictive models, fulfilling the objectives and addressing key challenges in stock market forecasting.

---

## Future Work

- Incorporate macroeconomic indicators for enriched features.
- Use advanced NLP models (e.g., BERT) for nuanced sentiment analysis.
- Enhance model architecture with attention mechanisms.
- Transition to real-time prediction with streaming data frameworks like Spark Streaming or Apache Kafka.

---

## References

1. Shah, J., Vaidya, D., & Shah, M. (2022). *A comprehensive review on multiple hybrid deep learning approaches for stock prediction.* Intelligent Systems with Applications, 16, 200111.

2. Aenlle, M. (2020). *Daily Financial News for 6000+ Stocks.* Kaggle. [Dataset link](https://www.kaggle.com/datasets/miguelaenlle/daily-financial-news).

3. Aroush, R. (2024). *yfinance - Yahoo! Finance market data downloader.* [GitHub](https://github.com/ranaroussi/yfinance).

4. Hutto, C.J. & Gilbert, E.E. (2014). *VADER: A Parsimonious Rule-based Model for Sentiment Analysis of Social Media Text.* ICWSM-14.

5. The Apache Software Foundation. (2023). *Apache Spark™ - Unified Analytics Engine for Big Data.* [https://spark.apache.org/](https://spark.apache.org/).

6. TensorFlow Developers. (2024). *TensorFlow.* [https://www.tensorflow.org](https://www.tensorflow.org).

7. Scikit-learn Developers. (2024). *scikit-learn: Machine Learning in Python.* [https://scikit-learn.org](https://scikit-learn.org).

---


