# Olist E-Commerce Sales & Delivery Analytics Dashboard (Power BI)

An end-to-end interactive Power BI dashboard analyzing sales performance, payment behavior, top product categories, delivery efficiency, and customer satisfaction using the Brazilian Olist E-Commerce dataset.

## Dashboard Preview

### 1. Sales Overview
![Sales Overview](screenshots/sales_overview.png)

### 2. Delivery & Customers
![Delivery and Customers](screenshots/delivery_customers.png)

### 3. Data Model (Star Schema)
![Data Model](screenshots/data_model.png)

## Key KPIs & Business Insights
* **Sales Performance:** Generated **13.59M** in Total Sales across **99K Total Orders** with an **Average Order Value (AOV)** of **137.75** and **2.25M** in Total Freight.
* **Customer Satisfaction:** Overall **Average Review Score** stands at **4.09 / 5.0**, with 5-star reviews making up the largest share of ratings.
* **Payment Breakdown:** Credit cards dominate with **78.34%** of total payment value, followed by Boleto at **17.92%**.
* **Top Categories & Regions:** **Health & Beauty**, **Watches & Gifts**, and **Bed Bath Table** lead revenue, while **SP (São Paulo)**, **RJ**, and **MG** drive the highest state-wise sales.
* **Delivery Efficiency:** Served **96K Unique Customers** with an average delivery time of **12.5 days**, achieving a **91.89% On-Time Delivery Rate** alongside **8K Late Orders**.
* **Delivery Impact on Ratings:** On-time orders receive strong customer ratings, whereas late and undelivered orders trigger a sharp drop in review scores.

## Technical Implementation
* **Data Cleaning (Power Query):** Cleaned, standardized, and typed 8 relational tables (`Orders`, `Order_Items`, `Customers`, `Products`, `Category_Translation`, `Payments`, `Reviews`, `Sellers`).
* **Data Modeling:** Designed a Star Schema with a custom `Date_Table` and proper one-to-many relationships for accurate filter propagation.
* **DAX Measures & Columns:** Built a dedicated `_Measures` table (`Total Sales`, `Total Orders`, `AOV`, `Total Freight`, `Avg Review Score`, `Total Customers`, `Avg Delivery Days`, `On-Time Delivery %`, `Late Orders`) and calculated columns (`Delivery_Days`, `Delivery_Status`).
* **Interactive Features:** Cross-page synced `Year` slicers, Top-10 dynamic filters, and interactive cross-filtering across visuals.

## Repository Contents
* `Olist_Ecommerce_Dashboard.pbix` — Complete Power BI Desktop report file
* `Olist_Dashboard.pdf` — Static PDF export of both dashboard pages
* `screenshots/` — Dashboard and Star Schema previews

## Tools & Skills Used
* Power BI Desktop (Power Query, Data Modeling, DAX, Data Visualization)
