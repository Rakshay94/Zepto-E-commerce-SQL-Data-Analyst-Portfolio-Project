# 🛒 Zepto E-commerce SQL Data Analyst Portfolio Project

![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-Data%20Analysis-blue?style=for-the-badge)
![License: MIT](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)

This is a complete, real-world data analyst portfolio project based on an e-commerce inventory dataset scraped from **Zepto** — one of India’s fastest-growing quick-commerce startups. This project simulates real analyst workflows, from raw data exploration to business-focused data analysis.

### 🎯 Who Is This Project For?

* 📊 **Data Analyst aspirants** who want to build a strong portfolio project for interviews and LinkedIn.
* 📚 **Anyone learning SQL** hands-on with messy, real-world data.
* 💼 **Professionals** preparing for interviews in retail, e-commerce, or product analytics.

---

## 📌 Project Overview

The goal is to simulate how actual data analysts in the e-commerce and retail industries work behind the scenes using SQL to:

* ✅ Set up a messy, real-world e-commerce inventory database.
* ✅ Perform **Exploratory Data Analysis (EDA)** to explore product categories, availability, and pricing inconsistencies.
* ✅ Implement **Data Cleaning** to handle null values, remove invalid entries, and convert pricing from paise to rupees.
* ✅ Write **business-driven SQL queries** to derive insights around pricing, inventory, stock availability, revenue, and more.

---

## 📁 Dataset Overview

The dataset was sourced from **Kaggle** and was originally scraped from Zepto’s official product listings. It mimics what you’d typically encounter in a real-world e-commerce inventory system.

Each row represents a unique **SKU (Stock Keeping Unit)** for a product. Duplicate product names exist because the same product may appear multiple times in different package sizes, weights, discounts, or categories to improve visibility—just like real catalog data.

### 🧾 Columns

| Column Name | Description |
| :--- | :--- |
| `sku_id` | Unique identifier for each product entry (Synthetic Primary Key) |
| `name` | Product name as it appears on the app |
| `category` | Product category (e.g., Fruits, Snacks, Beverages) |
| `mrp` | Maximum Retail Price (originally in paise, converted to ₹) |
| `discountPercent` | Discount applied on MRP |
| `discountedSellingPrice` | Final price after discount (also converted to ₹) |
| `availableQuantity` | Units available in inventory |
| `weightInGms` | Product weight in grams |
| `outOfStock` | Boolean flag indicating stock availability |
| `quantity` | Number of units per package (mixed with grams for loose produce) |

---

## 🔧 Project Workflow

Here’s a step-by-step breakdown of the project workflow:

### 1. Database & Table Creation
We start by creating a SQL table with appropriate data types:

```sql
CREATE TABLE zepto (
  sku_id SERIAL PRIMARY KEY,
  category VARCHAR(120),
  name VARCHAR(150) NOT NULL,
  mrp NUMERIC(8,2),
  discountPercent NUMERIC(5,2),
  availableQuantity INTEGER,
  discountedSellingPrice NUMERIC(8,2),
  weightInGms INTEGER,
  outOfStock BOOLEAN,
  quantity INTEGER
);
```

### 2. Data Import
* Loaded the CSV file using **pgAdmin's** import feature.
* If you're unable to use the GUI import feature, run the following command in `psql`:

```sql
\copy zepto(category, name, mrp, discountPercent, availableQuantity, discountedSellingPrice, weightInGms, outOfStock, quantity)
FROM 'data/zepto_v2.csv'
WITH (FORMAT csv, HEADER true, DELIMITER ',', QUOTE '"', ENCODING 'UTF8');
```

> **Note:** Encountered encoding issues (UTF-8 error), which were resolved by re-saving the CSV file in **CSV UTF-8** format.

### 3. 🔍 Data Exploration
* Counted the total number of records in the dataset.
* Viewed a sample of the dataset to understand its structure and content.
* Checked for null values across all columns.
* Identified distinct product categories available in the dataset.
* Compared in-stock vs. out-of-stock product counts.
* Detected products present multiple times, representing different SKUs.

### 4. 🧹 Data Cleaning
* Identified and removed rows where `mrp` or `discountedSellingPrice` was zero.
* Converted `mrp` and `discountedSellingPrice` from paise to rupees (`₹`) for consistency and readability.

### 5. 📊 Business Insights
* Found the **top 10 best-value products** based on discount percentage.
* Identified **high-MRP products** that are currently out of stock.
* Estimated **potential revenue** for each product category.
* Filtered **expensive products** (`MRP > ₹500`) with minimal discounts.
* Ranked the **top 5 categories** offering the highest average discounts.
* Calculated **price per gram** to identify value-for-money products.
* Grouped products based on weight into **Low**, **Medium**, and **Bulk** categories.
* Measured **total inventory weight** per product category.

---

## 🛠️ How to Use This Project

1. **Clone or download the repository:**
   ```bash
   git clone https://github.com/your-username/zepto-SQL-data-analysis-project.git
   cd zepto-SQL-data-analysis-project
   ```
2. **Open `zepto_SQL_data_analysis.sql`:**
   This file contains:
   * Table creation
   * Data exploration
   * Data cleaning
   * SQL business analysis
3. **Load the dataset into pgAdmin (or any PostgreSQL client):**
   * Create a new database and run the SQL script.
   * Import the dataset (convert to UTF-8 if necessary).

---

## 📜 License

This project is licensed under the **MIT License** — feel free to fork, star, and use it in your portfolio.

---

## 👨‍💻 About the Author

Hey, I’m **Rakshay Singh** — a Data Analyst passionate about turning raw data into actionable business insights.

[![LinkedIn](https://img.shields.io/badge/Connect%20on%20LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/rakshay-singh-a25aa5121/)
