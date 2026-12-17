# E-Commerce Sales, Customer Behaviour and Business Performance Analysis

An end-to-end analytics project on real marketplace data: MySQL, SQL, Python and Power BI, from raw CSV files to a four-page dashboard and business recommendations.



## Business problem

An online marketplace has thousands of transactions but no clear view of how its revenue is growing, which categories and regions drive it, who its customers are, and whether delivery performance affects customer satisfaction. This project analyzes the data and presents the answers in a dashboard for decision-makers.

## Objectives

1. Measure sales performance and trends (revenue, orders, customers, average order value, growth).
2. Understand customer behaviour (value, concentration, one-time vs repeat).
3. Identify top and weak product categories and regional patterns.
4. Link delivery performance to customer satisfaction.
5. Provide recommendations based only on the evidence.

## \## Dataset

* \- \*\*Source:\*\* \[Brazilian E-Commerce Public Dataset by Olist (Kaggle)](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce), licensed CC BY-NC-SA 4.0. Credit: Olist.
* \- \*\*Content:\*\* 9 related tables of anonymized orders from 2016 to 2018 (99,441 orders).
* \- \*\*Not included in this repository:\*\* the raw data and the Power BI file. To reproduce the project, download the CSV files from Kaggle and place them in `dataset/original/`.
* \- \*\*Currency:\*\* all monetary values are in Brazilian reais (BRL).
* \- \*\*Purpose:\*\* this project is for learning and portfolio purposes only.
* \- Full column descriptions and limitations: `documentation/dataset\_documentation.md`.

## Tools

MySQL 8 and MySQL Workbench, SQL, Python (Pandas, NumPy, Matplotlib, Seaborn, Jupyter), Power BI Desktop, Excel (optional), Git/GitHub.

## Project structure

```
Ecommerce-Data-Analytics/
├── README.md, START\_HERE.md, requirements.txt
├── dataset/        original/ (download here), cleaned/
├── database/       create, load, validate, views, import guide
├── sql/            45 business queries in 5 files
├── python/         ecommerce\_eda.ipynb, supporting\_scripts/
├── powerbi/        data model, DAX measures, dashboard design guide
├── reports/        business\_insights.md
└── documentation/  dataset docs, workflow, troubleshooting, roadmap, interview prep
```

## Method

1. **Database:** designed a MySQL schema with primary and foreign keys and loaded the nine tables.
2. **Validation:** uniqueness, orphan-row, NULL, duplicate and reconciliation checks (`database/data\_validation.sql`).
3. **Key decisions:**

   * Customers are counted with `customer\_unique\_id`, because `customer\_id` changes with every order.
   * Revenue = sum of item price, excluding freight.
   * Canceled and unavailable orders are excluded from sales.
   * Payments and reviews are aggregated to one row per order before joining, to avoid inflating revenue.
4. **SQL analysis:** joins, CTEs, subqueries, CASE, window functions (LAG, running totals, RANK, DENSE\_RANK, ROW\_NUMBER, NTILE).
5. **Python EDA:** data quality, cleaning, charts, and an independent check of the SQL numbers.
6. **Power BI:** fact table + customer table + date table, DAX measures, four report pages.





## \## Key findings

All figures are in Brazilian reais (BRL). Revenue means item prices, excluding freight, with canceled and unavailable orders removed.



\- \*\*Scale:\*\* 98,199 valid orders and 94,983 customers produced 13,494,400.74 BRL in revenue. The average order is worth 137.42 BRL and holds 1.14 items.

\- \*\*Growth:\*\* Monthly revenue climbed through 2017, peaked in November 2017 (1,003,862.14 BRL), and stayed around 840k to 990k BRL a month from January to August 2018. Compared with the same months of 2017, 2018 revenue was about 138% higher, growing from a small base.

\- \*\*Customers rarely come back:\*\* 96.96% of customers ordered only once, and 92% of the repeat customers stopped after a second order.

\- \*\*Sales are concentrated by region:\*\* Three states (SP, RJ, MG) bring 63.36% of revenue. Remote states pay a higher share of revenue in freight (about 25% in MA, RO and AM, against 13.83% in SP).

\- \*\*Delivery matters:\*\* 8.11% of delivered orders arrived late, and late orders score 2.57 on average against 4.29 for on-time orders. Slow is not the same as late: AM is slow but rarely late, while AL and PA are slow and often late.

\- \*\*Categories:\*\* Revenue is spread across many categories. The top three (health\_beauty, watches\_gifts, bed\_bath\_table) bring 25.87%, and the top ten bring 62.38%.



The full analysis is in \[reports/business\_insights.md]

(reports/business\_insights.md).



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





## Limitations

* No cost data, so profit cannot be analyzed.
* No product names.
* Limited repeat purchasing, so retention analysis is thin.
* First and last months are incomplete, so growth statements exclude them.
* Data covers 2016 to 2018 only.

## How to reproduce

1. Read `START\_HERE.md` and install the tools.
2. Download the dataset into `dataset/original/` and run `python python/supporting\_scripts/check\_schema.py`.
3. Run the scripts in `database/` (see `database/import\_instructions.md`).
4. Run the queries in `sql/`.
5. Run `python/ecommerce\_eda.ipynb`.
6. Build the dashboard using `powerbi/`.

## Author

M.Keerthana, final-year B.Tech Data Science student. 

\[LinkedIn](www.linkedin.com/in/keerthanareddy07) |

&#x20;\[GitHub](https://github.com/keerthanareddym07)

