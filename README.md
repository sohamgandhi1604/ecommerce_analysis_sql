# 🛒 E-Commerce Sales & Customer Behavior Analysis — SQL Project

A data analysis project built using **PostgreSQL** to analyze sales performance, customer behavior, product returns, and revenue trends for a fictional e-commerce platform.

---

## 📌 Project Overview

| Detail | Info |
|--------|------|
| **Database** | PostgreSQL 18.3 |
| **Records** | 25 Customers · 20 Products · 50 Orders · 70 Order Items · 12 Returns |
| **Skills Used** | JOINs, Subqueries, CASE WHEN, Window Functions (LAG), PERCENTILE_CONT, Date Functions |

---

## 🗂️ Database Schema

```
customers     → customer_id, name, email, city, signup_date
products      → product_id, product_name, category, price, stock_qty
orders        → order_id, customer_id, order_date, status, city
order_items   → item_id, order_id, product_id, quantity, unit_price
returns       → return_id, order_id, product_id, return_date, reason
```

---

## 📊 Analysis Queries

| # | Query | Concept |
|---|-------|---------|
| 1 | Total revenue by product category | JOIN, GROUP BY, SUM |
| 2 | Top 10 best-selling products | JOIN, ORDER BY, LIMIT |
| 3 | Monthly revenue trend for 2024 | DATE functions, GROUP BY |
| 4 | Repeat vs one-time buyers segmentation | CASE WHEN, Subquery |
| 5 | Average order value by city | JOIN, AVG, ROUND |
| 6 | Most returned products and revenue lost | JOIN, GROUP BY |
| 7 | Customers who never placed an order | LEFT JOIN, IS NULL |
| 8 | Revenue contribution % by category | Subquery, ROUND |
| 9 | Orders by day of week (peak sales days) | EXTRACT, TO_CHAR |
| 10 | Top 10% high-value customers (VIP) | PERCENTILE_CONT, HAVING |
| 11 | Month-over-month revenue growth % | Window Function (LAG) |
| 12 | Products with return rate above 20% | HAVING, ROUND |

---

## 🚀 How to Run

1. Install [PostgreSQL](https://www.postgresql.org/) or [Postgres.app](https://postgresapp.com/) (Mac)
2. Open terminal and connect:
   ```bash
   psql postgres
   ```
3. Create and connect to the database:
   ```sql
   CREATE DATABASE ecommerce_analysis;
   \c ecommerce_analysis
   ```
4. Run the project file:
   ```bash
   \i ecommerce_analysis.sql
   ```

---

## 💡 Key Insights from the Data

- **Electronics** is the highest revenue-generating category, contributing over 60% of total platform revenue
- **Customer 1 (Aarav Mehta)** is the most loyal customer with 4 orders — ideal for a VIP loyalty program
- **Sony Headphones** has the highest return rate — flagged for quality review
- Revenue shows consistent **month-over-month growth** from January to June 2024
- **3 customers** signed up but never ordered — targets for activation campaigns

---

## 👤 Author

**Soham Gandhi**  
Data Analytics Enthusiast | SQL · Power BI · Excel  
[GitHub](https://github.com/sohamgandhi1604)
