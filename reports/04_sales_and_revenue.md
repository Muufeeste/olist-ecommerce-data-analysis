# Phase 4 - Order Items and Sales Analysis

## 1. Objective

Analyze merchandise sales value, freight charges, product performance, purchasing behavior and seller concentration.

Dataset: olist_order_items_dataset.csv

Questions covered: Q46-Q60.

All monetary values are expressed in Brazilian reais - BRL.

## 2. Dataset Inspection - Q46

- Total rows: 112,650
- Original columns: 7
- Unique orders: 98,666
- Unique sellers: 3,095
- Missing values: 0
- Completely duplicated rows: 0
- Repeated order IDs beyond first occurrence: 13,984
- Duplicate composite item keys: 0
- Invalid prices: 0
- Negative freight values: 0

Each row represents an individual order item.

The combination of order_id and order_item_id uniquely identifies each item record.
Repeated order IDs are legitimate because orders may contain multiple items.

The shipping_limit_date column was converted to datetime.

## 3. Merchandise Sales Value - Q47

- Total recorded merchandise value: BRL 13,591,643.70
- Total recorded items: 112,650
- Unique orders containing items: 98,666

Merchandise value excludes freight charges.

## 4. Freight Charges - Q48

- Total merchandise value: BRL 13,591,643.70
- Total freight charges: BRL 2,251,909.54
- Combined merchandise and freight: BRL 15,843,553.24
- Freight share of combined value: 14.21 percent
- Merchandise share of combined value: 85.79 percent

These amounts represent recorded transaction values rather than confirmed company profit.

## 5. Product Selling Price Statistics - Q49

- Average selling price: BRL 120.65
- Median selling price: BRL 74.99
- Minimum selling price: BRL 0.85
- Maximum selling price: BRL 6,735.00
- Standard deviation: BRL 183.63
- First quartile: BRL 39.90
- Third quartile: BRL 134.90

## 6. Product Price Distribution - Q50

- Above 0 through 50 BRL: 39,317 items
- Above 50 through 100 BRL: 33,020 items
- Above 100 through 250 BRL: 30,788 items
- Above 250 through 500 BRL: 6,309 items
- Above 500 through 1,000 BRL: 2,372 items
- Above 1,000 BRL: 844 items

Approximately 64.21 percent of items cost 100 BRL or less.

Price skewness: 7.92.

IQR price outliers: 8,427.

The price distribution is strongly right-skewed, with a relatively small number of expensive products.

## 7. Bestselling Products - Q51

The bestselling product was aca2eb7d00ea1a7b8ebd4e68314663af.

- Units sold: 527
- Unique orders: 431
- Average selling price: BRL 71.36
- Merchandise value: BRL 37,608.90

Product rankings were generated using units sold, unique orders and merchandise value.

## 8. Lowest-Selling Products - Q52

- Products sold exactly once: 18,117
- Products sold exactly twice: 5,817
- Products sold fewer than five times: 28,119
- Products sold fewer than ten times: 31,032

These results indicate that many products have limited recorded sales activity.

Low sales frequency alone does not establish poor profitability or insufficient demand.

## 9. Highest-Value Products - Q53

The highest-value product was bb50f2e236e5eea0100680137654686c.

- Units sold: 195
- Unique orders: 187
- Average selling price: BRL 327.62
- Merchandise value: BRL 63,885.00

Five products appeared in both the top ten bestselling products and the top ten products by merchandise value.

Sales quantity and merchandise value measure different aspects of commercial performance.

## 10. Number of Items per Order - Q54

- Unique orders: 98,666
- Total items: 112,650
- Average items per order: 1.14
- Median items per order: 1
- Maximum items per order: 21
- Single-item orders: 88,863
- Two-item orders: 7,516
- Orders with three or more items: 2,287
- Single-item order percentage: 90.06 percent
- Multi-item order percentage: 9.94 percent

The high proportion of single-item orders suggests an opportunity to investigate cross-selling and product bundles.

## 11. Average Order Value - Q55

- Average merchandise value per order: BRL 137.75
- Median merchandise value per order: BRL 86.90
- Minimum merchandise value per order: BRL 0.85
- Maximum merchandise value per order: BRL 13,440.00
- Average freight per order: BRL 22.82
- Average combined order value: BRL 160.58
- Median combined order value: BRL 105.29
- Maximum combined order value: BRL 13,664.08
- Merchandise value standard deviation: BRL 210.65

