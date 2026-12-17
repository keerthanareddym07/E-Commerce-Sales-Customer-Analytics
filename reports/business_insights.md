# Business Insights Report (template: fill with YOUR results)

**Status: draft, filled from my own SQL, Python and Power BI results.**

Dataset: Olist Brazilian E-Commerce (2016 to 2018). Revenue means product price, excluding freight. No profit analysis is possible because the dataset has no cost data.

Revenue = item prices, freight excluded; canceled/unavailable orders removed.

## 1\. Headline numbers

Source: `sql/01\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\_basic\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\\_analysis.sql` Q1 to Q6 (checked against the notebook and Power BI cards).

* Valid orders: 98,199
* Real customers (unique people): 94,983
* Total revenue (BRL): 13,494,400.74
* Average order value (BRL): 137.42
* Items per order: 1.14



## 2\. Sales trend

Source: SQL Q8, Q9, Q13; Python monthly table; Power BI Sales Performance page.

\- Shape of monthly revenue: Revenue climbed through 2017, from 120,098.27 BRL in Jan 2017 to 660,179.62 BRL in Oct 2017, peaked in Nov 2017 at 1,003,862.14 BRL (+52.06% vs Oct), fell 26.07% in Dec 2017, and then stayed in a band of about 838k to 994k BRL a month from Jan to Aug 2018.

\- Peak months: Nov 2017 (1,003,862.14 BRL), then Apr 2018 (993,592.98) and May 2018 (992,871.75), all within about 1% of each other. The cause of the Nov 2017 peak is not in the data.

\- Months excluded from growth statements: 2016-09, 2016-10, 2016-12, 2017-01 and 2018-09 have very few orders (1 to 787), so their growth percentages are meaningless; November 2016 and October 2018 have no sales at all. Growth uses only Feb 2017 to Aug 2018.

\- Year-over-year, using the same months (Jan to Aug): 2018 had 7,341,037.41 BRL from 53,530 orders against 3,080,850.81 BRL from 22,562 orders in 2017, about +138% revenue and +137% orders. Growth came from order volume, not larger orders, and it starts from a small 2017 base.



## 3\. Where sales come from

Source: SQL Q16 to Q19; Power BI Executive Overview page.

\- Top 3 states and their share of revenue: SP 38.27% (5,163,867.22 BRL, 41,125 orders), RJ 13.43% (1,811,623.42 BRL) and MG 11.66% (1,573,508.20 BRL), together 63.36% of revenue. The top five states bring 73.88%.

\- Order value by state (states with at least 100 orders): SP has the lowest average order value (125.57 BRL, against 137.42 overall), while small states are higher (PB 216.34 BRL with 531 orders). Small states have fewer orders, so their averages are less stable.

\- States where freight is a large share of revenue: MA 26.32%, RO 24.75% and AM 24.51% (against 13.83% in SP and 16.38% to 16.76% in MS and DF), so remote states pay proportionally more for delivery. The data has no distance information, so the cause is not confirmed.

\- Payment method mix: credit card 78.34% of payment value (76,505 orders), boleto 17.92% (19,784), voucher 2.37% (3,866) and debit card 1.36% (1,528). Caution: this comes from the payments table, which includes freight and canceled orders, so it describes payment habits and is not the same as revenue. Orders paid with more than one method are counted under each method.





## 4\. Customers

Source: SQL Q20 to Q29; Python customer analysis; Power BI Customer Insights page.

\- Share of one-time customers and the revenue they bring: 92,096 of 94,983 customers (96.96%) ordered once, bringing 12,743,932.31 BRL (94.44% of revenue).

\- Share of repeat customers: 2,887 customers (3.04%) ordered at least twice and bring 750,468.43 BRL (5.56% of revenue). About 92% of them ordered exactly twice (2,651 customers); only 236 ordered three or more times, and the maximum is 16 orders for one person.

\- Revenue concentration (customers ranked by total spend, split into five equal groups): the top 20% of customers bring 56.67% of revenue (about 403 BRL each), the next 20% bring 19.72%, and the bottom 20% bring 3.61% (about 26 BRL each). The 80/20 rule does not hold (the top 40% bring 76.39%).

\- Typical spend per customer: the average is 142.07 BRL but the median is 89.89 BRL, because a few large orders pull the average up. The median describes a typical customer better.

\- Spend segments (three equal groups): High (128.90 BRL and above) brings 70.83% of revenue, Medium 20.97% and Low 8.19%. Because 97% of customers ordered once, a high spend usually means one large order, not a loyal customer.



## 5\. Products

Source: SQL Q30, Q31, Q36, Q37, Q41; Power BI Product Analysis page.

