# 📊 SQL Data Analytics Project – Retail & ERP Industry

> **🔗 Note:** This project builds on the [SQL Data Warehouse Project – Retail & ERP Analytics](https://github.com/PranavAdhau/sql-data-warehouse-project), where the Medallion Architecture warehouse was first designed.  

## 📌 Executive Summary  

**Business Problem:**  
In the **Retail & ERP industry**, businesses often struggle with fragmented analytics across **customers and products**. While raw data is available in CRM and ERP systems, deriving **insightful KPIs** (e.g., Recency, AOV, Lifespan) and building **segmentation models** is challenging without systematic SQL analytics.  

**Solution:**  
This project demonstrates the use of **SQL-based exploratory and advanced analytics** on top of a structured Data Warehouse. It leverages datasets from CRM & ERP systems to conduct **time series**, **ranking**, and **magnitude** analysis. It also builds **customer and product segmentation models** that provide high-value business insights.  

**Impact (Learning Outcomes):**  
- Built SQL logic to calculate **foundational KPIs** such as Recency, Average Order Value (AOV), Average Monthly Spend, and Lifespan.  
- Designed **customer segmentation** (VIP, Regular, New) and **product performance grouping** (High-Performer, Mid-Range, Low-Performer).  
- Practiced advanced **SQL analytics techniques** such as part-to-whole analysis, ranking, and cumulative growth trends.  

---

## 🔎 Business Problem  

Businesses face recurring challenges when analyzing CRM & ERP datasets:  

- **Limited Insights:** While sales and customer data exist, decision-makers lack **derived KPIs** for deeper analysis.  
- **Lack of Segmentation:** Without behavioral grouping, it’s hard to identify **VIP customers** or **high-performing products**.  
- **Reactive Decision-Making:** Businesses often make short-term choices without understanding **long-term trends** like recency, lifespan, or cumulative sales.  

📊 **Without SQL analytics, it is difficult to answer mission-critical questions such as:**  

- *“Who are our **top customers** by value and how recently have they purchased?”*  
- *“Which products should be promoted as **High-Performers**, and which are underperforming?”*  
- *“How much revenue does each customer segment contribute to the whole business?”*  

---

## ⚙️ Methodology  

This project applies **SQL-driven analytics** in a structured, stepwise approach:  

1. **Exploratory Data Analysis (EDA):**  
   - Time series, ranking, magnitude, and cumulative trend analysis.  
   - Exploration of dimensions (customers, products, dates).  

2. **Foundational KPI Calculations:**  
   - Recency, Average Order Value (AOV), Average Monthly Spend, Lifespan.  

3. **Advanced Business Analytics:**  
   - **Customer Segmentation**: Categorizing into VIP, Regular, New.  
   - **Product Segmentation**: Identifying High-Performers, Mid-Range, Low-Performers.  
   - **Part-to-Whole Analysis**: Contribution of customers/products to total revenue.  

4. **Final Reporting Views:**  
   - `gold.report_customers` → Customer-level KPIs & segmentation.  
   - `gold.report_products` → Product-level KPIs & segmentation.  

---

## 🛠️ Skills & Technologies  

- **SQL Development:** Window Functions, Aggregations, Joins, CTEs, Views.  
- **Data Analytics:** EDA, Time Series Analysis, KPI Calculation, Segmentation.  
- **Data Engineering Concepts:** ETL-style transformations, part-to-whole analysis.  
- **Tools:** SQL Server, SQL Server Management Studio (SSMS), CSV-based datasets.  

---

## 📊 Results and Business Recommendations  

✅ **Results:**  
- Generated **Customer Report**: Segments customers by behavior and computes KPIs (Recency, AOV, Avg. Monthly Spend, Lifespan).  
- Generated **Product Report**: Segments products by performance and computes KPIs (Recency, Avg. Order Revenue, Avg. Monthly Revenue).  
- Produced **analytical datasets** ready for dashboarding and advanced reporting.  

💡 **Recommendations:**  
- Use customer segments (VIP, Regular, New) for **targeted marketing and retention strategies**.  
- Prioritize **High-Performing Products** for promotions while reviewing underperforming products for discontinuation or discounts.  
- Build BI dashboards (Power BI / Tableau) on top of these analytical datasets for **real-time insights**.  

---

## 🔮 Next Steps  

Future work will extend beyond SQL analytics into visualization and broader data coverage:  

1. **BI Dashboarding:** Build interactive dashboards to visualize KPIs, customer segments, and product groups.  
   
2. **Data Expansion:** Add Finance & Marketing datasets to widen the scope of insights.  
3. **Automation:** Automate report generation with stored procedures and scheduling.  

---

## 📂 Repository Structure  

```bash
sql-data-analytics-project/
│
├── datasets/                     # Datasets at different warehouse stages
│   ├── csv-files/                
│   │   ├── bronze.crm_cust_info.csv
│   │   ├── bronze.crm_prd_info.csv
│   │   ├── bronze.crm_sales_details.csv
│   │   ├── bronze.erp_cust_az12.csv
│   │   ├── bronze.erp_loc_a101.csv
│   │   ├── bronze.erp_px_cat_g1v2.csv
│   │   ├── silver.crm_cust_info.csv
│   │   ├── silver.crm_prd_info.csv
│   │   ├── silver.crm_sales_details.csv
│   │   ├── silver.erp_cust_az12.csv
│   │   ├── silver.erp_loc_a101.csv
│   │   ├── silver.erp_px_cat_g1v2.csv
│   │   ├── gold.dim_customers.csv
│   │   ├── gold.dim_products.csv
│   │   ├── gold.fact_sales.csv
│   │   ├── gold.report_customers.csv
│   │   └── gold.report_products.csv
│
├── scripts/                      # SQL Analytics Scripts
│   ├── 00_init_database.sql
│   ├── 01_database_exploration.sql
│   ├── 02_dimensions_exploration.sql
│   ├── 03_date_range_exploration.sql
│   ├── 04_measures_exploration.sql
│   ├── 05_magnitude_analysis.sql
│   ├── 06_ranking_analysis.sql
│   ├── 07_change_over_time_analysis.sql
│   ├── 08_cumulative_analysis.sql
│   ├── 09_performance_analysis.sql
│   ├── 10_data_segmentation.sql
│   ├── 11_part_to_whole_analysis.sql
│   ├── 12_report_customers.sql
│   └── 13_report_products.sql
│
└── README.md                     # Project Documentation
```