Order-level values were calculated by grouping individual items using order_id.

## 12. Seller Performance - Q56

- Total active sellers in the dataset: 3,095
- Average merchandise value per seller: BRL 4,391.48
- Highest seller merchandise value: BRL 229,472.63
- Lowest seller merchandise value: BRL 3.50
- Maximum items sold by an individual seller: 2,033

Seller-level analysis included items sold, unique orders, unique products, merchandise value, freight charges and average item prices.

## 13. Seller Sales Concentration - Q57

- Top 1 seller: 1.69 percent
- Top 5 sellers: 7.61 percent
- Top 10 sellers: 13.15 percent
- Top 50 sellers: 32.89 percent
- Top 100 sellers: 45.06 percent
- Top 10 percent of sellers: 67.56 percent

The top 310 sellers account for approximately two-thirds of merchandise value.

This indicates substantial concentration, although dependency on any single seller is relatively limited.

## 14. Freight-to-Price Ratio - Q58

- Average freight per item: BRL 19.99
- Median freight per item: BRL 16.26
- Maximum freight per item: BRL 409.68
- Items with zero freight: 383
- Items with freight exceeding product price: 4,124
- Percentage with freight exceeding product price: 3.66 percent
- Mean individual freight ratio: 32.09 percent
- Median individual freight ratio: 23.14 percent
- Overall freight-to-merchandise ratio: 16.57 percent

Individual freight ratios and the ratio of total freight to total merchandise value are distinct metrics.

## 15. Price and Freight Correlation - Q59

Pearson correlation: 0.4142.

### Average Freight by Product Price Range

- Above 0 through 50 BRL: 14.77 BRL
- Above 50 through 100 BRL: 17.88 BRL
- Above 100 through 250 BRL: 23.75 BRL
- Above 250 through 500 BRL: 31.23 BRL
- Above 500 through 1,000 BRL: 43.06 BRL
- Above 1,000 BRL: 60.15 BRL

More expensive products tend to have higher absolute freight charges.

An extreme case involved a product costing 0.85 BRL with freight of 22.30 BRL, representing a freight ratio of 2,623.53 percent.

Weight, dimensions, geographical distance and shipping arrangements require further investigation.

Correlation does not establish causation.

## 16. Business Recommendations - Q60

### Increase Average Order Value

- Introduce product bundles and quantity discounts.
- Recommend complementary products during checkout.
- Test free shipping above a minimum order value where margins support it.

### Reduce Seller Concentration Risk

- Support smaller sellers.
- Attract new sellers.
- Diversify the seller base while retaining high-performing sellers.

### Improve Freight Performance

- Negotiate better shipping rates with logistics companies.
- Consolidate shipments where operationally feasible.
- Encourage multi-item purchases.
- Investigate products with disproportionately high freight charges.

Shipment consolidation may be difficult when products originate from different sellers or locations.

### Additional Data Requirements

- Products: categories, dimensions and weights.
- Customers: purchasing behavior.
- Payments: recorded payments and payment methods.
- Sellers: location and seller performance.
- Reviews: customer satisfaction.
- Orders: delivery performance and cancellations.
- Costs: product costs, commissions, taxes and operational expenses.
- Logistics: actual shipping costs and geographical distances.

Recommendations should be tested before implementation.

## 17. Analytical Methodology

- Dataset inspection and composite key validation
- Datetime conversion
- Descriptive statistics
- Price range classification using pd.cut
- Interquartile range outlier detection
- Product-level aggregation
- Order-level aggregation
- Seller-level aggregation
- Ranking comparisons
- Sales concentration analysis
- Freight ratio analysis
- Pearson correlation
- Matplotlib and Seaborn visualization

## 18. Limitations

- Recorded merchandise value does not represent company profit.
- Order completion status has not yet been incorporated.
- Product costs, refunds, taxes and commissions are unavailable.
- Freight charges do not necessarily represent actual logistics expenses.
- Product-level demand requires additional catalog and historical information.
- Observational analysis cannot establish causal relationships.

## 19. Conclusion

The dataset contains 112,650 order items with approximately 13.59 million BRL in recorded merchandise value.

The main commercial opportunities involve increasing average order value, improving freight efficiency and reducing seller concentration risk.

Further analysis using additional datasets is required to evaluate profitability and customer satisfaction.

## Project Status

Phase 4 completed: 15 of 15 questions.
Overall cumulative progress: 60 of 200 questions.
Next phase: Payment Analysis.
