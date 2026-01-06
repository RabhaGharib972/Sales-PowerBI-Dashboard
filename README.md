# 📊 Sales Analysis Dashboard – Power BI

This project presents an **interactive sales performance dashboard** built using **Microsoft Power BI**, designed to analyze sales data across products, brands, branches, and sales representatives.

The dashboard provides both **high-level KPIs** and **detailed analytical insights** to support business decision-making.

---

## 🧠 Business Objectives

- Monitor overall sales performance
- Track monthly sales trends
- Compare sales by product, brand, and branch
- Evaluate sales representatives’ performance
- Support management with data-driven insights

---

## 📁 Dataset Overview

The dataset contains transactional sales data with the following key attributes:

- Invoice Number
- Date
- Product
- Brand
- Country
- Branch
- Sales Person
- Quantity
- Price
- Discount
- Net Sales

Source: Internal sales data (Excel file)

---

## 🔧 Data Preparation

Data preparation was performed using **Power Query** and included:

- Data type validation and correction
- Creation of derived date columns (Year, Month, Month Number)
- Removal of unnecessary columns
- Sorting and formatting for analytical consistency

---

## 📐 Data Model & Measures

Key DAX measures used in the dashboard:

- **Total Net Sales**
- **Total Quantity Sold**
- **Total Discount**
- **Invoice Count**

These measures serve as the foundation for all visualizations and KPIs.

---

## 📊 Dashboard Visualizations

The dashboard includes the following visuals:

- **KPI Cards**
  - Total Net Sales
  - Total Quantity
  - Total Discount
  - Invoice Count

- **Monthly Net Sales Trend**
  - Clustered column chart showing sales over time

- **Sales by Product**
  - Bar chart highlighting top-performing products

- **Sales by Brand**
  - Donut chart showing market share distribution

- **Sales by Branch**
  - Comparative analysis across branches

- **Sales Person Performance**
  - Table with sales, quantity, and invoice metrics per salesperson

---

## 🖼️ Dashboard Preview

Screenshots of the dashboard are available in the `(screenshot/dashboard_overview.png)` folder for quick review.

---

## 🛠 Tools & Technologies

- Microsoft Power BI
- Power Query
- DAX
- Microsoft Excel

---

## 🚀 Key Insights

- Sales performance is stable across months with noticeable seasonal variations
- Certain products and brands consistently outperform others
- Sales performance varies by branch and sales representative
- KPIs provide immediate visibility into business health

---

## 📌 How to Use

1. Download the repository
2. Open `Sales_Dashboard.pbix` using Power BI Desktop
3. Interact with filters and slicers to explore the data

---

## 👩‍💻 Author

- [@Rabha Gharib](https://github.com/RabhaGharib972)
