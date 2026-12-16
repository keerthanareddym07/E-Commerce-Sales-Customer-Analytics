# Business Insights Report (template: fill with YOUR results)

**Status: draft, filled from my own SQL, Python and Power BI results.**

Dataset: Olist Brazilian E-Commerce (2016 to 2018). Revenue means product price, excluding freight. No profit analysis is possible because the dataset has no cost data.

Revenue = item prices, freight excluded; canceled/unavailable orders removed.

## 1\. Headline numbers

Source: `sql/01\\\\\\\_basic\\\\\\\_analysis.sql` Q1 to Q6 (checked against the notebook and Power BI cards).

* Valid orders: 98,199
* Real customers (unique people): 94,983
* Total revenue (BRL): 13,494,400.74
* Average order value (BRL): 137.42
* Items per order: 1.14



## 2\. Sales trend

Source: Q8 to Q15.

* Shape of monthly revenue and when it grew or fell: \[ ... ]
* Peak month(s) and a possible reason (only if the data supports it): \[ ... ]
* Months excluded from growth statements because they are incomplete: \[ ... ]
* Year-over-year comparison, where both periods exist: \[ ... ]

## 3\. Where sales come from

Source: Q16 to Q19.

* Top 3 states and their share of revenue: \[ ... ]
* States where freight is a large share of revenue: \[ ... ]
* Payment method mix: \[ ... ]

## 4\. Customers

Source: Q20 to Q29.

* Share of one-time customers and the share of revenue they bring: \[ ... ]
* Share of repeat customers: \[ ... ]
* Revenue concentration (top 20% of customers produce \[ ... ]% of revenue): \[ ... ]
* Average days to a second order, if available: \[ ... ]

## 5\. Products

Source: Q30 to Q37.

* Top 5 categories and their share of revenue: \[ ... ]
* Categories with meaningful volume but low revenue: \[ ... ]
* Seller concentration: \[ ... ]
* Categories with the lowest review scores: \[ ... ]

## 6\. Delivery and satisfaction

Source: Q38 to Q41.

* Average delivery time and the share of late deliveries: \[ ... ]
* Average review score on time vs late: \[ ... ]
* Slowest states: \[ ... ]
* Remember: this is an association, not proof that late delivery causes low scores.

## 7\. Recommendations

Write each as: **Finding → Action → How to measure it.** Only use findings from sections 1 to 6.



1. \### Recommendation 1: Improve delivery reliability

- Finding: Late deliveries are strongly linked to low review scores, and remote states wait much longer for their orders.
- Evidence: 8.11% of delivered orders (7,826 of 96,470) arrived after the estimated date. Orders delivered late scored 2.57 on average, against 4.29 for on-time orders (SQL Q38, Q39). Average delivery takes 12.5 days overall. The slowest state is AM (26.4 days, only 145 orders) and the fastest is SP (8.7 days, 40,494 orders) (SQL Q40).
- Action: Test more realistic delivery estimates for slow, remote states (AM, AL, PA), and look into which sellers or routes cause most of the late orders.
- Metric: Share of late deliveries (8.11% today), and the average review score of late orders (2.57 today).
- Caveat: This is an association, not proof that late delivery causes low scores. The data has no information on why orders were late (carrier, seller or distance), and AM has few orders, so its average is less stable.
2. \[ finding ] → \[ action ] → \[ metric to watch ]
3. \[ finding ] → \[ action ] → \[ metric to watch ]

## 8\. Limitations

* No cost data, so no profit.
* No product names.
* Limited repeat purchasing in the data, which limits retention analysis.
* Incomplete first and last months.
* Data is from 2016 to 2018 and may not reflect today's market.
* Public sample, not complete company data.

