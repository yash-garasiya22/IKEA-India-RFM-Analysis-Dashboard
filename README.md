1. 📊 IKEA India Customer Retention & RFM Analysis Dashboard:

An end-to-end data analytics project built for **IKEA India**—a leading retailer of affordable home furniture, functional designs, and modern living ideas. Using **SQL, Python, and Power BI**, this project extracts, cleans, and visualizes customer purchasing behavior, churn trends, and RFM (Recency, Frequency, Monetary) segmentation to help retain high-value shoppers and grow repeat furniture and home-decor orders.


2. 📝 Project Overview / Purpose:
The **IKEA India Customer Retention & RFM Analysis Dashboard** is a 3-page executive report designed to track **$18M in total revenue** across **6K customers** and uncover key drivers behind a **50.9% churn rate**. Starting with raw transactional records extracted via SQL and cleaned in Python, this dashboard connects time-series revenue trends, customer segmentation, and regional performance to help retail and marketing teams retain seasonal home-furnishing shoppers and boost customer lifetime value.


3. 🗂️ Dataset Overview & Key Columns:
The dataset was extracted from IKEA retail transaction records and refined into **805,620 cleaned rows** across **21 columns** covering customer orders, product details, and engineered RFM metrics:

4. Important Columns:
* **Transaction & Product Details:** `Invoice`, `StockCode`, `Description`, `Quantity`, `Price`, `Revenue`, `InvoiceDate`, `InvoiceMonth`
* **Customer & Geographic Info:** `Customer ID`, `Country`
* **RFM & Retention Features:** `Recency`, `Frequency`, `Monetary`, `R_Score`, `F_Score`, `M_Score`, `Segment`, `IsChurned`


5. 🔄 End-to-End Data Workflow:
1. **Data Extraction (SQL):** Queried and joined raw customer, order, and product tables to filter valid transactions and aggregate key customer metrics.
2. **Data Cleaning & Feature Engineering (Python):** Handled missing values, removed duplicates, standardized date/currency formats across **805,620 rows**, and engineered Recency, Frequency, Monetary, and churn indicators.
3. **Data Modeling & Visualization (Power BI):** Built a star-schema data model, created dynamic DAX measures, and designed a 3-page interactive executive dashboard.

6. 🛠️ Tech Stack & Tools:
The project was built using the following tools and techniques:
* 🗄️ **SQL** – Data extraction, filtering, joins, and initial aggregation of raw transactional records.
* 🐍 **Python (Pandas, NumPy)** – Data cleaning, handling missing/null values, outlier checks, and preprocessing **805,620 rows** for BI reporting.
* 📊 **Power BI Desktop** – Interactive data visualization, KPI cards, and executive storytelling.
* 🧹 **Power Query** – Final data shaping and schema validation prior to loading.
* 🧮 **DAX (Data Analysis Expressions)** – Custom measures for Total Revenue ($18M), Churn Rate (50.9%), Avg Customer Value ($3K), and dynamic RFM scoring (R, F, M averages).
* 🔗 **Interactive Bookmarks & UX** – Custom bookmark toggles (Revenue vs. Customer view, Segment vs. Country view), multi-select slicers, and a global **Clear All Filters** reset button.
* 🎨 **Custom JSON Theme** – Branded IKEA color palette (`#003399` blue and `#F7E600` yellow) with conditional formatting.


7. 📈 Key Insights & Business Recommendations:
* **VIP Loyalty Program for "Champions":** 20% of customers (*Champions*) generate nearly **60% of total revenue ($10M)**. *Action:* Introduce exclusive perks like early access to new home designs and free priority furniture delivery to protect top buyers.
* **Win-Back Campaigns for "At Risk" Customers:** 1,463 customers in the *At Risk* and *Need Attention* segments represent **$1.9M in slipping revenue**. *Action:* Trigger automated emails/SMS with personalized 10–15% discount vouchers on home decor and essentials before churn occurs.
* **Pre-Season Retention Offers:** Customer churn spikes sharply in **May (55.4%)** and **December (78.4%)**. *Action:* Launch targeted re-engagement campaigns 3–4 weeks early (in April and October) to convert seasonal home-makeover shoppers into repeat buyers.
* **Market Expansion in High-Spending Regions:** **83% of revenue ($15M)** is concentrated in the top market (UK), while Germany, France, and EIRE show higher average spend per customer. *Action:* Increase targeted marketing in high-AOV markets to expand the customer base and reduce single-market dependency.


8. 📁 Files in This Repository:
* `data_extraction.sql` – SQL queries used to extract and prepare the dataset.
* `data_cleaning.ipynb` / `data_cleaning.py` – Python script used for data cleaning and RFM preprocessing.
* `IKEA_India_RFM_Analysis.pbix` – Full interactive Power BI Desktop report file.
* `Screenshots/` – High-resolution previews of the **Overview**, **RFM Analysis**, and **Key Business Recommendations** pages.
* `theme.json` – Custom Power BI theme file used for styling.


9. 👤 Author:
**Yash Garasiya**  
* **LinkedIn:** [://linkedin.com](https://www.://linkedin.com)  
* **Email:** yashgarasiya2@gmail.com

10. Screenshort:
    Dashboard Preview(https://github.com/yash-garasiya22/Data-Analyst-Project/blob/main/Snapshort%20Of%20My%20Project.png)

