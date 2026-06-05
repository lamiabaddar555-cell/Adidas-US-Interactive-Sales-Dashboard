readme_content = """# Adidas Interactive Sales Dashboard

## Overview
The **Adidas Interactive Sales Dashboard** is a data visualization project built to analyze and track sales performance metrics. It provides an at-a-glance view of key performance indicators (KPIs) such as revenue, profit, and unit sales across different dimensions including product categories, regions, and sales methods.

*Note: While the title specifies "US", the regional data displayed on the dashboard highlights Middle Eastern regions.*

Dashboard Overview
<img width="1698" height="861" alt="Adidas Project Excel Dashboard" src="https://github.com/user-attachments/assets/e8ad9d30-89c4-4cc6-970f-f325b83ce254" />


## Features
The dashboard includes the following interactive elements and visualizations:

### Interactivity (Slicers & Timelines)
* **Customer:** Filter data by specific customer IDs or segments (e.g., 32, 33, 34...).
* **Gender:** Filter by Female, Male, or Other.
* **Order Date:** An interactive timeline slider allowing users to filter data by specific months and years (spanning 2024 to 2025).

### Visualizations
1.  **Total Order Per Category (Donut Chart):** Breaks down orders into Accessories, Apparel, and Footwear.
2.  **Revenue Per Quarter (Column Chart):** Tracks revenue performance across Q1, Q2, Q3, and Q4.
3.  **Sales Method (Pie Chart):** Displays the distribution of sales channels (Online, Outlet, Retail, Wholesale).
4.  **Total Units Sold by Product Name (Line Chart):** Highlights the volume of individual products sold (e.g., Stan Smith, Superstar, Adicolor Hoodie, Adilette Slides).
5.  **Profit per Region (Bar Chart):** Compares profitability across different regions (Egypt, Iraq, Oman, KSA, Lebanon).
6.  **Total Discount per Region (Area Chart):** Visualizes the total discount amounts applied in each region.

## Tools Used
* **Microsoft Excel:** Data manipulation, pivot tables, and interactive dashboard creation using Excel charts and slicers.

## How to Use
1. Open the Excel workbook.
2. Navigate to the Dashboard tab.
3. Use the slicers on the left (Customer, Gender) and the timeline at the bottom (Order_Date) to filter the dashboard.
4. The charts will automatically update to reflect the filtered data, allowing for dynamic data exploration and insight generation.
"""

with open("README.md", "w") as f:
    f.write(readme_content)

print("README.md successfully generated.")
