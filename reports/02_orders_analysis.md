

\# Phase 2 — Orders Analysis



\## 1. Objective



Analyze order activity, purchasing behavior, seasonal patterns,

approval times, delivery performance and operational problems.



This phase covers business questions Q16–Q30.



\## 2. Dataset Overview — Q16



\- Dataset: olist\_orders\_dataset.csv

\- Total rows: 99,441

\- Total columns: 8

\- Unique order IDs: 99,441

\- Duplicate order IDs: 0

\- Each row represents one individual order.



\### Missing Values



| Column | Missing Values | Percentage |

|---|---:|---:|

| order\_approved\_at | 160 | 0.16% |

| order\_delivered\_carrier\_date | 1,783 | 1.79% |

| order\_delivered\_customer\_date | 2,965 | 2.98% |



Missing timestamps do not necessarily indicate corrupted data.

Some orders have not completed the relevant operational stages.



All five timestamp columns were converted to datetime

for temporal analysis.



\## 3. Order Status Distribution — Q17



| Order Status | Total Orders |

|---|---:|

| Delivered | 96,478 |

| Shipped | 1,107 |

| Canceled | 625 |

| Unavailable | 609 |

| Invoiced | 314 |

| Processing | 301 |

| Created | 5 |

| Approved | 2 |

| \*\*Total\*\* | \*\*99,441\*\* |



\## 4. Cancellation Rate — Q18



\- Total orders: 99,441

\- Canceled orders: 625

\- Cancellation rate: 0.63%



The recorded cancellation rate is relatively low in absolute

percentage terms, although further investigation is required

to understand cancellation causes.



\## 5. Annual Order Volume — Q19



| Year | Total Orders |

|---|---:|

| 2018 | 54,011 |

| 2017 | 45,101 |

| 2016 | 329 |



2018 recorded the highest number of orders.

However, the years have unequal data coverage.



\## 6. Monthly Order Volume — Q20



| Month | Total Orders |

|---|---:|

| November 2017 | 7,544 |

| January 2018 | 7,269 |

| March 2018 | 7,211 |

| April 2018 | 6,939 |

| May 2018 | 6,873 |

| February 2018 | 6,728 |

| August 2018 | 6,512 |

| July 2018 | 6,292 |

| June 2018 | 6,167 |

| December 2017 | 5,673 |



November 2017 recorded the highest monthly order volume.



\## 7. Weekday Analysis — Q21



| Weekday | Orders |

|---|---:|

| Monday | 16,196 |

| Tuesday | 15,963 |

| Wednesday | 15,552 |

| Thursday | 14,761 |

| Friday | 14,122 |

| Sunday | 11,960 |

| Saturday | 10,887 |



Monday was the busiest weekday.

Saturday recorded the lowest number of orders.



\## 8. Hourly Purchasing Patterns — Q22



\- Busiest hour: 16:00–16:59

\- Orders during busiest hour: 6,675

\- Least busy hour: 05:00–05:59

\- Orders during least busy hour: 188



These findings can support operational resource planning.



\## 9. Average Daily Order Volume — Q23



| Metric | Result |

|---|---:|

| Total orders | 99,441 |

| Calendar days | 774 |

| Days with recorded orders | 634 |

| Days without recorded orders | 140 |

| Average orders per active day | 156.85 |

| Average orders per calendar day | 128.48 |



Calendar-day calculations include days without recorded orders.



\## 10. Monthly Growth Rate — Q24



Monthly order counts were calculated using resample().

Month-over-month growth was calculated using pct\_change().



| Metric | Result |

|---|---|

| Highest monthly growth | January 2017 |

| Growth percentage | 79,900% |

| Largest monthly decline | November 2016 |

| Decline percentage | -100% |



Undefined growth rates resulting from division by zero

were represented as NaN.



Extreme growth percentages should be interpreted carefully

because some early months contain very few orders.



\## 11. Seasonal Purchasing Patterns — Q25



| Month | 2017 Orders | 2018 Orders |

|---|---:|---:|

| January | 800 | 7,269 |

| February | 1,780 | 6,728 |

| March | 2,682 | 7,211 |

| April | 2,404 | 6,939 |

| May | 3,700 | 6,873 |

