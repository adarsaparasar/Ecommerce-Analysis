# 🛍️ Customer Value Analysis for Online Retail

**Author:** Adarsa Behera
**Email:** [adarsaparasarbehera@gmail.com](mailto:adarsaparasarbehera@gmail.com)
**Tools:** Python, Pandas, NumPy, Matplotlib, Seaborn, Jupyter Notebook

---

## 📘 Project Overview

This project explores a real-world **UK-based e-commerce dataset** to uncover insights about customer purchasing behavior, revenue trends, and customer value.
Through **RFM segmentation** and **Customer Lifetime Value (CLV)** analysis, the goal is to identify high-value customers and optimize marketing strategies.

---

## 🎯 Objectives

* Clean and preprocess transactional data for accuracy.
* Perform exploratory data analysis (EDA) to visualize trends.
* Segment customers using **RFM (Recency, Frequency, Monetary)** model.
* Estimate **Customer Lifetime Value (CLV)** for each segment.
* Provide data-driven insights to improve retention and targeting.

---

## 🧹 Data Cleaning

Steps performed:

* Removed missing Customer IDs and duplicate records.
* Filtered out negative quantities (returns).
* Parsed dates and standardized country names.
* Computed key metrics: `TotalPrice = Quantity × UnitPrice`.

---

## 📊 Exploratory Data Analysis (EDA)

**Key insights:**

* Peak sales occur in November and December.
* Top 20% of customers generate ~75% of revenue (Pareto principle).
* The United Kingdom contributes over 90% of total transactions.
* High-revenue products are often small decorative items and gifts.

---

## 🔢 RFM Segmentation

RFM metrics were calculated per customer:

| Metric        | Definition               |
| ------------- | ------------------------ |
| **Recency**   | Days since last purchase |
| **Frequency** | Number of purchases      |
| **Monetary**  | Total spend              |

Customers were grouped into 4 segments:

* **Champions** – high frequency and high spenders
* **Loyal Customers** – regular buyers with medium spend
* **At Risk** – used to buy often, but recently inactive
* **Lost** – infrequent, low-value customers

---

## 💰 Customer Lifetime Value (CLV)

A simple CLV model estimates potential revenue per customer using average order value and frequency.
Results show that the **top 5% of customers contribute disproportionately** to long-term revenue.

---

## 🛠️ Tools & Technologies

* **Python Libraries:** Pandas, NumPy, Matplotlib, Seaborn
* **Environment:** Jupyter Notebook
* **Techniques:** EDA, RFM Segmentation, CLV Estimation, Pareto Analysis

---

## 📈 Results Summary

* Cleaned dataset: 397,884 transactions, 4,338 customers
* Top 20% of customers → ~74.6% of total revenue
* Major regions: United Kingdom, Netherlands, Germany
* Visualized monthly sales, product trends, and regional distribution

---

## 📂 Repository Structure

```
├── Online Retail.xlsx                  # Raw dataset
├── OnlineRetail_clean_from_xlsx.csv    # Cleaned dataset
├── rfm_scores_from_xlsx.csv            # RFM results
├── clv_simple_from_xlsx.csv            # CLV results
├── ecommerce_analysis.ipynb            # Main analysis notebook
├── Adarsa_Behera_Ecommerce_Analytics_Project.pdf  # Résumé summary
└── README.md                           # Project documentation
```

---

## 🧑‍💻 About the Author

**Adarsa Behera**
Data Analytics Enthusiast | Exploring insights that drive smarter business decisions
📧 [adarsaparasarbehera@gmail.com](mailto:adarsaparasarbehera@gmail.com)

---

### ⭐ If you like this project, don’t forget to star the repo!
