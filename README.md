# Climate Data Warehousing and Machine Learning Analysis

## Overview

This project analyzes historical climate temperature anomalies using a combination of **data warehousing (OLAP)** and **machine learning techniques**.

It is implemented in two phases:

- **Deliverable 1**: Data integration, preprocessing, OLTP design, data warehouse construction, and OLAP analysis  
- **Deliverable 2**: Advanced analytics using time-series forecasting and clustering  

The goal is to extract meaningful insights and identify long-term climate trends.

---

## Objectives

- Integrate heterogeneous climate datasets
- Design a **star-schema-based data warehouse**
- Perform **multidimensional OLAP analysis**
- Apply **machine learning models** for:
  - Forecasting future temperature trends
  - Identifying patterns using clustering

---

## Dataset

The dataset consists of historical climate temperature anomaly records from public sources (e.g., NASA GISS), including:

- Global temperature anomalies  
- Northern Hemisphere temperature anomalies  
- Southern Hemisphere temperature anomalies  
- Zonal temperature bands  

Data is provided in CSV format and processed using Python.

---

## Project Workflow

### Phase 1: Data Warehousing & OLAP

- Data cleaning and preprocessing
- Transformation into **long format**
- OLTP design
- Star schema creation:
  - Fact table: temperature measurements
  - Dimension tables: time, source, region
- OLAP operations:
  - Roll-up
  - Drill-down
  - Slice
  - Dice

---

### Phase 2: Machine Learning Analysis

#### Time Series Forecasting (ARIMA)
- Models temporal patterns in global temperature
- Predicts future temperature anomalies
- Evaluated using:
  - MAE (Mean Absolute Error)
  - RMSE (Root Mean Squared Error)

#### Clustering (K-Means)
- Groups years based on temperature patterns
- Uses:
  - Global
  - Northern Hemisphere
  - Southern Hemisphere data
- Identifies:
  - Low anomaly years
  - Moderate anomaly years
  - High anomaly years

---

## Key Insights

- Global temperatures show a **consistent upward trend**
- Forecasting indicates **continued warming**
- Clustering reveals **distinct climate regimes over time**
- Recent decades are dominated by **high temperature anomalies**

---

## Technologies Used

- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Scikit-learn  
- Statsmodels (ARIMA)  
- Google Colab  

---

## Performance & Efficiency

### Scalability
- Suitable for small to medium datasets
- Limited by in-memory processing (pandas)

### Memory Usage
- Efficient for current dataset size
- Can be optimized using:
  - Data type reduction
  - Chunk processing

### Compute Efficiency
- Fast execution due to vectorized operations
- ARIMA becomes computationally expensive for larger datasets

---

## Limitations

- ARIMA assumes linear patterns and may miss complex trends
- Clustering depends on predefined number of clusters (k=3)
- Seasonal and zonal data not fully utilized
- Limited scalability for large datasets

---

## Future Improvements

- Use **LSTM / deep learning models** for better forecasting
- Apply **advanced clustering techniques** (DBSCAN, hierarchical)
- Integrate **zonal and seasonal analysis**
- Use **distributed systems (Spark)** for scalability
- Deploy as a **real-time analytics system**


---

## Author

**Rohit Satish**  
IMS23217  

---

## Final Note

This project demonstrates how combining **data warehousing techniques with machine learning** can provide deeper insights into climate data and support data-driven decision-making.