\- Top 5 categories and their share of revenue: health\_beauty 9.31% (1,255,695.13 BRL), watches\_gifts 8.88% (1,198,185.21 BRL), bed\_bath\_table 7.68% (1,035,964.06 BRL), sports\_leisure 7.26% and computers\_accessories 6.70%, together 39.83%. Revenue is spread across many categories: the top 10 bring 62.38%.

\- Volume versus price: bed\_bath\_table sells the most units (11,097, about 93 BRL each) but ranks third in revenue; computers has the highest average price (1,098.34 BRL) with few units.

\- Categories with meaningful volume but low revenue (at least 50 units sold): dvds\_blu\_ray 4,559.49 BRL (62 units), books\_imported 4,639.85 BRL (60) and cine\_photo 6,933.46 BRL (72). Low revenue does not prove a bad category: there is no cost or margin data.

\- Seller concentration: the top 3 sellers bring 1.70%, 1.65% and 1.48% of revenue (4.83% together), so revenue does not depend on a few sellers.

\- Categories with the lowest review scores (at least 100 reviewed orders, overall average about 4.09): office\_furniture 3.62 (1,262 orders), fashion\_male\_clothing 3.73 (110) and audio 3.84 (346). Review scores describe the whole order, not only the product.



## 6\. Delivery and satisfaction

Source: SQL Q38 to Q41, plus the delivery-by-state query (promised vs actual days); Python delivery analysis.

\- Average delivery time and the share of late deliveries: Among 96,470 delivered orders with a delivery date, the average delivery takes 12.5 days (SQL date difference; Python gives 12.1 because it drops partial days). 7,826 orders (8.11%) arrived after the estimated date.

\- Average review score on time vs late: on-time orders score 4.29 (88,163 reviewed orders) and late orders score 2.57 (7,661). The overall average is about 4.09, and 11.51% of all reviews are 1 star.

\- Slowest states (actual days): AM 26.4 (145 delivered orders), AL 24.5 (397) and PA 23.7 (946), against 8.7 in SP (40,494). Slow is not the same as late: AM is promised 45.9 days and only 4.14% of its orders are late, while AL (promised 33.2 days) has 23.93% late orders and PA (promised 37.8 days) has 12.37%, against 8.11% overall. AL and PA are slow and often late.

\- Remember: this is an association, not proof that late delivery causes low scores. The data has no information on why orders were late (carrier, seller or distance), and small states such as AM have few orders, so their averages are less stable.





## 7\. Recommendations

Write each as: **Finding → Action → How to measure it.** Only use findings from sections 1 to 6.



1. \### Recommendation 1: Reduce late deliveries where they are concentrated



\- Finding: Late deliveries are strongly linked to low review scores, but lateness is not simply a remote-state problem. Remote         states are slow yet are promised long windows, so they are rarely late, apart from a few states where                           many orders miss the promised date.

* Evidence: 8.11% of delivered orders (7,826 of 96,470) arrived after the estimated date. Late orders scored 2.57 on average against 4.29 for on-time orders (SQL Q38, Q39). AM is the slowest state (26.4 days actual) but is promised 45.9 days and only 4.14% of its 145 orders were late. AL (23.93% late, 397 orders) and PA (12.37% late, 946 orders) are well above the overall rate. SP is promised 19.8 days, delivers in 8.7, and has 5.89% late orders.
* Action: Find out why orders are late in AL and PA (for example which sellers or routes are involved) before changing delivery estimates. Estimates look generous in most states.
* Metric: Share of late deliveries in AL and PA (23.93% and 12.37% today) and the average review score of late orders (2.57 today).
* Caveat: This is an association, not proof that lateness causes low scores. The data has no information on why orders were late (carrier, seller, distance). AM has only 145 delivered orders, so its figures are less stable. Averages hide the spread of delivery times.



2. \### Recommendation 2: Reduce dependence on a few states
* Finding: Revenue is concentrated in a small number of states, and the remote states pay more for delivery.
* Evidence: Three states bring 63.36% of revenue: SP 38.27% (5,163,867.22 BRL), RJ 13.43% and MG 11.66%. The top five states bring 73.88% (SQL Q16; Power BI Executive Overview). Freight is 13.83% of revenue in SP, against 24% to 26% in MA, RO and AM (SQL Q18). Those remote states are also among the slowest to receive orders (AM 26.4 days, against 8.7 in SP; SQL Q40).
* Action: Protect service quality in the three big states, since a problem there would hit most of the revenue. In parallel, test ways to make buying easier in the remote states, such as clearer delivery estimates or a lower shipping cost for first orders.
* Metric: Share of revenue from outside the top three states (36.64% today), and the freight share of revenue in remote states.
* Caveat: The data cannot say why SP leads. It may simply be the largest market, but there is no population or market-size data here. It also has no cost, marketing or competitor information, so we can't say whether growing the small states would pay off. Small states have few orders (for example AM has 145 delivered orders), so their averages are less stable.
* 
3. \### Recommendation 3: Look after the leading categories and check the low-rated ones



