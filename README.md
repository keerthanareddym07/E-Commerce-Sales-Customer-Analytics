# \# E-Commerce Sales, Customer Behaviour and Business Performance Analysis

An end-to-end analytics project on real marketplace data: MySQL, SQL, Python and Power BI, from raw CSV files to a four-page dashboard and business recommendations.



# \## Business problem

An online marketplace has thousands of transactions but no clear view of how its revenue is growing, which categories and regions drive it, who its customers are, and whether delivery performance affects customer satisfaction. This project analyzes the data and presents the answers in a dashboard for decision-makers.



# \## Objectives

\- Measure sales performance and trends (revenue, orders, customers, average order value, growth).

\- Understand customer behaviour (value, concentration, one-time vs repeat).

\- Identify top and weak product categories and regional patterns.

\- Link delivery performance to customer satisfaction.

\- Provide recommendations based only on the evidence.



# \## Dataset

\- \*\*Source:\*\* \[Brazilian E-Commerce Public Dataset by Olist (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), licensed CC BY-NC-SA 4.0. Credit: Olist.

\- \*\*Content:\*\* 9 related tables of anonymized orders from 2016 to 2018 (99,441 orders).

\- \*\*Not included in this repository:\*\* the raw data and the Power BI file. To reproduce the project, download the CSV files from Kaggle and place them in `dataset/original/`.

\- \*\*Currency:\*\* all monetary values are in Brazilian reais (BRL).

\- \*\*Purpose:\*\* this project is for learning and portfolio purposes only.

\- Full column descriptions and limitations: `documentation/dataset\_documentation.md`.



# \## Tools

MySQL 8 and MySQL Workbench, SQL, Python (Pandas, NumPy, Matplotlib, Seaborn; notebook run in Google Colab), Power BI Desktop, Git/GitHub.



# \## Project structure

```

E-Commerce-Sales-Customer-Analytics/

├── README.md

├── requirements.txt

├── database/              schema, load, validation and view scripts (MySQL)

├── sql/                   business queries (basic, sales, customer, product, advanced)

├── python/                ecommerce\_eda.ipynb (EDA and cross-check of the SQL numbers)

├── powerbi/               data model, DAX measures and dashboard design notes

├── dashboard-screenshots/ the four dashboard pages

├── reports/               business\_insights.md

└── documentation/         decision log, dataset documentation, workflow, troubleshooting

```



The `sql/` folder holds 45 numbered queries. The queries used in the report were run and cross-checked against Python and Power BI; the others are extra practice queries and were not used for any result.



# \## Method

1\. \*\*Database:\*\* designed a MySQL schema with primary and foreign keys and loaded the nine tables.

2\. \*\*Validation:\*\* uniqueness, orphan-row, NULL, duplicate and reconciliation checks (`database/data\_validation.sql`).

3\. \*\*Key decisions:\*\*

&#x20;  - Customers are counted with `customer\_unique\_id`, because `customer\_id` changes with every order.

&#x20;  - Revenue = sum of item price, excluding freight.

&#x20;  - Canceled and unavailable orders are excluded from sales.

&#x20;  - Payments and reviews are aggregated to one row per order before joining, to avoid inflating revenue.

4\. \*\*SQL analysis:\*\* joins, CTEs, subqueries, CASE, and window functions (LAG, NTILE, DENSE\_RANK, ROW\_NUMBER).

5\. \*\*Python EDA:\*\* data quality, cleaning, charts, and an independent check of the SQL numbers.

6\. \*\*Power BI:\*\* fact table + customer table + date table, DAX measures, four report pages.



# \## Key findings

All figures are in Brazilian reais (BRL). Revenue means item prices, excluding freight, with canceled and unavailable orders removed.



\- \*\*Scale:\*\* 98,199 valid orders and 94,983 customers produced 13,494,400.74 BRL in revenue. The average order is worth 137.42 BRL and holds 1.14 items.

\- \*\*Growth:\*\* Monthly revenue climbed through 2017, peaked in November 2017 (1,003,862.14 BRL), and stayed around 840k to 990k BRL a month from January to August 2018. Comparedwith the same months of 2017, 2018 revenue was about 138% higher, growing from a small base.

\- \*\*Customers rarely come back:\*\* 96.96% of customers ordered only once, and 92% of the repeat customers stopped after a second order.

\- \*\*Sales are concentrated by region:\*\* Three states (SP, RJ, MG) bring 63.36% of revenue. Remote states pay a higher share of revenue in freight (about 25% in MA, RO and AM, against 13.83% in SP).

\- \*\*Delivery matters:\*\* 8.11% of delivered orders arrived late, and late orders score 2.57 on average against 4.29 for on-time orders. Slow is not the same as late: AM is slow but rarely late, while AL and PA are slow and often late.

\- \*\*Categories:\*\* Revenue is spread across many categories. The top three (health\_beauty, watches\_gifts, bed\_bath\_table) bring 25.87%, and the top ten bring 62.38%.



The full analysis is in \[reports/business\_insights.md](reports/business\_insights.md).



## \## Dashboard



The Power BI report has four pages. The Year slicer is synchronized across pages, and the customer visuals do not react to it (they describe each customer's total orders over the whole dataset).



\### Executive Overview

!\[Executive Overview](dashboard-screenshots/page1\_overview.png)



\### Sales Performance

!\[Sales Performance](dashboard-screenshots/page2\_sales\_performance.png)



\### Customer Insights

!\[Customer Insights](dashboard-screenshots/page3\_customer\_insights.png)



\### Product Analysis

!\[Product Analysis](dashboard-screenshots/page4\_product\_analysis.png)



## \## Recommendations



1\. \*\*Reduce late deliveries where they are concentrated.\*\* Late orders score 2.57 against 4.29 for on-time orders. Investigate why orders are late in AL (23.93% late) and PA (12.37% late) before changing delivery estimates.

2\. \*\*Reduce dependence on a few states.\*\* SP, RJ and MG bring 63.36% of revenue. Protect service in those states, and test ways to make buying easier in remote states.

3\. \*\*Look after the leading categories and check the low-rated ones.\*\* Keep health\_beauty, watches\_gifts and bed\_bath\_table well served, and find out why office\_furniture, fashion\_male\_clothing and audio score lower.

4\. \*\*Test ways to get first-time buyers to place a second order.\*\* 96.96% of customers bought once.



Each recommendation has its evidence and caveats in \[reports/business\_insights.md](reports/business\_insights.md).



## \## Limitations



\- No cost data, so profit cannot be analyzed.

\- No product names.

\- Limited repeat purchasing, so retention analysis is thin.

\- First and last months are incomplete, so growth statements exclude them.

\- Data covers 2016 to 2018 only.

\- Review scores and delivery links are associations, not proof of cause.



## \## How to reproduce



1\. Install MySQL 8 (with Workbench) and download the Olist CSV files from Kaggle.

2\. Copy the CSV files to a folder such as `C:/olist\_data/` and edit the path in `database/load\_data.sql`.

3\. Run the scripts in `database/` in this order: `create\_database.sql`, `create\_tables.sql`, `load\_data.sql`, `data\_validation.sql`, `create\_views.sql`.

4\. Run the queries in `sql/`.

5\. Open `python/ecommerce\_eda.ipynb` (Jupyter or Google Colab) and point `DATA\_DIR` to the folder with the CSV files.

6\. In Power BI Desktop, connect to the MySQL database `olist\_ecommerce`, load the views `vw\_sales` and `vw\_customer\_summary`, and follow `powerbi/data\_model.md` and `powerbi/dax\_measures.md`.



Known loading issues (Windows line endings in two files, one skipped review row) are documented in `documentation/decisions.md`.



## \## Author



M.Keerthana, final-year B.Tech Data Science student.



\[LinkedIn](https://www.linkedin.com/in/keerthanareddy07) | \[GitHub](https://github.com/keerthanareddym07)

