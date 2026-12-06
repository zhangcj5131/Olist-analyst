- # Olist Delivery Performance & Sales Analysis

  **Why were orders late more often in some Brazilian states, and what changed when merchandise sales jumped in November 2017?**

  I built an analysis pipeline for Olist’s Brazilian e-commerce data using **Python (Pandas), DuckDB SQL, and Power BI**. I cleaned and joined four source tables, built separate datasets for orders and order items, and analyzed delivery performance and sales. I then built a two-page Power BI report and checked selected chart values against the SQL results.

  **Analysis period:** January 2017 through August 2018, based on purchase date.

  ![olist-project-overview](./README.assets/olist-project-overview-6578877.png)

  ## Key Findings

  - **Delivery estimates deserve a closer look in AL.** AL had the highest late delivery rate at **21.46%**, while AM had the lowest at **2.76%**. Their average actual delivery times differed by about **2 days**, while AM’s average estimated delivery time was nearly **13 days longer**. I recalculated estimated delivery times from the underlying date fields to verify the figures. The comparison gives a reason to investigate AL’s estimates, though state-level averages alone cannot establish what caused the gap.
  - **November’s sales increase came with more orders and a lower average order value.** Merchandise sales rose from **BRL 648,247.65** in October 2017 to **BRL 987,765.37** in November, an increase of **BRL 339,517.72**. I compared order counts and average order value to understand the change, then examined which categories appeared in more orders. The **bed, table, and bath** category had the largest increase, appearing in **362 more orders**.

  ## Explore the Project

  ### 1. [Prepare the Data with Pandas](./1.olist_pandas.ipynb)

  I cleaned and joined the **orders, order items, products, and customers** tables. I created two datasets at different levels of detail. The delivery dataset has **one row per order**, and the sales dataset has **one row per order item**. This lets me sum merchandise prices at the item level and count each order once when measuring order volume.

  ### 2. [Investigate Delivery and Sales with DuckDB SQL](./2.Olist_sql_analysis.ipynb)

  I ranked states by the share of eligible orders delivered late, checked how actual delivery times compared with estimates, and verified the estimated durations using the date fields. For sales, I calculated monthly merchandise sales and distinct order counts, identified the largest month-to-month sales increase in the analysis period, and investigated it using order volume, average order value, and category-level order counts.

  ### 3. [View the Power BI Report and Screenshots](./3.powerBI_project.md)

  I imported three SQL result tables into Power BI and built two report pages. **Delivery Performance** shows late delivery rates and actual versus estimated delivery days by state. **Sales Performance** shows the monthly sales trend and the ten product categories with the largest order count increases from October to November 2017. I checked selected values in both pages against the DuckDB output.

  ## Data and Metric Notes

  - The [data folder](./data/) contains the project data. **olist.duckdb** is the local database used for the SQL analysis.
  - Merchandise sales cover delivered orders, exclude freight charges, and are reported in **BRL**.
  - Late delivery rate is the number of late orders divided by the number of orders eligible for the delivery analysis.
  - An order can appear in multiple product categories. Category-level order counts are calculated separately and cannot be added to get the overall distinct order count.