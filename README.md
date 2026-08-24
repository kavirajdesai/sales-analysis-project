# 📊 Sales Analysis — SQL & Power BI

## Overview

This project is an end-to-end **Sales Analysis solution built using SQL, Excel, and Power BI**.

The goal is to replace static internet sales reporting with an interactive dashboard that helps sales managers and representatives understand **what products are selling, which customers are buying, how sales are performing over time, and how actual sales compare with budget**.

The dashboard is designed around the business requirements provided by the Sales Manager.

---

## 🎯 Business Requirements

The analysis focuses on four key areas:

* **Sales Overview** — Monitor overall internet sales performance.
* **Customer Analysis** — Identify the customers generating the most sales and allow customer-level filtering.
* **Product Analysis** — Identify the best-selling products and analyze product performance.
* **Sales vs Budget** — Track sales over time and compare actual performance against the 2021 budget.

---

## 🛠️ Tools & Technologies

* **SQL / T-SQL** — Data cleaning and preparation
* **Microsoft Excel** — 2021 sales budget
* **Power BI** — Data modeling, DAX, visualization, and dashboard development

---

## 🗂️ Data Model

The solution uses a dimensional approach with:

* **Internet Sales** — central sales fact data
* **Customer** — customer information
* **Product** — product information
* **Calendar** — date-based analysis
* **Sales Budget** — 2021 budget data

This model allows sales to be analyzed across customers, products, time, and other available business dimensions.

---

## 📈 Dashboard & KPIs

The Power BI report contains three main analytical views:

### Sales Overview

Provides an overall view of sales performance with:

* Sales KPIs
* Sales vs Budget
* Monthly sales trends
* Top 10 products
* Top 10 customers
* Product category performance
* Customer city analysis

### Customer Details

Provides detailed customer-level analysis, including monthly sales, total sales, customer rankings, and sales by city.

### Product Details

Provides product-level analysis with monthly sales, total sales, top-performing products, and product category performance.

The report also includes interactive filters for **Year, Month, Customer City, Category, Product Name, and Sub Category**.

---

## 💰 Key Result

For **2021**, the report shows:

| KPI             |          Value |
| --------------- | -------------: |
| **Total Sales** | **16,351,550** |
| **Budget**      | **15,300,000** |
| **Variance**    | **+1,051,550** |

Sales exceeded the 2021 budget by **1,051,550**.

The report also shows that **Bikes** were the dominant product category, generating **15,359,502** in sales, representing **93.93%** of the category-level sales shown in the report.

---

## 🔄 Project Workflow

```text
Business Requirements
        ↓
SQL Data Preparation
        ↓
Data Modeling
        ↓
DAX Measures
        ↓
Power BI Dashboard
        ↓
Sales Analysis & Insights
```

---

## 💡 Business Insights

The dashboard enables management to:

* Monitor overall internet sales performance.
* Track sales against the 2021 budget.
* Identify the highest-performing customers.
* Identify the best-selling products.
* Analyze monthly sales trends.
* Compare performance across customer cities and product categories.
* Drill into customer and product-level sales performance.

These insights support better sales follow-up and help identify customers and products with stronger sales potential.

---

## 👨‍💻 Author

**Kaviraj Desai**

SQL | Power BI | DAX | Data Analytics
