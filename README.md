# BirMarket E-Commerce Performance Analytics

An interactive, multi-page Power BI dashboard designed to track and analyze e-commerce performance. This project transforms raw sales, product, and logistics data into actionable insights, focusing on revenue trends, delivery efficiency, and payment method distributions.

## Dashboard Overview

The report consists of three primary views:

### 1. Overview (General Performance)

* **Key Metrics (KPIs):** Total Revenue ($73.06K), Total Orders (3K), Product Categories (120), and Average Delivery Time (5.28 days).
* **Order Distribution:** A treemap visual highlighting the most popular categories, such as "Drills and Mixers."
* **Product Performance:** A Donut chart showcasing the Top 5 products by quantity.
* **Brand Insights:** A bar chart identifying top-performing brands (e.g., Bosch, Ingco).

### 2. Time Analysis (Trends & Logistics)

* **Revenue & Order Trend:** A combined line and area chart showing daily fluctuations in sales and order volume over a 3-month period.
* **Monthly Average Delivery:** A bar-and-line combo chart tracking how delivery speed correlates with order volume growth from September to November.
* **Sales Decomposition:** A decomposition tree allowing users to drill down from total revenue into specific months, categories, and brands.

### 3. Payments (Financial Insights)

* **Commission vs. Sales:** A stacked bar chart analyzing payment methods across different product categories.
* **Payment Preferences:** A breakdown of customer payment habits (Credit to courier, Installments, Apple/Google Pay, etc.).
* **Order Status Heatmap:** A matrix visual showing the relationship between payment methods and final order statuses (Delivered, Cancelled, etc.).

---

## Tools & Skills Used

* **Power BI Desktop:** For data visualization and dashboard layout.
* **DAX (Data Analysis Expressions):** Used for creating custom measures like Average Delivery Days and Total Revenue.
* **Power Query:** Data cleaning and transformation (ETL) to handle category naming and date formatting.
* **Data Modeling:** Established relationships between sales, products, and temporal data.

---

## Key Insights

* **Growth Trend:** Significant revenue spikes were observed in mid-October and late November, suggesting successful promotional periods.
* **Logistics:** While order volume increased toward November, the average delivery time also rose, indicating a need for logistics scaling during peak seasons.
* **Payment Behavior:** A large portion of users (64%) prefer "Credit to Courier" (Kuryera kreditlə), highlighting a specific market preference for post-delivery payment.
