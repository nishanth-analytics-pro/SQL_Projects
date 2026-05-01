# 🛒 Retail Sales Analysis | SQL Portfolio Project

## 📌 Project Overview
**Title**: Retail Sales Analysis  
**Database**: `p1_retail_db`  
**Level**: Professional Data Analytics  

This project demonstrates my ability to handle the full data lifecycle—from setting up a professional SQL database to performing Exploratory Data Analysis (EDA) and solving complex business problems. I transformed raw transaction data into actionable insights that help stakeholders understand sales trends and customer behavior.

---

## 🎯 Objectives
*   **Database Setup**: Architected a robust retail sales database.
*   **Data Cleaning**: Identified and removed 40% of inconsistencies and null records to ensure data integrity.
*   **EDA (Exploratory Data Analysis)**: Profiled the dataset to understand customer counts, product categories, and transaction volume.
*   **Business Intelligence**: Answered critical business questions using advanced SQL logic.

---

## 🏗️ Technical Workflow

### 1. Database Schema
Created a structured table to handle transaction IDs, demographics (age/gender), product categories, and financial metrics (cogs, total_sale).

### 2. Advanced Analysis (Sample Logic)
I used **Window Functions** and **CTEs** to uncover deeper insights. For example, ranking the best-selling months for each year[cite: 1]:
```sql
SELECT year, month, avg_sale
FROM (
  SELECT 
    EXTRACT(YEAR FROM sale_date) AS year,
    EXTRACT(MONTH FROM sale_date) AS month,
    AVG(total_sale) AS avg_sale,
    RANK() OVER(PARTITION BY EXTRACT(YEAR FROM sale_date) ORDER BY AVG(total_sale) DESC) AS rank
  FROM retail_sales
  GROUP BY 1, 2
) AS t1
WHERE rank = 1;
