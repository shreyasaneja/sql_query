## Project Overview

**Project Title:** Retail Sales Analysis  

**Database:** `sql_project_p2`

This project demonstrates an end-to-end retail sales analysis workflow using PostgreSQL. It includes data cleaning, exploratory data analysis (EDA), and business-oriented SQL queries to extract actionable insights from retail transaction data. The project showcases practical SQL skills commonly used in data analytics, including filtering, aggregation, grouping, Common Table Expressions (CTEs), and window functions.

---

## Dataset Information

The dataset contains retail transaction records with information such as:

- Transaction ID
- Sale Date & Time
- Customer ID
- Gender
- Age
- Product Category
- Quantity Purchased
- Price per Unit
- Cost of Goods Sold (COGS)
- Total Sale Amount

---

## Data Exploration & Cleaning

Before beginning the analysis, the dataset is examined to understand its structure and ensure data quality.

The following tasks are performed:

- Count the total number of records.
- Find the number of unique customers.
- List all product categories.
- Detect rows containing NULL values.
- Remove records containing missing values to ensure accurate and reliable analysis.

---

```sql
SELECT COUNT(*) as total_sale FROM retail_sales;

SELECT COUNT(DISTINCT customer_id) as total_sale
FROM retail_sales;

SELECT DISTINCT category
FROM retail_sales;

SELECT *
FROM retail_sales
WHERE
    sale_date IS NULL
    OR sale_time IS NULL
    OR customer_id IS NULL
    OR gender IS NULL
    OR age IS NULL
    OR category IS NULL
    OR quantity IS NULL
    OR price_per_unit IS NULL
    OR cogs IS NULL;

DELETE FROM retail_sales
WHERE
    sale_date IS NULL
    OR sale_time IS NULL
    OR customer_id IS NULL
    OR gender IS NULL
    OR age IS NULL
    OR category IS NULL
    OR quantity IS NULL
    OR price_per_unit IS NULL
    OR cogs IS NULL;
```

---

## Business Analysis

The following SQL queries answer key business questions and provide insights into retail sales performance.

### 1. Retrieve all sales made on **2022-11-05**

```sql
SELECT *
FROM retail_sales
WHERE sale_date = '2022-11-05';
```

### 2. Retrieve Clothing transactions with quantity greater than or equal to 4 during November 2022

```sql
SELECT *
FROM retail_sales
WHERE
    category = 'Clothing'
    AND TO_CHAR(sale_date, 'YYYY-MM') = '2022-11'
    AND quantity >= 4;
```

### 3. Calculate total sales for each product category

```sql
SELECT
    category,
    SUM(total_sale) AS net_sale,
    COUNT(*) AS total_orders
FROM retail_sales
GROUP BY 1;
```

### 4. Find the average age of customers purchasing Beauty products

```sql
SELECT
    ROUND(AVG(age),2) AS avg_age
FROM retail_sales
WHERE category='Beauty';
```

### 5. Retrieve transactions with total sales greater than 1000

```sql
SELECT *
FROM retail_sales
WHERE total_sale > 1000;
```

### 6. Count transactions by gender for each product category

```sql
SELECT
    category,
    gender,
    COUNT(*) AS total_trans
FROM retail_sales
GROUP BY
    category,
    gender
ORDER BY 1;
```

### 7. Calculate average monthly sales and identify the best-performing month of each year

```sql
SELECT
    year,
    month,
    avg_sale
FROM
(
SELECT
    EXTRACT(YEAR FROM sale_date) AS year,
    EXTRACT(MONTH FROM sale_date) AS month,
    AVG(total_sale) AS avg_sale,
    RANK() OVER(
        PARTITION BY EXTRACT(YEAR FROM sale_date)
        ORDER BY AVG(total_sale) DESC
    ) AS rank
FROM retail_sales
GROUP BY 1,2
) AS t1
WHERE rank=1;
```

### 8. Identify the top five customers based on total sales

```sql
SELECT
    customer_id,
    SUM(total_sale) AS total_sales
FROM retail_sales
GROUP BY 1
ORDER BY 2 DESC
LIMIT 5;
```

### 9. Find the number of unique customers for each product category

```sql
SELECT
    category,
    COUNT(DISTINCT customer_id) AS cnt_unique_cs
FROM retail_sales
GROUP BY category;
```

### 10. Categorize orders into Morning, Afternoon, and Evening shifts

```sql
WITH hourly_sale AS
(
SELECT *,
CASE
    WHEN EXTRACT(HOUR FROM sale_time) < 12 THEN 'Morning'
    WHEN EXTRACT(HOUR FROM sale_time) BETWEEN 12 AND 17 THEN 'Afternoon'
    ELSE 'Evening'
END AS shift
FROM retail_sales
)

SELECT
    shift,
    COUNT(*) AS total_orders
FROM hourly_sale
GROUP BY shift;
```

---

## Key Insights

- Cleaned the dataset by removing incomplete records before analysis.
- Identified product categories contributing the highest sales revenue.
- Determined customer purchasing trends across different product categories.
- Found the top five customers based on total spending.
- Analyzed monthly sales performance and identified the best-performing month for each year.
- Segmented transactions into Morning, Afternoon, and Evening shifts to understand purchasing behavior.
- Generated category-wise sales summaries using SQL aggregate functions.

---

## Conclusion

This project demonstrates how SQL can be used to clean, analyze, and extract meaningful business insights from retail sales data. It highlights practical data analysis techniques such as data cleaning, aggregation, window functions, Common Table Expressions (CTEs), and reporting using PostgreSQL.

---

## Technologies Used

- PostgreSQL
- SQL
- pgAdmin 4
- GitHub

---

## Skills Demonstrated

- Filtering & Sorting
- GROUP BY & HAVING
- Aggregate Functions
- Date Functions
- Window Functions
- Common Table Expressions (CTEs)
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Business Reporting

---

## Author

**Shreya Saneja**

This project was developed as part of my Data Analytics portfolio to demonstrate SQL skills in database management, data cleaning, exploratory data analysis (EDA), and business reporting using PostgreSQL.
