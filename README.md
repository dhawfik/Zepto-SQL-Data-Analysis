# 🛒 Zepto E-Commerce SQL Data Analysis Project

## 📌 Project Overview

This project is a real-world SQL Data Analyst Portfolio Project built using a Zepto E-commerce Inventory Dataset.

The objective of this project is to perform Exploratory Data Analysis (EDA), Data Cleaning, and Business Analysis using PostgreSQL.

This project simulates how Data Analysts work with inventory data in an E-commerce company to generate business insights.

---

## 📂 Dataset

Dataset Name:
Zepto E-commerce Inventory Dataset

Source:
Kaggle

Total Records:
3731 Products

---

## 🛠 Tools Used

- PostgreSQL
- pgAdmin 4
- SQL
- GitHub

---

## 📋 Database Schema

| Column | Description |
|---------|-------------|
| sku_id | Unique Product ID |
| category | Product Category |
| name | Product Name |
| mrp | Maximum Retail Price |
| discountPercent | Discount Percentage |
| availableQuantity | Available Stock Quantity |
| discountedSellingPrice | Selling Price |
| weightInGms | Product Weight |
| outOfStock | Stock Availability |
| quantity | Package Quantity |

---

# 📊 Project Workflow

### Step 1
Created Database and Table

### Step 2
Imported CSV Dataset

### Step 3
Performed Data Exploration

- Total Records
- Sample Data
- Null Value Check
- Product Categories
- Stock Availability
- Duplicate Products

### Step 4
Performed Data Cleaning

- Removed Invalid Records
- Converted Paise to Rupees

### Step 5
Performed Business Analysis

- Top Discount Products
- High MRP Out of Stock Products
- Estimated Revenue by Category
- Premium Products
- Average Discount Analysis
- Price Per Gram Analysis
- Weight Category Analysis
- Total Inventory Weight

---

# 📈 Business Questions Solved

1. Count Total Products

2. Find Different Product Categories

3. Check Stock Availability

4. Find Duplicate Products

5. Remove Invalid Price Records

6. Convert Paise to Rupees

7. Find Top Discount Products

8. Find High MRP Out of Stock Products

9. Calculate Category Revenue

10. Find Premium Products

11. Identify Highest Average Discount Categories

12. Calculate Price Per Gram

13. Categorize Products by Weight

14. Calculate Total Inventory Weight

---

# 💡 SQL Concepts Used

- SELECT
- WHERE
- ORDER BY
- GROUP BY
- HAVING
- DISTINCT
- COUNT()
- SUM()
- AVG()
- ROUND()
- CASE
- DELETE
- UPDATE
- Aggregate Functions

---

# 📁 Project Structure

```
Zepto-SQL-Data-Analysis/
│
├── Dataset/
│   └── zepto_v2.csv
│
├── SQL/
│   └── zepto_sql_data_analysis.sql
│
├── Screenshots/
│   ├── 01_total_records.png
│   ├── 02_sample_data.png
│   ├── 03_null_values.png
│   ├── 04_categories.png
│   ├── 05_stock_analysis.png
│   ├── 06_duplicate_products.png
│   ├── 07_data_cleaning.png
│   ├── 08_top_discount_products.png
│   ├── 09_high_mrp_out_of_stock.png
│   ├── 10_category_revenue.png
│   ├── 11_premium_products.png
│   ├── 12_average_discount.png
│   ├── 13_price_per_gram.png
│   ├── 14_weight_category.png
│   └── 15_total_inventory_weight.png
│
└── README.md
```

---

# 📌 Key Insights

- Dataset contains 3731 products after data cleaning.
- Multiple products have different SKUs due to different package sizes.
- Inventory contains multiple product categories.
- SQL was used to identify discount trends, revenue opportunities, premium products, and inventory insights.
- Data cleaning improved data quality before analysis.

---

# ▶️ How to Run

1. Create a PostgreSQL Database.

2. Create the Zepto Table.

3. Import the CSV Dataset.

4. Execute the SQL Script.

5. Review the Query Outputs.

---

# 👨‍💻 Author

**Dhawfik Hussain**

Aspiring Data Analyst

Skills:
SQL • PostgreSQL • Python • Power BI • Excel

---

## ⭐ If you found this project useful, please give it a Star.
