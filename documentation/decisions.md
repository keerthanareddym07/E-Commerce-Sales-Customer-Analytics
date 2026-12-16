\#decision log



\- customer\_id changes with every order, so it can't count real people. Customers will be counted using customer\_unique\_id (96,096 unique people vs 99,441 orders).



\- Loaded all 9 Olist tables into MySQL (database olist\_ecommerce). Eight row counts matched the CSV files immediately.

\- order\_reviews: LOAD DATA loaded 99,223 of 99,224 rows with no warning about a skipped row. The file uses Windows \\r\\n line endings, so I changed LINES TERMINATED BY to '\\r\\n', but the count stayed the same. I found the missing review by comparing review\_id/order\_id keys between the CSV and the table, and inserted it manually. Row count is now 99,224.



\- product\_category\_translation: 70 of 71 English category names had a hidden \\r at the end (the CSV uses Windows line endings). Removed it with REPLACE(..., '\\r', ''). Verified: count of affected names is now 0.



\- Orphan checks: all six returned 0 (no orders without customers, no items without order/product/seller, no payments or reviews without an order). Foreign keys are consistent even though they were disabled during load.



\- 775 orders have no rows in order\_items (603 unavailable, 164 canceled, 5 created, 2 invoiced, 1 shipped). They cannot produce revenue. Sales and order counts use order\_items, so these orders are excluded. Orders with status canceled or unavailable are also excluded from sales even if they have items.



\- Delivery dates vs status: 8 orders have status delivered but no delivery date; 6 orders are canceled but have a delivery date. All other missing delivery dates are on orders that were not delivered (expected). Delivery-time and late-delivery analysis will use only delivered orders with a delivery date. Dates are not filled in.



\- Categories: 610 products have no category name, and 2 categories (pc\_gamer, portateis\_cozinha\_e\_preparadores\_de\_alimentos) have no English translation. They are kept. In vw\_sales the category is COALESCE(English name, Portuguese name, 'unknown'), so no sales rows are lost. Category charts should mention that 'unknown' exists.



\- Prices: min 0.85, max 6,735.00, average 120.65, no zero or negative prices. Reviewed the 10 highest prices by category: all plausible for their category (computers, appliances, art, instruments, watches). No outliers removed; the housewares item at 6,735 is the least obvious but cannot be verified (no product names in the data).



\- Date coverage: orders run from 2016-09 to 2018-10. 2016 has only 3 months with data (4, 324, 1 orders; November missing). Sep 2018 (16 orders) and Oct 2018 (4) are incomplete. Trend and growth statements use only 2017-01 to 2018-08. Year-over-year comparisons use Jan-Aug of both years. Nov 2017 is the peak month (7,544 orders); the cause is not in the data.



\- geolocation: 1,000,163 rows, of which 280,009 repeat an existing ZIP prefix + latitude + longitude combination. The table is not used in the analysis (location comes from customer\_state), so it is left unchanged. If it is ever used, it must be reduced to one row per ZIP prefix before joining.



\- Revenue reconciliation: sum of item prices = 13,591,643.70; price + freight = 15,843,553.24; payments total = 16,008,872.12. They do not match: freight explains most of the gap, and payments are about 1% higher than price + freight (cause not confirmed; possibly instalment interest and payments on orders without items). Revenue is defined as the sum of item prices, excluding freight and excluding canceled/unavailable orders.



\- Basic KPIs (from vw\_sales): 98,199 valid orders out of 99,441 total (1,242 excluded: 775 without items + 467 canceled/unavailable with items). 94,983 real customers (customer\_unique\_id). Total revenue 13,494,400.74 BRL.



\- Order value KPIs (vw\_sales): average order value 137.42 BRL (checked: 13,494,400.74 / 98,199 = 137.42). 112,101 units sold in 98,199 valid orders = 1.14 items per order, so most orders contain a single item.



