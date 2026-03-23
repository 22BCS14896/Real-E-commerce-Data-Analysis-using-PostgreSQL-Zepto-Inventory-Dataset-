# 🛒 Zepto E-commerce SQL Data Analysis Project

## 📌 Overview
This project performs end-to-end data analysis on an e-commerce inventory dataset from Zepto. It simulates real-world data analyst tasks including data cleaning, exploratory data analysis (EDA), and generating business insights using SQL.

---

## 🎯 Objectives
- Clean and preprocess raw inventory data  
- Perform exploratory data analysis (EDA)  
- Analyze pricing, discounts, and stock availability  
- Generate business insights for decision-making  

---

## 🛠️ Tools & Technologies
- SQL (PostgreSQL / MySQL)  
- pgAdmin  
- Excel (for basic inspection)  

---

## 📂 Dataset
- Source: Kaggle (Zepto Inventory Dataset)  
- Each record represents a product SKU with pricing, discount, and stock details  

---

## 🧾 Key Columns
- `sku_id` – Unique product ID  
- `name` – Product name  
- `category` – Product category  
- `mrp` – Maximum Retail Price  
- `discountPercent` – Discount applied  
- `discountedSellingPrice` – Final price  
- `availableQuantity` – Stock available  
- `weightInGms` – Product weight  
- `outOfStock` – Stock status  

---

## 🔍 Project Workflow

### 1. Data Cleaning
- Removed invalid or zero values  
- Converted prices from paise to rupees  
- Handled missing values  

### 2. Exploratory Data Analysis
- Total records and category distribution  
- In-stock vs out-of-stock analysis  
- Duplicate product identification  

### 3. Business Insights
- Top discounted products  
- High-value out-of-stock items  
- Revenue estimation by category  
- Price-per-gram analysis  
- Category-wise discount trends  

---

## 📊 Sample SQL Queries

```sql
-- Top 10 discounted products
SELECT name, discountPercent
FROM zepto
ORDER BY discountPercent DESC
LIMIT 10;
