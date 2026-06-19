# 📈 Stock Market Analysis and Price Movement Prediction (BBCA)

## Project Overview

This project analyzes historical stock data from Bank Central Asia (BBCA) and develops a machine learning model to predict future price movements.

The project demonstrates an end-to-end Data Analytics and Data Science workflow, including:

- Data Collection
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Feature Engineering
- Machine Learning Modeling
- Power BI Dashboard Development
- Business Insights Generation

---

## Objectives

- Analyze BBCA stock performance over time.
- Identify trends and market behavior using technical indicators.
- Predict next-day stock price direction using Machine Learning.
- Visualize insights through an interactive Power BI dashboard.

---

## Tools & Technologies

### Programming

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-Learn
- yfinance

### Visualization

- Power BI

### Development Environment

- VS Code
- Jupyter Notebook

---

## Dataset

Source:

- Yahoo Finance (BBCA.JK)

Period:

- 2022 – 2026

Features:

- Date
- Open
- High
- Low
- Close
- Volume

---

## Exploratory Data Analysis

Analysis performed:

- Stock Price Trend Analysis
- Daily Return Distribution
- Moving Average Analysis
- Volume Analysis
- Volatility Analysis

Key Findings:

- BBCA exhibited a long-term upward trend.
- Daily returns were concentrated around zero.
- Trading volume increased during major price movements.
- Market volatility remained moderate throughout the observation period.

---

## Feature Engineering

Additional features created:

- Return
- MA7
- MA30
- MA90
- EMA12
- EMA26
- RSI14
- Volatility7
- VolumeChange

Target Variable:

- 1 = Price increases tomorrow
- 0 = Price decreases tomorrow

---

## Machine Learning

Model:

- Random Forest Classifier

### Version 1

Features:

- Close
- Volume
- Return
- MA7
- MA30
- MA90

Accuracy:

```text
57.22%
```

### Version 2

Additional Features:

- EMA12
- EMA26
- RSI14
- Volatility7
- VolumeChange

Accuracy:

```text
59.00%
```

Improvement:

```text
57.22% → 59.00%
(+1.78%)
```

---

## Power BI Dashboard

### Page 1 – Executive Overview

- Latest Price
- Highest Price
- Total Volume
- Price Trend

![Overview](images/page1_overview.png)

---

### Page 2 – Technical Analysis

- Moving Average Analysis
- EMA Analysis
- RSI Analysis

![Technical Analysis](images/page2_technical_analysis.png)

---

### Page 3 – Machine Learning Results

- Model Accuracy Comparison
- Machine Learning Performance Summary

![Machine Learning](images/page3_machine_learning.png)

---

### Page 4 – Business Insights

- Key Findings
- Conclusions
- Business Recommendations

![Business Insights](images/page4_business_insights.png)

---

## Business Insights

- BBCA exhibited a strong long-term upward trend.
- Technical indicators provided useful market insights.
- Feature engineering improved model performance.
- The model performed better when predicting bearish movements.
- Stock price prediction remains challenging due to market volatility.

---

## Project Structure

```text
stock-market-analysis/
├── data/
├── notebooks/
├── dashboard/
├── images/
└── README.md
```

---

## Author

Fernando Zico Farelli

Information Systems Student

Aspiring Data Analyst & Data Scientist