\- Order status mix (orders table, 99,441 orders): delivered 96,478 (97.02%), shipped 1,107, canceled 625, unavailable 609, invoiced 314, processing 301, created 5, approved 2. Canceled + unavailable = 1.24% of orders and are excluded from sales. Orders still in progress (about 1.7%) are included in revenue because the customer placed a real order; this is a deliberate rule.



\- Yearly revenue (vw\_sales): 2016 = 44,726.06 (3 months, 293 orders), 2017 = 6,108,492.27 (12 months, 44,375 orders), 2018 = 7,341,182.41 (9 months listed, but Sep 2018 has only 1 order, so 8 usable months). Sum = 13,494,400.74, matching total revenue. Whole-year totals are not comparable because the years cover different months, so growth is measured on Jan-Aug of 2017 vs 2018.



\- Top revenue months (vw\_sales): 2017-11 = 1,003,862.14; 2018-04 = 993,592.98; 2018-05 = 992,871.75. The three are within about 1% of each other, so revenue plateaued around 1M BRL per month in 2018. The cause of the Nov 2017 peak is not in the data.



\- Month-over-month growth (Q13): meaningful only for 2017-02 to 2018-08. 2016-10, 2016-12, 2017-01 and 2018-09 are excluded because one of the two months has 1-2 orders. Note: LAG compares with the previous row, and Nov 2016 has no row, so Dec 2016 is compared with Oct 2016. 2017 shows strong growth with a peak in Nov 2017 (+52% vs Oct, then -26% in Dec); 2018 is roughly flat at 850k-990k BRL per month.



\- Revenue by customer state (vw\_sales): SP 38.27% (5,163,867.22 BRL), RJ 13.43%, MG 11.66%, RS 5.50%, PR 5.02%. Top 3 states = 63.36% of revenue, top 5 = 73.88%. Revenue is concentrated in a few states; the reason is not in the data.



\- Average order value by state (states with at least 100 orders): highest PB 216.34 (531 orders), AL 195.41, RO 187.12; lowest PR 135.87, ES 135.55, SP 125.57 (41,125 orders). SP is below the overall average of 137.42. Small states have higher averages but also far fewer orders, so their averages are less stable. The reason is not in the data.



\- Freight as % of revenue by state (states with at least 100 orders): highest MA 26.32%, RO 24.75%, AM 24.51%; lowest DF 16.76%, MS 16.38%, SP 13.83%. Small, remote states pay proportionally more for delivery; SP pays the least. Distance and carrier costs are not in the data, so the cause is not confirmed.



\- Payment methods (order\_payments, includes freight and canceled orders): credit card 78.34% of payment value (76,505 orders), boleto 17.92% (19,784), voucher 2.37%, debit card 1.36%, not\_defined 3 orders with value 0. Order counts per method sum to 101,686 because some orders are paid with more than one method. Payment total 16,008,872.12 matches Check 10.



\- One-time vs repeat customers (vw\_customer\_summary, 94,983 people): one-time 92,096 (96.96%) = 12,743,932.31 BRL (94.44% of revenue); repeat 2,887 (3.04%) = 750,468.43 BRL (5.56%). Average spend per repeat customer is about 260 BRL vs about 138 BRL for one-time customers. Repeat purchasing is very low; the observation window ends in 2018, so the true repeat rate may be higher.



\- Orders per customer (vw\_customer\_summary): 1 order = 92,096 people; 2 = 2,651; 3 = 188; 4 = 29; 5 = 9; 6 = 5; 7 = 3; 9 = 1; 16 = 1. Customers sum to 94,983 and orders sum to 98,199, matching earlier totals. About 92% of repeat customers ordered exactly twice. The maximum is 16 orders for one person (possibly a reseller; not confirmed).



\- Customer concentration (Q25, quintiles by total spend, 94,983 customers): top 20% = 56.67% of revenue (about 403 BRL per customer), next 20% = 19.72%, middle 20% = 12.47%, next 20% = 7.54%, bottom 20% = 3.61% (about 26 BRL per customer). The 80/20 rule does not hold: top 40% = 76.39%. Because 97% of customers ordered once, spend differences reflect order size, not loyalty.



