# 🧠 Stock Picking Project — Data Mining & Visualization Pipeline

## 1. 🎯 Project Objective
This project aims to develop a **data-driven stock picking system** aligned with the **CRISP-DM** methodology. 
It focuses on collecting, processing, and analyzing stock market data to **identify up-trending stocks**, apply **basic ML models**, 
and visualize insights in **Power BI**.

### Goals
- Build a full analytics workflow from data collection to visualization.  
- Gain hands-on experience with Python, Power BI, and cloud warehouses.  
- Iteratively improve data quality, feature design, and model performance.

---

## 2. 🔍 Research / Business Questions
1. How can we systematically identify uptrend stocks using technical indicators?  
2. Can simple indicators (MA5, MA10, MA20, RSI, volume) predict short-term returns?  
3. How can Power BI and a free data warehouse be integrated for live insights?

---

## 3. 🧩 Methodology: CRISP-DM Framework Alignment
| Phase | Purpose | Expected Output |
|--------|----------|-----------------|
| Business Understanding | Define objectives and criteria | Problem statement, metrics |
| Data Understanding | Collect and explore stock data | Descriptive stats, trends |
| Data Preparation | Clean and feature engineer | Processed dataset |
| Modeling | Apply ML models | Trend prediction model |
| Evaluation | Compare results | Accuracy, confusion matrix |
| Deployment | Visualization in Power BI | Interactive dashboard |

---

## 4. 🚀 Project Plan (Iterations)
| Iteration | Focus | Deliverables |
|------------|--------|--------------|
| 1 | Baseline setup | Folder structure, data collection, uptrend filter |
| 2 | Feature enhancement | Add RSI, MACD, volume trend |
| 3 | Data warehouse | Integrate BigQuery / Athena |
| 4 | Visualization | Power BI dashboard |
| 5 | ML modeling | RandomForest, SVM, XGBoost |
| 6 | Evaluation & automation | Backtesting, metrics |
| 7 | Expansion | Add HK, MY, US markets |

---

## 5. 🧠 Data Sources
| Source | Description | Access |
|--------|--------------|--------|
| Yahoo Finance | Stock prices & volume | yfinance API |
| Exchange Data | Bursa MY, HKEX | via Yahoo tickers |
| News/Sentiment | Optional future data | Web scraping / API |

---

## 6. 🛠️ Technologies Involved
| Layer | Tool | Purpose |
|--------|------|----------|
| Programming | Python (Colab/Jupyter) | Main environment |
| Data Retrieval | yfinance, pandas_datareader | Get stock data |
| Data Processing | pandas, numpy | Cleaning, transformation |
| Feature Engineering | ta-lib, custom | Compute MA, RSI, MACD |
| ML | scikit-learn, xgboost | Prediction models |
| Visualization | matplotlib, seaborn, Power BI | Graphs & dashboard |
| Warehouse | Google BigQuery, AWS Athena | Central data store |
| Version Control | GitHub | Project management |

---

## 7. 📂 Project Structure
```
stock_picking_project/
├── data/
│   ├── raw/
│   └── processed/
├── notebooks/
│   ├── 01_data_collection.ipynb
│   ├── 02_data_cleaning.ipynb
│   ├── 03_feature_engineering.ipynb
│   ├── 04_uptrend_filter.ipynb
│   ├── 05_ml_baseline.ipynb
├── visualization/
│   ├── powerbi/
│   └── charts/
├── warehouse/
│   ├── schema.sql
│   └── upload_to_bigquery.py
└── README.md
```

---

## 8. 📈 Pipeline Overview
Data Collection → Data Cleaning → Uptrend Detection → Feature Engineering → Modeling → Power BI Visualization

---

## 9. ✅ Expected Outcome (Iteration 1)
- Working Colab notebook  
- Collected stock data (5–10 tickers)  
- Computed MA5, MA10, MA20 and filtered uptrend stocks  
- Exported data to CSV / BigQuery  
- Power BI dashboard with trend visuals
