# Store Annual Report — Excel Sales & Customer Analytics Dashboard

## Project Overview
An end-to-end retail data analysis and interactive dashboard project built in **Microsoft Excel** to evaluate store sales performance, customer demographics, order fulfillment, and sales channel efficiency across **31,047 orders** totaling **₹2.12 Crore (₹21,176,377)** in revenue.

![Store Annual Report Dashboard](dashboard_preview.png)

---

## Key Business Metrics 
* **Total Revenue:** ₹21,176,377
* **Total Orders:** 31,047
* **Delivery Success Rate:** 92.25% (28,641 Delivered | 1,045 Returned | 844 Cancelled | 517 Refunded)
* **Peak Sales Month:** March (₹1,928,066 across 2,819 orders)
* **Top Performing Channel:** Amazon (35.48% of total orders)
* **Primary Customer Segment:** Women (69.42% of orders; ₹13,562,773 in revenue) and Adults (50.06% of orders)

---

## Dataset & Workbook Structure
The workbook (`Store_Data_Analysis.xlsx`) is organized into raw data, analytical pivot tables, and an executive dashboard:
* **`DataSet`:** Cleaned transactional dataset containing order IDs, customer demographics (`Gender`, `Age`, `Age Group`), order dates/months, order statuses, sales channels, shipping states, and order amounts.
* **`Report`:** Interactive executive dashboard consolidating KPIs, charts, and slicers for dynamic filtering.
* **`Orders Vs Sales`:** Monthly trend analysis comparing order volume against total revenue from January to December.
* **`Order Vs Channels`:** Channel share breakdown across Amazon, Myntra, Flipkart, Ajio, Nalli, Meesho, and Others.
* **`Age group Vs Gender` & `Men Vs Women`:** Demographic segmentation by age group (`Adult`, `Teenager`, `Senior`) and gender contribution to total sales.
* **`Order Status`:** Fulfillment breakdown across Delivered, Returned, Cancelled, and Refunded orders.
* **`Top 5 States`:** Geographic revenue leaders led by Maharashtra, Karnataka, Uttar Pradesh, Telangana, and Tamil Nadu.

---

## Key Insights & Business Recommendations
1. **Focus Marketing on Core Demographics:** Women generate ~69% of order volume and ₹13.56M in revenue, with Adult women (34.59%) forming the single largest buyer segment. Targeted seasonal campaigns should prioritize this group.
2. **Optimize Top Sales Channels:** **Amazon (35.48%)**, **Myntra (23.36%)**, and **Flipkart (21.59%)** drive over 80% of total orders. Inventory allocation and promotional budgets should be weighted toward these three marketplaces.
3. **Address Q4 Sales Dip:** Order volume and revenue peak in Q1 (January–March) and gradually soften toward Q4 (October–December). Introducing festive-season bundles and targeted Q4 retention offers can help smooth year-end revenue.
4. **Prioritize High-Value States:** **Maharashtra (₹2.99M)**, **Karnataka (₹2.65M)**, and **Uttar Pradesh (₹2.10M)** lead regional revenue, making them prime candidates for faster fulfillment hubs and regional ad spend.

---

## Tools & Excel Techniques Used
* **Data Cleaning & Feature Engineering:** Standardized order dates into months, categorized customer ages into `Teenager`, `Adult`, and `Senior` groups, and validated transactional records.
* **Data Modeling & Aggregation:** Built multi-dimensional Pivot Tables and Pivot Charts across 6 analytical views.
* **Interactive Reporting:** Designed a unified dashboard (`Report`) equipped with interactive slicers for self-service exploration.