\- Customer spend (vw\_customer\_summary): average 142.07 BRL, median 89.89 BRL. The average is about 58% above the median because a few large spenders pull it up, so the median is used to describe a typical customer. 9 of the top 10 customers placed one order; the top customer spent 13,440 BRL in one order (more than the highest single item price of 6,735, so it contains several items).



\- Customer segments (Q24, three equal groups by total spend, 31,661 customers each): High 128.90-13,440.00 BRL = 70.83% of revenue (avg about 302 BRL); Medium 58.90-128.89 = 20.97% (avg about 89); Low 0.85-58.90 = 8.19% (avg about 35). Cut-offs are rank-based, not business-defined. Overall: 1.034 orders and 142.07 BRL per customer. Segments mostly reflect order size because 97% of customers ordered once.



\- Categories (vw\_sales): top 3 by revenue are health\_beauty 9.31% (1,255,695.13 BRL), watches\_gifts 8.88%, bed\_bath\_table 7.68% = 25.87% together; top 10 = 62.38%. Revenue is spread across many categories. bed\_bath\_table leads in units (11,097) but has a lower average price (about 93 BRL) than watches\_gifts (about 201 BRL). Weakest categories with at least 50 units: dvds\_blu\_ray 4,559.49, books\_imported 4,639.85, cine\_photo 6,933.46. Low revenue does not prove a bad category; there is no cost data to judge margin.



\- Review score by category (Q36, reviews averaged per order first, categories with at least 100 reviewed orders): lowest are office\_furniture 3.62 (1,262 orders), fashion\_male\_clothing 3.73 (110), audio 3.84 (346). Scores reflect the whole order (delivery, seller), not only the product. Overall average score still to be compared.



\- Delivery (delivered orders with a delivery date, 96,470): average 12.5 days from purchase to delivery; 7,826 orders (8.11%) arrived after the estimated date. Average review score is 4.29 for on-time orders (88,163) and 2.57 for late orders (7,661). Overall score distribution (99,224 reviews): 1 star 11.51%, 2 stars 3.18%, 3 stars 8.24%, 4 stars 19.29%, 5 stars 57.78%; average about 4.09. Late delivery is strongly associated with low scores, but the data cannot prove it causes them.



\- Delivery time by state (delivered orders with a delivery date, states with at least 100 orders): slowest AM 26.4 days (145 orders), AL 24.5, PA 23.7; fastest MG 11.9, PR 11.9, SP 8.7 (40,494 orders). Overall average is 12.5 days. AM is also among the highest-freight states. Distance and seller location are not analysed, so the cause is not confirmed.



\- Cross-check, freight vs delivery time: the three highest-freight states rank among the slowest for delivery: AM 1st slowest, MA 4th, RO 10th. Higher freight and slower delivery tend to go together in remote states; distance is not measured, so the cause is not confirmed.



\- Top 3 categories by year (vw\_sales): 2017 = bed\_bath\_table 497,971; watches\_gifts 486,519; health\_beauty 481,143. 2018 (Jan-Aug only) = health\_beauty 770,003; watches\_gifts 708,306; bed\_bath\_table 537,514. Same three categories lead both years; health\_beauty rose from 3rd to 1st. 2018 covers 8 months, so totals are not directly comparable.



\- Sellers: top 3 sellers = 1.70%, 1.65%, 1.48% of revenue (4.83% together). Revenue is spread across many sellers (no seller dependence). Revenue per order varies a lot between top sellers (about 111 to 622 BRL).



**- Python (Google Colab, because Smart App Control blocks pandas on the laptop): loaded all 9 CSV files with pandas. Rows and columns match the MySQL tables exactly, including order\_reviews = 99,224 rows (confirms the file count after the manual insert).**



**- Python uniqueness check matches SQL Check 1 exactly: orders 99,441/99,441; customer\_id 99,441/99,441; customer\_unique\_id 99,441/96,096 (3,345 repeated); order\_reviews order\_id 99,224/98,673 (551); order\_payments order\_id 103,886/99,440 (4,446). Date columns load as text (object) in pandas and are converted to datetime before time analysis.**



