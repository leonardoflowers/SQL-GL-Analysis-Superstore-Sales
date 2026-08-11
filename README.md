# SQL-GL-Analysis-Superstore-Sales

## Overview

This project shows the type of SQL work a Transaction Advisory Services (TAS) analyst might do when starting a financial review. The goal is to understand a new dataset, identify important business trends, and find potential problems or unusual results. Using the Superstore Sales dataset as an example of company sales data, I created 15 SQL queries to answer 8 business questions. These questions looked at sales growth, customer risk, profit margins, and how well the business is operating.

Dataset
Source: Superstore Sales Dataset (Kaggle)
Size: 9,994 transaction rows, 2014–2017
Tool: MySQL / MySQL Workbench
Business Questions & Key Findings

## Business Question Key Finding

### 1. Is the business growing? 

Revenue grew by about 51% from 2014 to 2017, with sales being highest during the fourth quarter (Q4) each year.


### 2. Where is the business concentrated? 

Furniture brings in a lot of sales, but it has the lowest profit margin of all the categories at 2.49%. The Central region’s Furniture category is the only region and category combination that loses money.


### 3. Are we overexposed to a few customers? 

No single customer makes up a large part of the company’s revenue. The top customer accounts for only 1.09% of total revenue but still resulted in a net loss because of one heavily discounted order.


### 4. Is revenue overly dependent on a small group of customers? 

No, the top 10 customers make up only 6.7% of the company’s total revenue, showing that the business is not dependent on a small number of customers.


### 5. Where is money actually made vs. lost? 

3 of 17 product groups lose money: Tables, Bookcases, and Supplies. Tables had the biggest loss, costing the company $17,726.


### 6. Is discounting destroying margin? 

Yes, profit becomes negative when discounts go above about 20% and drops to -119% when discounts reach 50% or more.


### 7. Which transactions are actively losing money? 

1,871 orders, or 18.72% of all orders, lost a total of $156,132. Most of these losses came from expensive Machine orders and Binders orders that had an 80% discount.


### 8. Is the business fulfilling orders efficiently?

Yes, shipping is fast and consistent across all options, with no signs of major delays. 


## The Central Thread

Discounts, rather than the products, customers, or shipping operations, appear to be the main reason the company is losing profit. This finding is supported by four different SQL queries (2, 5, 6, and 7), which all point to discounts as the main root cause of the company’s profitability from different perspectives.



## Skills Demonstrated


Aggregation & date functions (SUM, YEAR, QUARTER, DATEDIFF)
GROUP BY across multiple dimensions
Window functions (OVER())
Subqueries and CTEs (WITH)
Calculated fields and HAVING
CASE statements for custom bucketing
Filtering logic (WHERE)


## Files
superstore_queries.sql — all 15 queries, organized by business question
SQL_GL_Analysis_Business_Questions.pdf — full write-up with query screenshots and findings
SQL_GL_Analysis_Business_Memo.md — one-page executive summary memo
