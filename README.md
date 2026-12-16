%md
# E-Commerce Dashboard

## Overview
Sales performance dashboard for the Market Dataset gold star schema
(Indian e-commerce orders, Jan 2024 – Dec 2025). Built on 5 local metric-view
datasets connected in a relationship graph — no hand-written JOINs.

## Data Model
| Dataset | Source table | Key fields |
| --- | --- | --- |
| Fact Orders | workspace.gold.fact_orders | order_id, item_seq, order_status, payment_method, FKs |
| Dim Customer | workspace.gold.dim_customer | customer_state, customer_city, city_tier |
| Dim Product | workspace.gold.dim_product | category, list_price |
| Dim Seller | workspace.gold.dim_seller | tier |
| Dim Date | workspace.gold.dim_date | date, year, month |

Join keys (many-to-one from Fact Orders): customer_key, product_key,
seller_key, order_date_key = date_key.

## Metrics
* Total Revenue — SUM(net_line_amount), INR
* Total Orders — COUNT(DISTINCT order_id)
* Average Order Value — Total Revenue / Total Orders
* Customer Count — COUNT of dim_customer rows

Note: fact grain is the order LINE (order_id + item_seq); order-level counts
use DISTINCT order_id.

## Widgets
* KPI row: Total Revenue, Total Orders, Average Order Value, Total Customers
* Revenue by Month (line, 24 months)
* Revenue by Product Category / Customer State / Seller Tier (bars)
* Revenue by Payment Method (pie)

## Data Quality Notes
* payment_method and product category contain 'n/a' values (unmapped in the
  silver layer) — these are shown, not hidden.


Overall Analysis
Total revenue is ₹107.3M across 53,364 orders from 18,012 customers, with an average order value of ₹2,011.
2025 revenue (₹60.7M) grew ~30% over 2024 (₹46.6M); October is the peak month in both years (festive season), topping out at ₹7.1M in Oct 2025 
Revenue by Month
.
Electronics dominates with ₹52.1M (48.6% of revenue), followed by Fashion (₹17.7M) and Home & Kitchen (₹15.7M) 
Revenue by Product Cate…Revenue by Product Category
.
Maharashtra (₹17.6M), Gujarat (₹12.5M), Tamil Nadu (₹10.9M) lead by customer state 
Revenue by Customer State
.
UPI is the largest known payment method at ₹33.2M (31%), but ~32% of revenue has payment method 'n/a' — a silver-layer mapping gap worth fixing 
Revenue by Payment Met…Revenue by Payment Method
.
Silver and Bronze sellers each drive ~42% of revenue; Gold-tier sellers only 16% — Gold tier is not translating into outsized sales 
Revenue by Seller Tier
.