**- Missing values in Python (matches SQL): orders missing 2,965 delivered dates, 1,783 carrier dates, 160 approved dates (expected for undelivered orders, left empty). products: 610 missing category and descriptive fields (category becomes 'unknown'), 2 missing weight/size (not used). order\_reviews: 88.34% have no comment title and 58.70% no comment text (optional fields, not an error); review\_score has no missing values.**



**- Duplicates in Python (exact duplicate rows across all columns): only geolocation has any (261,831 of 1,000,163 rows). No duplicates in customers, order\_items, order\_payments, order\_reviews, orders, products, sellers or the translation table, so no sale or payment is double-counted. The SQL geolocation check gave 280,009 because it compared only ZIP prefix + latitude + longitude; the Python check compares all 5 columns. Geolocation is not used in the analysis.**



**- Python clean sales table: date columns converted to datetime; valid orders exclude canceled and unavailable (same rule as SQL). Joined items + orders + customers + products + category translation gives 112,101 rows, identical to vw\_sales in MySQL (549 of 112,650 items excluded). Join row-count check passed. Order status counts match SQL Q7.**



**- Python headline KPIs match SQL exactly: revenue 13,494,400.74 BRL, 98,199 valid orders, 94,983 customers, average order value 137.42, 112,101 units, and 32,729 products sold (SQL Q3 confirmed).**



**- Python monthly revenue and growth match SQL Q13 exactly (Nov 2017 = +52.06%, Dec 2016 = -99.98%). Monthly revenue chart: climbs through 2017, peaks Nov 2017 (about 1.0M BRL), plateaus at about 850k-990k in 2018. The drops at both ends (2016-09/12 and 2018-09) are incomplete months, not real declines; charts and growth statements use only 2017-01 to 2018-08.**



**- Charts show only complete months (2017-01 to 2018-08) so incomplete months do not look like declines. Line chart y-axis does not start at zero; bar charts must.**



**- Python category revenue matches SQL Q30/Q31 exactly: top 3 = health\_beauty 1,255,695.13 (9.31%), watches\_gifts 1,198,185.21 (8.88%), bed\_bath\_table 1,035,964.06 (7.68%); weakest with at least 50 units = dvds\_blu\_ray 4,559.49 (62 units). Bar charts start at zero.**



**- Python customer analysis matches SQL exactly: one-time 92,096 (96.96% of customers, 94.44% of revenue), repeat 2,887 (3.04%, 5.56%); orders per customer identical to Q23 (max 16); revenue by customer quintile 56.67 / 19.72 / 12.47 / 7.54 / 3.61 % (80/20 rule does not hold).**



**- Python regional and delivery checks: revenue and orders by state match SQL Q16 exactly (SP 5,163,867.22 / 41,125 orders / 38.27%). Late share 8.11% and review scores (on time 4.29 for 88,163 orders; late 2.57 for 7,661) match SQL Q38/Q39. Average delivery time differs by definition: 12.5 days in SQL (DATEDIFF counts calendar dates) vs 12.1 in Python (.dt.days drops partial days). Reports state which definition is used.**



**- Outliers (Python boxplots): item price quartiles 39.90 / 74.99 / 134.90, mean 120.65, max 6,735.00; the upper whisker is at about 277. Many items lie above it, and the top-priced items were reviewed in SQL and are plausible for their categories, so no price outliers are removed. Delivery times reach about 210 days; they cannot be verified, are kept, and delivery time is reported with the median because outliers pull the average up.**



**- Power BI loaded from MySQL (localhost, olist\_ecommerce, Import mode): vw\_sales and vw\_customer\_summary only. Row counts checked in Power BI: vw\_sales 112,101 and vw\_customer\_summary 94,983, matching SQL and Python.**