| June | 3,245 | 6,167 |

| July | 4,026 | 6,292 |

| August | 4,331 | 6,512 |



2018 performed better across all comparable months.



January and August are potential periods for further

investigation. May performed relatively well in both years.



Beginning-of-year purchases and school-related demand

are possible explanations, but these hypotheses require

additional evidence.



The available data primarily demonstrates business growth

rather than a confirmed recurring seasonal pattern.



Additional historical data would improve the reliability

of future forecasting models.



\## 12. Order Approval Performance — Q26



| Metric | Result |

|---|---:|

| Valid approval records | 99,281 |

| Average approval time | 10.42 hours |

| Median approval time | 0.34 hours |

| Maximum approval time | 4,509.18 hours |

| Minimum approval time | 0 hours |



The substantial difference between the mean and median

suggests that unusually long approval durations affect

the overall average.



\## 13. Delivery Performance — Q27



| Metric | Result |

|---|---:|

| Valid delivered orders | 96,470 |

| Average delivery duration | 12.56 days |

| Median delivery duration | 10.22 days |

| Maximum delivery duration | 209.63 days |

| Minimum delivery duration | 0.53 days |



Delivery duration was calculated from the purchase

timestamp to the actual customer delivery timestamp.



\## 14. Late Delivery Analysis — Q28



| Metric | Result |

|---|---:|

| Valid delivered orders | 96,470 |

| On-time or early deliveries | 89,936 |

| Late deliveries | 6,534 |

| Late delivery percentage | 6.77% |

| Average delay among late orders | 10.62 days |

| Maximum delay | 188 days |



\### Annual Late Delivery Rates



| Year | Late Delivery Rate |

|---|---:|

| 2016 | 1.12% |

| 2017 | 5.65% |

| 2018 | 7.73% |



The late delivery rate increased between 2017 and 2018.

Further investigation is required to identify the causes.



\## 15. Longest Delivery Delay — Q29



| Metric | Result |

|---|---|

| Order ID | 1b3190b2dfa9d789e1f14c05b647a14a |

| Purchase date | 2018-02-23 |

| Estimated delivery date | 2018-03-15 |

| Actual delivery date | 2018-09-19 |

| Total delivery duration | 208.35 days |

| Delay beyond estimated date | 188 days |



This exceptional case requires further investigation.



\## 16. Business Recommendations — Q30



\### Improve Order Approval Performance



The average approval time is 10.42 hours.



Investigate payment verification processes and unusually

long approval durations. Automate eligible approval

processes where possible.



\### Reduce Delivery Duration



The average delivery duration is 12.56 days.



Investigate seller preparation times, transportation

performance and geographical delivery bottlenecks.



\### Reduce Late Deliveries



A total of 6,534 orders arrived late, representing

6.77% of eligible delivered orders.



Improve shipment monitoring, investigate poorly performing

delivery routes and improve estimated delivery dates.



Reducing approval times and delivery delays may improve

customer satisfaction, repeat purchases and business growth.



These potential relationships should be investigated

using customer reviews and purchasing behavior.



\## 17. Analytical Methodology



The analysis used:



\- Pandas

\- NumPy

\- Matplotlib

\- Seaborn

\- Datetime processing

\- Time-series aggregation

\- Percentage growth calculations

\- Pivot tables

\- Boolean filtering

\- Feature engineering

\- Statistical aggregation

\- Data visualization



A reusable aggregation dictionary containing 25 metrics

was implemented to calculate overall, yearly and monthly

operational performance.



\## 18. Limitations



\- Some years and months have incomplete data coverage.

\- Missing timestamps may represent incomplete order stages.

\- Extreme durations require additional investigation.

\- Seasonal patterns cannot be reliably established

&#x20; from the available historical coverage.

\- Customer satisfaction and profitability cannot be

&#x20; determined using the orders dataset alone.

\- Operational causes require investigation across

&#x20; additional datasets.



\## 19. Conclusion



The analysis identified increasing order volume alongside

operational concerns involving approval times, delivery

duration and delivery punctuality.



Improving operational efficiency may contribute to better

customer experiences and business performance.



\## Project Status



Phase 2: Completed.



Overall progress: 30 of 200 business questions completed.



Next phase: Product Analysis.



