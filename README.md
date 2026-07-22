# 📦 Supply Chain Analysis

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-blue?logo=pandas)
![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-blue?logo=numpy)
![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-orange)
![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Visualization-green)
![Status](https://img.shields.io/badge/Project-Completed-brightgreen)

## 📌 Project Overview

This project analyzes the operational performance of a global e-commerce supply chain to identify delivery delays, operational bottlenecks, profitability trends, and logistics inefficiencies. Using Exploratory Data Analysis (EDA), the project uncovers key business insights and provides data-driven recommendations to improve delivery performance and supply chain efficiency.

---

## 🎯 Business Problem
The company operates a global e-commerce platform selling products across categories including sporting goods, fitness equipment, outdoor gear, footwear, and apparel across multiple international regions.
- **Core Business Problem**   
Actual shipping times frequently deviate from scheduled delivery windows, creating eroded customer trust, reduced order profitability, and an inability to make reliable commitments to buyers at point of purchase.
- **Analytical Objectives**   
•	Understand the current state of delivery performance across all dimensions (region, mode, time, segment)    
•	Quantify the financial impact of delays on order profitability   
•	Identify the primary operational bottlenecks driving late deliveries   
•	Deliver actionable recommendations to improve on-time delivery and profitability

---

## 📂 Dataset

- **Dataset:** DataCo Supply Chain Dataset
- **Domain:** Supply Chain & Logistics
- **Total Orders:** 172,765

---

## 🛠️ Tools & Technologies

- Python (Pandas, NumPy, Matplotlib, Seaborn)
- Jupyter Notebook
- Github

---
## 📷 Dashboard & Visualizations

- ### Profitability Analysis
![Profitability Analysis](images/Profitability.png)
- ### Delay Distribution
![Delay Distribution](images/Delay_Distribution.png)
- ### Bottleneck Detection
![Bottleneck Detection ](images/Bottleneck_Detection.png)
- ### Root Cause Analysis
![Root Cause Analysis ](images/Root_Cause_Analysis.png)
- ### Time Based Analysis
![Monthly, Day-wise and Hour-wise Delay Trend](images/Monthly_Daywise_and_Hourwise_Delay_Trend.png)
---


## 📊 Key Insights

### 🚚 Delivery Performance

- **54.71%** of total orders were delivered late.
- Approximately **31%** of shipments experienced a **1-day delay**, making it the most common delay category.
- Around **7.8%** of shipments experienced severe delays (3–4 days).

### 🚛 Shipping Mode Analysis

- First Class → **100% Delay**
- Second Class → **79.8% Delay**
- Standard Class → **39.8% Delay**
- Same Day → **0% Delay**

Shipping mode was identified as the strongest operational factor influencing delivery performance.

### 🌍 Regional Analysis

- **Central Africa** recorded the highest delay percentage (**58.7%**).
- **East USA** and **US Center** demonstrated comparatively better delivery performance.

### ⏰ Time-Based Analysis

Peak operational congestion was observed at:

- **12 PM (56.7%)**
- **2 PM (56.0%)**
- **8 PM (57.1%)**

This indicates that workload imbalance during peak hours significantly affects shipment performance.

### 💰 Profitability Analysis

- **80.66%** of orders were profitable.
- **18.69%** resulted in losses.
- Early deliveries generated higher average profit, while longer delivery delays reduced operational efficiency.

---
## 📁 Project Structure

```text
Supply_Chain_Analysis/
├── data/
│   └── DataCoSupplyChainDataset.csv      # Dataset
├── notebook/
│   └── Supply_chain_analysis.ipynb       # Jupyter Notebook
├── report/
│   └──Supply_Chain_Analysis_Report.pdf  # Project Report
├── images/                              # Project Documentation
│   ├── Profitability.png
│   ├── Delay_Distribution.png
│   ├── Bottleneck_Detection.png
│   ├── Root_Cause_Analysis.png
│   └── Monthly_Daywise_and_Hourwise_Delay_Trend.png
├── README.md                             
```
---

## 💡 Business Recommendations

- Optimize First Class and Second Class shipping operations.
- Strengthen logistics performance in Central Africa.
- Reduce order processing bottlenecks.
- Improve workforce allocation during peak operational hours.
- Continuously monitor operational KPIs.
- Improve shipment planning through data-driven decision making.

---

## 👨‍💻 Author

**Bhupendra Kumar**

B.Tech – CSE (Data Science)

GitHub: https://github.com/bhupendra91051

LinkedIn: https://linkedin.com/in/bhupendra-kumar-06b48426b


---