**- Power BI model: renamed tables to fact\_sales (from vw\_sales) and dim\_customer (from vw\_customer\_summary). Created dim\_date with DAX CALENDAR (2016-01-01 to 2018-12-31, 1,096 days) with Year, Month Number, Month Name and Year-Month columns, marked as date table, Month Name sorted by Month Number.**



**- Power BI measures created: Total Revenue = SUM(price), Total Orders = DISTINCTCOUNT(order\_id), Total Customers = DISTINCTCOUNT(customer\_unique\_id). Verified in a table with full precision: 13,494,400.74 BRL, 98,199 orders, 94,983 customers, matching SQL and Python.**



**- Power BI KPI measures verified against SQL: Average Order Value = DIVIDE(Total Revenue, Total Orders) = 137.42; Units Sold = COUNTROWS(fact\_sales) = 112,101; Items per Order = 1.14. KPIs are cross-checked in SQL, Python and Power BI.**



**- Power BI growth measures: Revenue Previous Month = CALCULATE(Total Revenue, DATEADD(dim\_date\[Date], -1, MONTH)); MoM Growth % = DIVIDE(Total Revenue - Revenue Previous Month, Revenue Previous Month). 2017-11 matches SQL Q13 exactly (1,003,862.14 vs 660,179.62 = +52.06%). 2016-12 is blank in Power BI because DATEADD compares with the previous calendar month (Nov 2016, no sales); SQL LAG compared with the previous row (Oct 2016). Growth is only reported for 2017-01 to 2018-08.**



**- Power BI line chart: Year-Month axis must be sorted by Year-Month ascending (it defaults to sorting by revenue, which reorders months and falsely shows a decline). Chart filtered to 2017-01 to 2018-08 (complete months only).**



**- Power BI top 10 categories by revenue (Top N filter on category, sorted descending): health\_beauty 1,255,695.13, watches\_gifts 1,198,185.21, bed\_bath\_table 1,035,964.06. Matches SQL Q30 and Python.**



**- Power BI top states by revenue: SP 5,163,867.22, RJ 1,811,623.42, MG 1,573,508.20, matching SQL Q16 and Python.**



**- Power BI Year slicer (dim\_date\[Year]) tested against SQL Q9: 2017 = 6,108,492.27 and 44,375 orders; 2018 = 7,341,182.41 and 53,531 orders. Both match exactly.**



**- Dashboard slicer test: with Year filtered to 2016-2017, Power BI shows revenue 6.15M, 45K orders and average order value 137.75, which equal the SQL sums (44,726.06 + 6,108,492.27 = 6,153,218.33; 293 + 44,375 = 44,668 orders). Top category for 2017 (bed\_bath\_table) matches SQL Q42. The slicer must be reset to the full range before saving.**



**- Dashboard page 1 (Executive Overview) complete: title, 4 KPI cards (revenue, customers, orders, average order value; verified against SQL), monthly revenue line chart (Jan 2017 to Aug 2018, sorted by month), top 10 categories and top 10 states bar charts (axes start at zero), Year slicer and a footnote explaining the definitions.**



**- Power BI file ecommerce\_dashboard.pbix (about 15.3 MB) was committed by accident (commit 2b91d49) because git add . picked it up. Stopped tracking it with git rm --cached and added powerbi/\*.pbix to .gitignore. History holds one copy; the dataset license is to be checked before deciding whether to remove it.**



**- Dashboard page 2, Revenue by year chart matches SQL Q9 (2016 = 44,726.06; 2017 = 6,108,492.27; 2018 = 7,341,182.41). Years are not comparable because they cover different months (2016: 3 months of thin data; 2018: Jan to Aug), so the chart carries a note.**



**- Growth chart on the Sales Performance page: the date table also contains months with no sales, which produce meaningless -100% bars (2016-11 and 2018-10, next to months with 44,507 and 145 BRL). Those months and the other thin months (2016-09, 2016-10, 2016-12, 2017-01, 2018-09) are filtered out, leaving 19 months (2017-02 to 2018-08). Largest growth is 2017-02 (about +104%, from a very small base).**



