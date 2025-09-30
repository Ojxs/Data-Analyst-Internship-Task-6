# Data-Analyst-Internship-Task-6
SQL script and results for monthly revenue and order volume trend analysis using aggregations (SUM, COUNT, GROUP BY).

# Task 6: Sales Trend Analysis Using SQL Aggregations

## Overview

This repository contains the solution for an introductory SQL task focused on analyzing sales trends. The objective was to practice using SQL aggregation functions (`SUM`, `COUNT`) and grouping data (`GROUP BY`) to determine key business metrics over time.

## Objective

Analyze and report the **monthly revenue** and **monthly order volume** from the provided `orders` dataset.


## Tools and Environment

* **Database:** SQLite (SQL flavor used for time extraction: `strftime`)
* **Database Tool:** DB Browser for SQLite
* **SQL Concepts Used:**
    * `SUM()` for revenue calculation.
    * `COUNT(DISTINCT)` for unique order volume calculation.
    * `GROUP BY` for aggregating results by month and year.

## Key Query Snippet

The core analysis uses the following structure to group and aggregate the data:

```sql
SELECT
    strftime('%Y-%m', order_date) AS order_month,
    SUM(amount) AS total_revenue,
    COUNT(DISTINCT order_id) AS total_orders
FROM
    orders
GROUP BY
    order_month
ORDER BY
    order_month ASC;
