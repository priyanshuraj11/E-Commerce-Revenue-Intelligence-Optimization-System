# 📊 E-Commerce Intelligence: Delivery, Customer Behavior & Revenue Optimization

## 🚀 Executive Summary

This project delivers a **full-scale analytical deep dive into a multi-vendor e-commerce platform (Brazilian Olist dataset)** with the objective of identifying **key operational inefficiencies, customer behavior patterns, and revenue concentration dynamics**.

Unlike standard exploratory projects, this analysis is designed with a **business-first mindset** — focusing on how data can directly inform **strategic decisions, operational improvements, and revenue growth**.

---

## 🧩 Problem Statement

E-commerce platforms operate in a highly competitive environment where:

* 🚚 Delivery inefficiencies reduce customer satisfaction
* ⭐ Poor customer experience impacts retention
* 🏪 Seller inconsistency affects platform reliability
* 💰 Revenue is often unevenly distributed

This project investigates these challenges using **data-driven methods** to uncover actionable insights.

---

## 🎯 Objectives

* Analyze **delivery performance and delay patterns**
* Measure the **impact of delivery on customer satisfaction**
* Identify **high-value vs low-value customer segments**
* Understand **revenue distribution and contribution drivers**
* Provide **actionable business recommendations**

---

## 🧠 Analytical Thinking Applied

### 🔹 Data Modeling & Preparation

* Integrated **multiple relational datasets** (orders, customers, payments, reviews, sellers)
* Resolved **granularity mismatches** (order-level vs item-level data)
* Ensured **accurate KPI calculations** through proper aggregation
* Filtered dataset to maintain **business-relevant scenarios (delivered orders only)**

---

### 🔹 KPI Framework Design

Key metrics were engineered to reflect real business performance:

* 📦 **Delivery Delay (Actual vs Estimated)**
* ⭐ **Customer Satisfaction (Review Scores)**
* 💰 **Revenue = Item Price + Freight Value**
* 🔁 **Customer Retention & Repeat Rate**

---

### 🔹 Hypothesis-Driven Analysis

Instead of random exploration, the analysis was guided by hypotheses:

* Delivery delays reduce customer satisfaction
* A subset of sellers contributes disproportionately to delays
* High-value customers follow distinct purchasing patterns
* Retention drops significantly after the first purchase

---

### 🔹 Advanced Analytics

* **RFM Segmentation** → Customer value identification
* **Cohort Analysis** → Retention behavior over time
* **EDA** → Trend & pattern discovery
* **Outlier Detection** → Extreme delivery delays & anomalies
* **A/B TESTING**
---

## 📈 Key Insights

### 🚚 Delivery & Operations

* Late deliveries are strongly associated with **lower review scores**
* Presence of extreme delays suggests **logistics inefficiencies**

### 👥 Customer Behavior

* Significant drop-off after first purchase → **Retention gap**
* High-value customers show **repeat purchase tendencies**

### 💰 Revenue Intelligence

* Revenue follows a **Pareto distribution (80/20 pattern)**
* Small segment of customers contributes disproportionately

### 🏪 Seller Analysis

* Seller performance variability impacts:

  * Delivery timelines
  * Customer satisfaction

---

## ⚠️ Analytical Rigor (What Makes This Strong)

* Eliminated bias by **excluding non-delivered orders**
* Avoided **double counting from joins**
* Correctly interpreted **negative delivery delays (early deliveries)**
* Maintained **business context in data cleaning decisions**

---

## 📊 Dashboard (Power BI)

An interactive dashboard was built to translate analysis into **decision-ready insights**:

* Delivery performance monitoring
* Customer satisfaction trends
* Revenue segmentation
* Geographic distribution

[text](notebooks/main.ipynb)

<img src="dashboard/dash_page2.png" width="900">
<img src="dashboard/dash1.png" width="900">
<img src="dashboard/main_dashboard_page2.png" width="900">
<img src="dashboard/main_dashboard.png" width="900">

---

## 🛠️ Tech Stack

* **Python** → Pandas, NumPy
* **Visualization** → Matplotlib, Seaborn
* **BI Tool** → Power BI
* **Environment** → Jupyter Notebook

---

## 💼 Business Impact

This analysis enables:

* 📉 Reduction in delivery delays → Improved satisfaction
* 🎯 Targeting high-value customers → Revenue growth
* 🏪 Seller performance optimization → Better marketplace quality
* 🔁 Improved retention strategies → Increased lifetime value

---

## 📁 Project Structure

```
├── data/              # Raw datasets
├── notebooks/         # Analysis notebook (main.ipynb)
├── dashboard/         # Power BI dashboard
├── reports/           # Case study
├── scripts/           # Data processing
├── README.md
```

---

## 👨‍💻 Author

Priyanshu Rajput
Aspiring Data Analyst | Business-Focused Data Storytelling


## ⭐ Why This Project Stands Out

* Goes beyond EDA → **Solves real business problems**
* Demonstrates **data modeling & analytical rigor**
* Combines **technical + business thinking**
* Communicates insights in a **decision-making context**

---

## 📌 Recruiter Note

This project reflects the ability to:

* Work with **real-world messy datasets**
* Translate data into **actionable insights**
* Think in terms of **business impact, not just analysis**

---