**- Sales Performance page: Revenue by year chart (with a note that the years cover different months) and month-over-month growth chart (19 months, 2017-02 to 2018-08) are complete and match SQL Q9 and Q13.**



**- Revenue by weekday (vw\_sales, valid orders): Monday is highest (15,978 orders, 2,209,954.95 BRL, about 16.4% of revenue); Saturday is lowest (10,763 orders, 1,496,661.79 BRL, about 11.1%). Monday revenue is about 48% above Saturday. Weekdays outperform weekends. Totals sum to 98,199 orders and 13,494,400.74 BRL. The data shows when orders were placed, not why.**



**- Sales Performance page complete: revenue by year (with a note), month-over-month growth, revenue by weekday. Year slicer is synced with the Executive Overview page and must be reset to 2016-2018 before saving.**



**- Power BI customer measures from dim\_customer: Repeat Customers 2,887, One-time Customers 92,096, Repeat Customer % 3.04% (match SQL Q22). They do not react to the Year slicer, because the relationship dim\_date -> fact\_sales (single direction) does not filter dim\_customer, so they describe each customer's total orders over the whole period.**



**- Customer Insights page: customers by number of orders (Power BI) matches SQL Q23: 1 order = 92,096, 2 = 2,651, 3 = 188. The chart shows that almost all customers bought once (96.96%), so growth depends on acquiring new customers. Customer measures from dim\_customer do not react to the Year slicer (one-directional relationship).**



**- Power BI Spend Segment (calculated column on dim\_customer, cut-offs 128.90 and 58.90): High 9,558,724.43 (70.83% of revenue), Medium 2,834,583.98, Low 1,101,092.33; total 13,494,400.74. Matches SQL Q24 for High; Medium/Low differ by exactly 4,476.40 (about 76 customers who spent exactly 58.90 are classed as Medium in Power BI and partly as Low in SQL's NTILE). Note: the first attempt failed because it was created as a measure instead of a column.**



**- Product Analysis page: the lowest-revenue view is a table (category, Units Sold, Total Revenue) with a visual-level filter Units Sold >= 50, sorted ascending. Measures can only be used as visual-level filters, not page-level filters, and the Bottom 10 filter combined with the units filter returned an empty chart.**



**- Product Analysis, lowest-revenue categories with at least 50 units sold (table): dvds\_blu\_ray 4,559.49 (62 units), books\_imported 4,639.85 (60), cine\_photo 6,933.46 (72), tablets\_printing\_image 7,528.41, christmas\_supplies 8,787.83. Matches SQL Q31. Low revenue does not prove a bad category: there is no cost/margin data, and price and volume both affect revenue.**



**- Product Analysis: lowest-revenue table now uses the measure Revenue (50+ units) = IF(Units Sold >= 50, Total Revenue) with a Bottom 10 filter, so the 50-unit rule is applied before the ranking. It shows the same ten categories as SQL Q31 (revenue total 102,858.90, 1,337 units). The earlier approach (Bottom 10 plus a separate Units Sold filter) returned an empty result.**



**- Scatter chart (units sold vs average price): bed\_bath\_table has the most units (11,097, average price about 93 BRL); computers has the highest average price (1,098.34 BRL, few units). Categories reach their revenue in different ways (volume vs price), which the revenue ranking does not show. No cost data, so no conclusion about profit.**



**- Delivery by state (delivered orders with a delivery date, states with at least 100 orders): promised vs actual days and late share. AM promised 45.9, actual 26.4, 4.14% late (145 orders); AL 33.2 / 24.5 / 23.93% (397); PA 37.8 / 23.7 / 12.37% (946); MG 25.2 / 11.9 / 5.61%; PR 25.3 / 11.9 / 5.00%; SP 19.8 / 8.7 / 5.89% (40,494). Overall late share 8.11%. Slow is not the same as late: remote states are promised long windows. AL and PA stand out for late orders. Recommendation 1 rewritten to target AL and PA.**