\- Finding: Revenue is spread across many categories, the same three categories lead in both years, and a few sizeable categories have lower review scores than the rest.

* Evidence: The top 3 categories bring 25.87% of revenue (health\_beauty 9.31%, watches\_gifts 8.88%, bed\_bath\_table 7.68%) and the top 10 bring 62.38% (SQL Q30). The same three lead in 2017 and in Jan-Aug 2018, although health\_beauty moved from third to first (SQL Q42). bed\_bath\_table sells the most units (11,097) at about 93 BRL each, while computers has the highest average price (1,098.34 BRL) (Power BI scatter chart). Three categories score clearly below the overall average review score of about 4.09: office\_furniture 3.62 (1,262 reviewed orders), fashion\_male\_clothing 3.73 (110) and audio 3.84 (346) (SQL Q36, Q41).
* Action: Keep the three leading categories well stocked and well served, since together they bring about a quarter of revenue, and find out why office\_furniture, fashion\_male\_clothing and audio score lower (for example whether they have more late deliveries) before changing anything.
* Metric: Revenue share of the top categories, and the average review score of office\_furniture, fashion\_male\_clothing and audio.

\- Caveat: The data has no cost or margin information, so we cannot say which categories are the most profitable. Low revenue          does not mean a bad category. Review scores describe the whole order (delivery, seller), not only the product,                    and fashion\_male\_clothing has only 110 reviewed orders, so its score is less reliable.



\### Recommendation 4: Test ways to get first-time buyers to place a second order



\- Finding: Almost all customers bought only once, and most of the few who came back stopped after a second order.

\- Evidence: 92,096 of 94,983 customers (96.96%) placed a single order. The 2,887 repeat customers (3.04%) bring 5.56% of revenue (750,468.43 BRL), and about 92% of them ordered exactly twice (2,651 customers; only 236 ordered three or more times) (SQL Q22, Q23; Power BI Customer Insights page). Each repeat customer spent about 260 BRL on average, against about 138 BRL for each one-time customer.

\- Action: Test a follow-up message or offer after a customer's first delivered order, aimed at getting a second order, and compare the customers who receive it with those who do not.

\- Metric: Repeat customer % (3.04% today), and the share of first-time buyers who place a second order.

\- Caveat: The data ends in 2018, so some one-time buyers may have returned later. The data has no marketing, price or reason-for-purchase information, so we do not know why customers do not return, and this is an idea to test, not a proven result. The repeat customers are a small group, so their averages are less reliable.



## 8\. Limitations

\## 8. Limitations



\- \*\*No cost or margin data.\*\* The dataset has no product cost, so profit cannot be analyzed. All figures are revenue (item prices, freight excluded). Low revenue does not prove a weak category.

\- \*\*No product names.\*\* Products are identified only by ID and category, and 610 products have no category (shown as "unknown").

\- \*\*Uneven time coverage.\*\* 2016 has only 3 thin months (293 orders), and Sep 2018 has 1 valid order because the dataset ends there. Growth figures use only Feb 2017 to Aug 2018, and year totals are not comparable (2016 is partial, 2018 covers Jan to Aug).

\- \*\*Limited repeat purchasing.\*\* 96.96% of customers ordered once. The data ends in 2018, so some one-time buyers may have returned later, and retention analysis is limited.

\- \*\*Revenue definition choices.\*\* Revenue excludes freight and canceled or unavailable orders. Orders still in progress (about 1.7%) are included. Payment totals are about 1% above item price plus freight, and the cause is not confirmed.

\- \*\*Reviews describe the whole order, not only the product.\*\* 768 orders have no review, some orders have several, and one review row had to be added by hand after the load skipped it (cause not found). Review links to delivery are associations, not proof of cause.

\- \*\*Delivery analysis.\*\* Eight delivered orders have no delivery date and were excluded. The data has no carrier, seller-location or distance information, so the reasons for late or slow delivery are unknown. Average delivery days differ slightly between SQL (12.5) and Python (12.1) because of how days are counted.

\- \*\*Small states.\*\* States with few orders (for example AM with 145 delivered orders) have less stable averages.

\- \*\*Segments are simple.\*\* Customer spend segments use rank or fixed cut-offs, not business-defined thresholds, and Power BI and SQL differ slightly at the boundary (4,476.40 BRL between Medium and Low). Because most customers ordered once, "High" mostly means one large order.

\- \*\*Old public sample.\*\* The data covers 2016 to 2018, is in Brazilian reais, includes Brazil-specific payment types (boleto), and is a sample, not complete company data.

