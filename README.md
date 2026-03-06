# New Wheels SQL Business Analysis Project

![SQL](https://img.shields.io/badge/SQL-Analytics-blue)
![Database](https://img.shields.io/badge/Database-SQL-lightgrey)
![Project](https://img.shields.io/badge/Project-Completed-success)

------------------------------------------------------------------------

# Project Overview

This project analyzes business performance for **New Wheels**, a vehicle
resale company that provides an end‑to‑end platform for listing,
purchasing, and shipping pre‑owned vehicles.

The company has experienced declining sales and customer satisfaction.
Using **SQL-based data analysis**, this project generates business
insights to help leadership understand performance trends and identify
operational improvements.

The analysis focuses on **customer behavior, revenue trends, ratings,
discounts, and shipping performance** to support data‑driven decision
making.

------------------------------------------------------------------------

# Business Problem

New Wheels has observed a steady **decline in sales and customer
satisfaction** over the past year. Leadership requires a **quarterly
business report** highlighting key performance indicators to assess the
health of the business and identify improvement areas.

This project answers business questions using SQL queries on company
data.

------------------------------------------------------------------------

# Dataset Overview

The database includes multiple tables representing the vehicle resale
platform, including:

-   Customers
-   Orders
-   Products (Vehicles)
-   Feedback and Ratings
-   Shipping Information

The dataset allows analysis of customer behavior, product demand,
operational efficiency, and revenue performance.

------------------------------------------------------------------------

# Key Business Questions Answered

The project answers several strategic business questions, including:

1.  Total number of customers placing orders and their geographic
    distribution.
2.  Top vehicle manufacturers preferred by customers.
3.  Most preferred vehicle maker in each state.
4.  Average customer rating and rating trends by quarter.
5.  Distribution of customer feedback ratings.
6.  Trend of orders over quarters.
7.  Net revenue generated and quarter‑over‑quarter changes.
8.  Relationship between orders and revenue trends.
9.  Average discounts offered across credit card types.
10. Average shipping time and its trend over time.

------------------------------------------------------------------------

# Key Insights

### Customer Insights

-   **994 customers** have placed orders on the platform.
-   States such as **Texas and California** show the highest number of
    customers.

### Product Insights

-   The most preferred vehicle manufacturers include:
    -   Chevrolet
    -   Ford
    -   Toyota
    -   Pontiac
    -   Dodge

### Customer Satisfaction

-   The **overall average rating is 3.14 / 5**.
-   Ratings decline steadily across quarters, indicating growing
    dissatisfaction.

### Sales and Revenue Trends

-   Orders declined from **310 orders in Quarter 1 to 199 in Quarter
    4**.
-   Revenue also shows a consistent **quarter‑over‑quarter decline**.

### Logistics Performance

-   Average shipping time increased significantly across quarters.
-   Longer shipping times correlate with lower customer satisfaction.

------------------------------------------------------------------------

# Business Metrics Summary

  Metric                Value
  --------------------- ------------
  Total Revenue         48,610,993
  Total Orders          1000
  Total Customers       994
  Average Rating        3.14
  Last Quarter Orders   199
  Avg Days to Ship      97.96
  Positive Feedback     44.1%

------------------------------------------------------------------------

# Business Recommendations

### Improve After‑Sales Service

-   Establish a dedicated support team to resolve issues within 48
    hours.
-   Implement automated follow‑ups after order delivery.

### Optimize Logistics

-   Reduce shipping delays through improved logistics partnerships.
-   Introduce real‑time shipment tracking.

### Improve Pricing Strategy

-   Move toward **tiered discount strategies** based on vehicle type and
    demand.
-   Introduce loyalty incentives for returning customers.

### Targeted Marketing

-   Focus on high‑volume metropolitan regions with lower satisfaction
    scores.
-   Use localized campaigns to improve customer engagement.

### Inventory Optimization

-   Prioritize stocking top‑selling vehicle models.
-   Partner with manufacturers for certified pre‑owned programs.

------------------------------------------------------------------------

# SQL Techniques Used

This project uses several SQL techniques including:

-   Aggregations (`COUNT`, `SUM`, `AVG`)
-   Joins between multiple tables
-   Window functions (`RANK`, `LAG`)
-   Common Table Expressions (CTEs)
-   Grouping and ordering
-   Business metric calculations
-   Trend analysis using quarterly grouping

------------------------------------------------------------------------

# Repository Structure

New-Wheels-SQL-Analysis │ ├── sql_queries │ └── analysis_queries.sql │
├── reports │ └── business_analysis_report.pdf │ └── README.md

------------------------------------------------------------------------

# How to Run the Project

1.  Import the SQL database dump into your SQL environment.
2.  Run the provided SQL scripts.
3.  Execute queries sequentially to reproduce the analysis.
4.  Review outputs and insights generated from the queries.

------------------------------------------------------------------------

# Author

Sham Solanki\
Master's in Data Science -- Deakin University

------------------------------------------------------------------------

# License

This project is licensed under the MIT License.
