# 📈 FX Lakehouse Forecasting

## Overview

This project implements an **end-to-end FX (Foreign Exchange) forecasting pipeline** using a **Lakehouse architecture** on **Databricks**.  
It ingests historical exchange rates via API, processes them through **Bronze, Silver and Gold layers**, applies **time series models (ARIMA / SARIMAX)**, and generates **six-month forecasts** with full **model validation**.

The solution is designed to be **cloud-native**, **auditable**, and **production-oriented**, following best practices in data engineering and machine learning.

---

## 🎯 Objectives

- Build a scalable FX data pipeline using Databricks and Delta Lake  
- Model historical FX rates with trend and seasonality  
- Generate short-term forecasts (6 months ahead)  
- Validate model performance using standard error metrics  
- Produce analytics-ready outputs for dashboards and reporting  

---

## 🏗️ Architecture (Lakehouse)
API (Alpha Vantage)
↓
Bronze Layer (raw FX rates)
↓
Silver Layer (cleaned & aligned FX series)
↓
Gold Layer (ML-ready time series)
↓
Forecast & Validation


### Layers description

- **Bronze**: Raw daily FX rates ingested from API, stored as Delta tables without transformations.  
- **Silver**: Cleaned and standardised FX series, aligned by date and currency pairs.  
- **Gold**: Final curated datasets optimised for machine learning and time series modelling.

---

## 💱 Currency Pairs

The project focuses on three FX pairs:

- USD → BRL  
- USD → NZD  
- BRL → NZD (including synthetic reconstruction via USD pivot when needed)

---

## 🤖 Modelling Approach

- **Models used**:  
  - ARIMA  
  - SARIMAX (with seasonality)

- **Features**:  
  - Trend  
  - Seasonal components (weekly seasonality)

- **Forecast horizon**:  
  - 6 months (~180 days)

Models are trained and evaluated **per currency pair**, allowing tailored behaviour for different FX dynamics.

---

## ✅ Model Validation

Validation is performed using a **time-based hold-out strategy** on the **Gold Layer**:

- Last 6 months of historical data used as test set  
- Forecasts compared against known actual values  

### Metrics

| Metric | Description |
|--------|------------|
| **MAE** | Mean Absolute Error |
| **RMSE** | Root Mean Squared Error |
| **MAPE** | Mean Absolute Percentage Error |

### Results summary

| Pair | MAE | RMSE | MAPE |
|------|-----|------|------|
| BRL → NZD | 0.0090 | 0.0109 | 2.80% |
| USD → BRL | 0.1430 | 0.1640 | 2.66% |
| USD → NZD | 0.0565 | 0.0647 | 3.26% |

All models achieved **MAPE below 3.5%**, which is considered strong performance for daily FX forecasting.

---

## 📊 Outputs

- Delta tables with:
  - Historical FX rates (Bronze / Silver / Gold)
  - Forecasted exchange rates
  - Validation metrics per currency pair
- Forecast plots with confidence intervals
- Tables ready for Power BI / Tableau integration

---

## 🛠️ Technology Stack

- **Databricks** (Lakehouse & Jobs)  
- **Apache Spark**  
- **Delta Lake**  
- **Python**  
- **Statsmodels (ARIMA / SARIMAX)**  
- **Pandas / NumPy**  
- **Alpha Vantage API**

---

## 🚀 Key Learnings

- Practical application of **Lakehouse architecture** for time series data  
- Correct validation of forecasts using **temporal splits**  
- Handling FX volatility and scale differences across currency pairs  
- Combining Spark (data engineering) with Pandas/Statsmodels (ML)  
- Building production-ready pipelines with auditability in mind  

---

## 🔮 Future Improvements

- Compare SARIMAX with Prophet and LSTM models  
- Automatic model selection per currency pair  
- Scheduled retraining using Databricks Jobs  
- Interactive dashboards for business users  
- Feature engineering with macroeconomic indicators  

---

## 📌 Disclaimer

This project is for **educational and analytical purposes only** and does not constitute financial advice.

---

## 👤 Author

**Fabricio Mello Mulato**  
Data & Analytics | Data Engineering | Time Series Forecasting


