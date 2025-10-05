📊 Zepto Sales Analysis – SQL Project

An end-to-end SQL data analysis project performed on Zepto Product Dataset, focused on data cleaning, transformation, and insight extraction to identify revenue opportunities and inventory optimization strategies.

🔍 Project Overview

This project analyzes Zepto’s product data to:

Identify top-value products based on pricing and discounts

Highlight revenue leakages due to out-of-stock high-demand items

Calculate category-wise revenue and inventory metrics

Standardize pricing using price-per-gram comparison

Classify products into Low / Medium / Bulk weight segments

🧠 Key SQL Problems Solved
Query	Description
Q1	Top 10 best-value products by discount %
Q2	High-MRP products that are out of stock
Q3	Estimated revenue per category
Q4	Premium products (MRP > ₹500 & low discount)
Q5	Top 5 discount-heavy categories
Q6	Price-per-gram comparison
Q7	Product categorization by weight (Low / Medium / Bulk)
Q8	Total inventory weight per category
🧾 Sample SQL Query
-- Q1. Find the top 10 best-value products based on the discount percentage.
SELECT DISTINCT name, mrp, discount_percent
FROM zepto
ORDER BY discount_percent DESC
LIMIT 10;

✅ Insights & Conclusions

✔ High-discount products are ideal for promotions and featured listings
✔ Out-of-stock premium items indicate lost revenue — restocking required
✔ Category-wise revenue trends help in strategic inventory planning
✔ Products with high MRP but low discount can be positioned as premium offerings
✔ Price-per-gram analysis reveals real value-for-money products

📌 Tech Stack
Tool	Purpose
SQL (PostgreSQL / MySQL Compatible)	Data Querying & Analysis
Excel / CSV	Data Source
