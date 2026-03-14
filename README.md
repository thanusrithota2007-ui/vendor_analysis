# Vendor Performance Analysis

## Problem Statement
Businesses often work with multiple vendors, but not all vendors contribute equally to revenue and profitability.  
This project analyzes vendor data to understand sales patterns, identify top-performing vendors, and explore relationships between purchase, sales, and freight metrics.

## Overview

This project analyzes vendor-related data to understand sales performance, pricing patterns,
and profitability. The dataset was distributed across multiple relational tables, so the first
step involved integrating data from different sources to build a unified dataset for analysis.

The project demonstrates SQL-based data integration, feature engineering, and exploratory
data analysis (EDA) to uncover insights about vendor performance.

---

## Dataset Structure

The analysis uses the following six tables:

| Table Name | Description |
|---|---|
| `begin_inventory` | Inventory levels at the beginning of the period |
| `end_inventory` | Inventory levels at the end of the period |
| `purchase_prices` | Vendor purchase prices for products |
| `purchases` | Records of product purchases from vendors |
| `sales` | Sales transactions of products |
| `vendor_invoice` | Vendor invoice information including freight costs |

---

## Data Integration

Since relevant variables were spread across multiple tables, the data was integrated using SQL joins.

### Steps Performed

1. Examined relationships between the six tables.
2. Used `INNER JOIN` and `LEFT JOIN` operations to combine relevant attributes.
3. Extracted key variables including:
   - Vendor ID
   - Purchase price
   - Sales quantity
   - Purchase quantity
   - Freight cost
   - Sales revenue
4. Created a single analytical dataset for vendor-level analysis.

> Query optimization techniques were applied to improve efficiency.

---

## Feature Engineering

Additional metrics were calculated to support the analysis:

- **Profit** — Sales − Purchase Cost
- **Purchase vs Actual Price Difference**
- **Vendor Sales Volume**
- **Purchase Quantity vs Sales Quantity** comparison

These metrics help evaluate vendor contribution and profitability.

---

## Exploratory Data Analysis

EDA was performed using Python (Pandas, Matplotlib, Seaborn).

### Univariate Analysis

- Purchase Price Distribution
- Sales Distribution
- Box Plot for price spread
- Unique Vendor Count
- Top Vendors Bar Chart

### Bivariate Analysis

Relationships between variables were explored through visualizations:

- Purchase Price vs Actual Price
- Purchase Quantity vs Sales Quantity
- Freight Cost vs Purchase Quantity
- Sales vs Profit

### Correlation Analysis

A correlation heatmap was generated to identify relationships between numerical variables such as:

- Purchase price
- Sales revenue
- Profit
- Purchase quantity
- Freight cost

This helps identify factors influencing vendor performance.

### Visualization Example
![Correlation Heatmap](heatmap.png)

---

## Key Insights

- A small number of vendors contribute significantly to overall sales.
- Freight cost increases with purchase quantity but does not always translate into higher profit.
- Profitability varies across vendors depending on pricing and sales volume.
- Purchase price and sales values show noticeable correlation.

---

## Tools & Technologies

| Category | Tools |
|---|---|
| Data Integration | SQL (Joins, Query Optimization) |
| Data Analysis | Python, Pandas |
| Visualization | Matplotlib, Seaborn |
| Version Control | Git & GitHub |

---

## Author

**Thanusri**  
B.Tech CSE (Data Science)