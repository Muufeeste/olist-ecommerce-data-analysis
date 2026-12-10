# Phase 1 — Customer Analysis

## 1. Objective

Analyze the customer dataset to understand the size of the customer base, geographical distribution, order frequency, repeat customer behavior, and potential markets for further business investigation.

## 2. Dataset overview

- Dataset: `olist_customers_dataset.csv`
- Source: [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
- Dimensions: 99,441 rows × 5 columns

| Column | Description |
|---|---|
| `customer_id` | Order-associated customer identifier |
| `customer_unique_id` | Identifier used to recognize a customer across orders |
| `customer_zip_code_prefix` | Postal code prefix |
| `customer_city` | Recorded customer city name |
| `customer_state` | Recorded customer state or federal district code |

Initial inspection using `df.info()` indicated no missing values. This does not establish that the dataset is free of duplicates or other quality issues.

## 3. Methodology

The analysis uses pandas for data inspection, grouping, distinct-value counting, named aggregation, sorting, Boolean filtering and vectorized calculations. Individual customers are identified using `customer_unique_id`, rather than counting every customer record as a separate person. Order frequency is estimated from order-associated customer records; order completion status is not considered in this phase.

## 4. Business questions and results

### Q01–Q04 — Customer base and geographical coverage

| Question | Result |
|---|---:|
| Q01 — Total customer records | 99,441 |
| Q02 — Unique customers | 96,096 |
| Q03 — Represented states and federal district | 27 |
| Q04 — Distinct city names | 4,119 |
| Additional finding — Distinct state-city combinations | 4,310 |

The difference of 3,345 between records and unique customers represents additional records, not the number of repeat customers. The difference between city names and state-city combinations indicates that city names alone are not unique geographical identifiers.

### Q05 — Top 10 states by unique customers

| Rank | State | Unique customers |
|---:|---|---:|
| 1 | SP | 40,302 |
| 2 | RJ | 12,384 |
| 3 | MG | 11,259 |
| 4 | RS | 5,277 |
| 5 | PR | 4,882 |
| 6 | SC | 3,534 |
| 7 | BA | 3,277 |
| 8 | DF | 2,075 |
| 9 | ES | 1,964 |
| 10 | GO | 1,952 |

São Paulo has the largest observed unique customer base.

### Q06 — Top 10 city names by unique customers

| Rank | City | Unique customers |
|---:|---|---:|
| 1 | sao paulo | 14,984 |
| 2 | rio de janeiro | 6,620 |
| 3 | belo horizonte | 2,672 |
| 4 | brasilia | 2,069 |
| 5 | curitiba | 1,465 |
| 6 | campinas | 1,398 |
| 7 | porto alegre | 1,326 |
| 8 | salvador | 1,209 |
| 9 | guarulhos | 1,153 |
| 10 | sao bernardo do campo | 908 |

Each of these ten city names was associated with one state in the submitted aggregation.

### Q07 — City names with the fewest unique customers

Ten examples sharing the minimum count of one unique customer: agua doce, wagner, vitorinos, adhemar de barros, acucena, dona emma, dom macedo costa, dom cavati, dois riachos and doce grande.

A total of **1,176 out of 4,119 distinct city names (28.55%)** have exactly one unique customer. This describes observed customer coverage, not underlying market demand.

### Q08 — Percentage of nationwide unique customers represented in each state

The denominator is 96,096 nationwide unique customers. The following table summarizes the ten leading states from the 27-state analysis.

| State | Unique customers | Percentage |
|---|---:|---:|
| SP | 40,302 | 41.94% |
| RJ | 12,384 | 12.89% |
| MG | 11,259 | 11.72% |
| RS | 5,277 | 5.49% |
| PR | 4,882 | 5.08% |
| SC | 3,534 | 3.68% |
| BA | 3,277 | 3.41% |
| DF | 2,075 | 2.16% |
| ES | 1,964 | 2.04% |
| GO | 1,952 | 2.03% |

State-level percentages may sum to more than 100% because some customers appear in multiple states.

### Q09 — Number of represented cities per state

| State | Distinct cities |
|---|---:|
| MG | 745 |
| SP | 629 |
| RS | 379 |
| PR | 364 |
| BA | 353 |
| SC | 240 |
| GO | 178 |
| CE | 161 |
| PE | 152 |
| RJ | 149 |

Minas Gerais has the widest geographical coverage by number of represented cities. The table shows the ten highest counts.

### Q10 — Average unique customers per represented city

Unique customers were counted within each state-city combination, then the city-level counts were averaged by state. This is a two-stage aggregation rather than a simple division of state-level unique customers by city count.

| State / district | Average customers per city |
|---|---:|
| DF | 346.00 |
| RJ | 83.19 |
| SP | 64.14 |
| AM | 28.60 |
| RR | 22.50 |
| ES | 20.68 |
| MG | 15.13 |
| SC | 14.73 |
| RS | 13.93 |
| PR | 13.43 |

DF has the highest average, but this metric does not establish the largest market or the highest profitability. The table shows the ten highest averages.

### Q11 — Repeat customer percentage

| Metric | Result |
|---|---:|
| Total unique customers | 96,096 |
| Customers with more than one order-associated record | 2,997 |
| Observed repeat customer percentage | 3.12% |

The percentage is calculated as 2,997 / 96,096 × 100. This is an observed repeat-order measure, not a time-adjusted retention rate.

### Q12 — Top 10 customers by order frequency

| Rank | Order-associated records |
|---:|---:|
| 1 | 17 |
| 2 | 9 |
| 3 | 7 |
| 4 | 7 |
| 5 | 7 |
| 6 | 6 |
| 7 | 6 |
| 8 | 6 |
| 9 | 6 |
| 10 | 6 |

The selected ten customers account for 77 records. The maximum is 17. Customer identifiers are omitted from this summary; customers tied at six records may extend beyond the displayed ten.

### Q13 — Customer distribution by order frequency

| Order frequency | Customers | Percentage |
|---|---:|---:|
| Exactly one | 93,099 | 96.88% |
| Exactly two | 2,745 | 2.86% |
| Three or more | 252 | 0.26% |
| **Total** | **96,096** | **100%** |

Validation: 93,099 + 2,745 + 252 = 96,096; 2,745 + 252 = 2,997, matching Q02 and Q11.

### Q14 — Customers associated with multiple locations

| Metric | Customers | Percentage of all unique customers |
|---|---:|---:|
| Multiple distinct city names | 122 | 0.1270% |
| Multiple distinct states | 39 | 0.0406% |

These groups can overlap. City names alone can undercount distinct locations where identical names exist in different states. The city count should be rechecked using state-city pairs for geographical precision.

### Q15 — Potential expansion markets

| Candidate state | Supporting evidence | Reason to investigate |
|---|---|---|
| SP (São Paulo) | 40,302 unique customers; 41.94% of nationwide customers; São Paulo city has 14,984 | Largest existing customer base |
| RJ (Rio de Janeiro) | 12,384 unique customers; 83.19 average per represented city; Rio de Janeiro city has 6,620 | Substantial customer base and high average concentration |
| MG (Minas Gerais) | 11,259 unique customers; 745 represented cities; Belo Horizonte has 2,672 | Broad geographical reach and an established major city market |

DF is an additional candidate for investigation because it has the highest average customer count per represented city (346.00).

These recommendations identify markets to investigate, not proven profitable locations. Revenue, customer spending, freight costs, operating costs, competition and market size should be evaluated before making expansion decisions.

## 5. Key findings

- The dataset contains 96,096 unique customers across 27 state or federal district codes.
- São Paulo leads in unique customer volume, while Minas Gerais leads in represented city count.
- DF has the highest average unique customer count per represented city.
- Approximately 28.55% of distinct city names have only one observed customer.
- Only 3.12% of customers have multiple order-associated records during the observed period.
- 252 customers have three or more order-associated records, but their geographical distribution has not yet been established.

## 6. Limitations and next steps

- Missing-value inspection alone is insufficient to establish data quality; identifier and duplicate validation remain necessary.
- City-name-based calculations can combine geographically distinct places.
- Customers can appear in more than one city or state, making geographical totals non-additive.
- Order counts include order-associated records regardless of status. Completed purchases and retention over comparable observation periods require the orders dataset.
- Customer counts cannot establish revenue, profitability or market demand.
- This report summarizes the submitted results; full state tables for Q08–Q10 and the customer identifiers for Q12 are not reproduced here. They should be available in the accompanying notebook.

Next phase: investigate order status, purchase timestamps, monthly trends, cancellations, and delivery performance using `olist_orders_dataset.csv`.

**Phase status:** Customer analysis completed (15/15 planned questions), with the limitations above documented.
