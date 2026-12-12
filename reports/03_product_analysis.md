# Phase 3 - Product Analysis

## 1. Objective
Analyze the product catalog, category distribution, product characteristics, data quality and statistical outliers.

Dataset: olist_products_dataset.csv

Questions covered: Q31-Q45.

## 2. Dataset Inspection - Q31

- Total products: 32,951
- Original columns: 9
- Unique product IDs: 32,951
- Known product categories: 73
- Duplicate records: 0
- Duplicate product IDs: 0
- Each row represents one unique product.

### Missing Values

- Product category: 610
- Product name length: 610
- Product description length: 610
- Product photography quantity: 610
- Product weight: 2
- Product length: 2
- Product height: 2
- Product width: 2

Approximately 1.85 percent of products lack category and descriptive information.

### Data Cleaning

- Four products had invalid zero weights.
- Zero weights were replaced with NaN in the analytical dataset.
- Missing categories were retained using dropna=False.
- No original product records were removed.
- No negative numerical values were detected.
- Statistical outliers were flagged rather than deleted.

## 3. Product Category Distribution - Q32-Q36

### Top 10 Categories

1. Bed, table and bath: 3,029 products
2. Sports and leisure: 2,867 products
3. Furniture and decoration: 2,657 products
4. Health and beauty: 2,444 products
5. Housewares: 2,335 products
6. Automotive: 1,900 products
7. Computer accessories: 1,639 products
8. Toys: 1,411 products
9. Watches and gifts: 1,329 products
10. Telephony: 1,134 products

The five largest categories represent approximately 40.46 percent of the entire catalog.

### Categories with Limited Product Variety

- Music CDs and DVDs: 1 product
- Insurance and services: 2 products
- Gaming PCs: 3 products
- Home comfort 2: 5 products
- Children's fashion: 5 products
- Tablets, printing and imaging: 9 products

Six categories contain fewer than ten products.
Limited variety does not necessarily indicate insufficient customer demand.

## 4. Product Name Analysis - Q37

- Average name length: 48.48 characters
- Median name length: 51 characters
- Minimum name length: 5 characters
- Maximum name length: 76 characters

## 5. Product Description Analysis - Q38

- Average description length: 771.50 characters
- Median description length: 595 characters
- Minimum description length: 4 characters
- Maximum description length: 3,992 characters

Description lengths vary substantially between products.

## 6. Product Photography - Q39

- Average photographs per product: 2.19
- Median photographs per product: 1
- Minimum photographs: 1
- Maximum photographs: 20
- Missing photography information: 610 products

The median product contains only one photograph.
Additional photographs may improve product presentation, but their effect on sales requires further investigation.

## 7. Product Weight Analysis - Q40

- Average weight: approximately 2.28 kg
- Median weight: 0.70 kg
- Maximum weight: 40.425 kg
- Invalid zero weights: 4

The substantial difference between mean and median indicates a right-skewed weight distribution.

## 8. Product Dimensions and Volume - Q41

- Average length: 30.82 cm
- Average height: 16.94 cm
- Average width: 23.20 cm
- Median length: 25 cm
- Median height: 13 cm
- Median width: 20 cm

Rectangular bounding volume was calculated by multiplying product length, height and width.

## 9. Product Weight by Category - Q42

Heavy product categories include mattresses, office furniture, bedroom furniture, home appliances and other furniture categories.

Product weight should be evaluated relative to category characteristics rather than using identical expectations across all products.

## 10. Correlation Analysis - Q43

Product weight and calculated volume have a strong positive Pearson correlation of approximately 0.80.

Product name length, description length and photography quantity generally have weak linear relationships with physical product characteristics.

Correlation does not establish causation.

## 11. Statistical Outlier Detection - Q44

The interquartile range method was applied to eight numerical product characteristics.

### Outlier Counts

- Weight: 4,551
- Volume: 3,262
- Description length: 2,078
- Height: 1,892
- Length: 1,380
- Width: 912
- Photography quantity: 849
- Name length: 290

### Overall Outlier Results

- Products with at least one flagged outlier: 8,582
- Total individual flagged values: 15,214
- Percentage of products flagged: 26.04 percent

Outliers are not necessarily data errors.
Global IQR boundaries may incorrectly flag legitimate characteristics of furniture and other large products.

Category-specific outlier detection is recommended.
Missing measurements should be considered unassessed.

## 12. Business Recommendations - Q45

- Recover missing category and descriptive information.
- Introduce automatic weight and dimension validation.
- Improve product photography and descriptions.
- Apply category-specific IQR boundaries.
- Investigate customer demand before expanding smaller categories.
- Combine product and transaction datasets to evaluate commercial performance.

## 13. Analytical Methodology

- Pandas data inspection and validation
- Missing value analysis
- Boolean filtering
- Feature engineering
- Named aggregation
- Category-level statistical analysis
- Pearson correlation
- Interquartile range outlier detection
- Matplotlib and Seaborn visualization
- Reconciliation of original and aggregated totals

The analytical pipeline generated 74 category groups, including missing categories, and 39 aggregated columns.

## 14. Limitations

- Catalog size does not establish customer demand.
- Statistical outliers are not necessarily invalid records.
- Global outlier boundaries may be unsuitable for heterogeneous categories.
- Product descriptions are represented by their lengths rather than their actual textual content.
- Revenue, profitability and bestselling products cannot be determined from the product dataset alone.

## 15. Conclusion

The product catalog contains 32,951 unique products across 73 known categories.

The main opportunities involve data completeness, product information quality, physical measurement validation and category-specific analysis.

## Project Status

Phase 3 completed: 15 of 15 questions.
Overall cumulative progress: 45 of 200 questions.
