# Superstore Sales Analysis

This repository contains a comprehensive data analysis of a Superstore's sales and profit data. The project involves data cleaning, exploratory data analysis (EDA), and visualization to derive business insights.

## Project Overview

The primary goal of this analysis is to understand the sales performance and profit margins across different customer segments, product categories, and geographical regions.

## Dataset

The analysis is performed on the `SuperStoreOrders.csv` dataset, which includes information such as:
- **Order Details:** Order ID, Order Date, Ship Date, Ship Mode.
- **Customer Information:** Customer Name, Segment.
- **Product Details:** Product ID, Category, Sub-Category, Product Name.
- **Financial Metrics:** Sales, Quantity, Discount, Profit, Shipping Cost.
- **Geographical Data:** State, Country, Market, Region.

## Key Analysis Steps

1.  **Data Cleaning:**
    - Handled missing values.
    - Removed duplicate records.
    - Converted `Order Date` and `Ship Date` to datetime format.
    - Cleaned and converted `Sales` data to numeric format.
2.  **Exploratory Data Analysis (EDA):**
    - Calculated total sales, profit, and average order value.
    - Analyzed sales and profit by:
        - Customer Segment (Consumer, Corporate, Home Office).
        - Product Category (Technology, Furniture, Office Supplies).
        - Sub-Category (Phones, Copiers, etc.).
        - Geographical Region.
3.  **Visualizations:**
    - Used Matplotlib and Seaborn for clear data representation.
    - Bar plots showing "Total Sales by Customer Segment" and "Total Profit by Customer Segment".
    - Bar plots for sales performance by product category.

## Key Observations

- **Total Sales:** ~12.64M
- **Total Profit:** ~1.47M
- **Top Performing Category:** Technology leads in terms of profit.
- **Customer Segments:** The 'Consumer' segment is the largest driver of sales and profit, followed by 'Corporate'.
- **Regional Insights:** Sales distribution varies significantly across different markets and regions.

## Technologies Used

- Python
- Pandas & NumPy (Data Manipulation)
- Matplotlib & Seaborn (Data Visualization)
- Jupyter Notebook

## How to Run

1.  Ensure you have Python installed.
2.  Install required libraries: `pip install pandas numpy matplotlib seaborn`.
3.  Open `analysis.ipynb` in Jupyter Notebook or VS Code to view the full analysis.

---
*Developed as part of a data analysis performance study.*
