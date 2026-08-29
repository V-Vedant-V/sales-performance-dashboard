# Sales Performance Dashboard

An end-to-end data analytics project analyzing sales and profitability using the Sample Superstore dataset.

The project covers data cleaning, exploratory data analysis (EDA), business insight generation, and the development of an interactive Tableau dashboard. The dashboard enables users to monitor key performance indicators and explore sales and profitability across time, regions, customer segments, product categories, and individual products.

## Dashboard Preview

![Sales Performance Dashboard](visuals/sales_performance_dashboard.png)

## Business Questions

This project aims to answer the following business questions:

1. How have sales and profit changed over time?
2. Which product categories and sub-categories generate the most sales and profit?
3. Which sub-categories are contributing to business losses?
4. How does discounting relate to profitability?
5. Which regions perform best and worst in terms of profit?
6. Which products and customers contribute the most to losses?
7. How does performance differ across customer segments?

## Tools & Technologies

- **Python** — Data cleaning, transformation, and exploratory data analysis
- **Pandas** — Data manipulation and aggregation
- **Matplotlib & Seaborn** — Exploratory data visualization
- **Jupyter Notebook** — Analysis and documentation
- **Tableau Public** — Interactive dashboard development and visualization
- **Git & GitHub** — Version control and project hosting

## Dataset

The project uses the **Sample Superstore** dataset, containing transactional sales data across products, customers, regions, and order dates.

- **Rows:** 10,194
- **Original Features:** 21
- **Orders:** 5,111
- **Customers:** 804
- **Time Period:** 2023–2026

Key fields include Sales, Profit, Discount, Quantity, Category, Sub-Category, Region, Segment, Customer Name, and Order Date.

## Data Preparation

The raw dataset was cleaned and prepared in Python using Pandas before analysis and dashboard development.

Key preparation steps included:

- Checked the dataset for missing values and duplicate records.
- Converted order and shipping dates to appropriate datetime formats.
- Standardized postal codes while preserving Canadian postal codes and leading zeros.
- Validated numerical and categorical fields.
- Created Year, Month, and Month Number fields for time-based analysis.
- Calculated Shipping Days from order and ship dates.
- Exported cleaned and dashboard-ready datasets for further analysis and Tableau.

## Key Insights

- **Overall Performance:** The business generated approximately **$2.33M in sales** and **$292.3K in profit**, with an overall **profit margin of 12.56%** across 5,111 orders.

- **Strong Recent Growth:** Sales increased by approximately **29.8% in 2025** and **21.4% in 2026**. Profit also increased during both years, although profit growth in 2026 was slower than sales growth.

- **Category Profitability:** Technology generated the highest profit at approximately **$146.5K**, while Furniture produced about **$754.7K in sales but only $19.7K in profit**, indicating weak profitability.

- **Loss-Making Sub-Categories:** Tables were the largest loss-making sub-category at approximately **-$17.8K profit**, while Bookcases and Supplies were also unprofitable.

- **Discount & Profitability:** Profitability generally deteriorated at higher discount levels. Discount levels of **30% and above were loss-making overall**, suggesting that aggressive discounting is an important contributor to profitability issues.

- **Regional Performance:** The West generated the highest profit at approximately **$110.8K**, while the Central region showed weaker profitability despite generating more sales than the South.

- **High Sales Do Not Always Mean High Profit:** Several high-revenue products and customers generated losses, demonstrating the importance of evaluating profitability alongside sales.

- **Customer Segments:** Consumer was the largest segment by sales, while **Home Office achieved the highest profit margin at approximately 14.02%**.

## Business Recommendations

Based on the analysis, the following actions could help improve profitability:

1. **Review high-discount strategies:** Evaluate transactions with discounts of 30% or more, particularly for products and sub-categories that consistently generate losses.

2. **Improve Furniture profitability:** Investigate pricing, discounting, and cost structures within Furniture, with particular attention to Tables and Bookcases.

3. **Investigate loss-making products:** Identify products that repeatedly generate negative profit and review whether their pricing, discounts, or associated costs should be adjusted.

4. **Focus on profitable growth:** Evaluate performance using both sales and profit rather than revenue alone, since several high-sales products and customers are not necessarily profitable.

5. **Review Central region performance:** Investigate why the Central region produces relatively weak profit despite substantial sales, particularly across its loss-making sub-categories.

6. **Protect high-performing areas:** Maintain and expand profitable areas such as Technology, Copiers, and strong-performing regions while monitoring whether growth remains profitable.

## Interactive Dashboard

The Tableau dashboard provides an interactive view of the company's sales and profitability performance.

### Dashboard Features

- KPI cards for **Total Sales, Total Profit, Total Orders, and Profit Margin**
- Monthly sales and profit trend analysis
- Regional profitability comparison
- Profit analysis by product sub-category
- Identification of the top loss-making products
- Interactive filters for **Year, Region, Segment, and Category**
- Tooltips containing additional sales and profitability information

### View the Live Dashboard

[View Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/vedant.mahajan2220/viz/SalesPerformanceDashboard_17879883113340/SalesPerformanceDashboard)

## Project Structure

```text
sales-performance-dashboard/
├── data/
│   ├── raw/
│   │   └── sample_-_superstore.xls
│   └── cleaned/
│       ├── superstore_cleaned.csv
│       └── superstore_dashboard.csv
├── notebooks/
│   ├── 01_data_cleaning.ipynb
│   ├── 02_exploratory_data_analysis.ipynb
│   └── 03_dashboard_preparation.ipynb
├── visuals/
│   └── sales_performance_dashboard.png
├── README.md
├── requirements.txt
└── .gitignore
