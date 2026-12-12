# 

# \# Olist E-Commerce Data Analysis

# 

# \## Project Overview

# 

# An end-to-end data analysis project using the Brazilian Olist e-commerce dataset. The project investigates customer behavior, sales performance, geographical distribution, product characteristics, delivery efficiency, customer satisfaction, and predictive machine learning.

# 

# The analysis follows a simulated client-developer workflow, where 200 business questions are translated into independent analytical solutions and reusable data analysis pipelines.

# 

# \## Dataset

# 

# \- Approximately 100,000 orders

# \- 9 interconnected CSV datasets

# \- Source: \[Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

# 

# \## Technologies

# 

# \### Currently Used

# 

# \- Python

# \- Pandas

# \- NumPy

# \- Matplotlib

# \- Seaborn

# \- Jupyter Notebook

# \- Git and GitHub

# 

# \### Planned

# 

# \- SciPy

# \- Scikit-learn

# 

# \## Project Progress

# 

# | Phase | Status |

# |---|---|

# | Customer Analysis | Completed |

# | Orders Analysis | Completed |

# | Product Analysis | Completed |

# | Sales and Revenue | Completed |

# | Payment Analysis | In Progress |

# | Seller Performance | Pending |

# | Delivery and Logistics | Pending |

# | Customer Satisfaction | Pending |

# | Multi-Dataset Analysis | Pending |

# | Statistical Analysis | Pending |

# | Machine Learning | Pending |

# | Business Recommendations | Pending |

# 

# \## Current Findings

# 

# \### Phase 1 — Customer Analysis

# 

# \- 99,441 customer records.

# \- 96,096 unique customers.

# \- Customers across 27 Brazilian federative units.

# \- 4,310 distinct state-city combinations.

# \- 2,997 repeat customers.

# \- 3.12% observed repeat customer rate.

# \- São Paulo contains the largest unique customer base.

# \- Customer activity is geographically concentrated in several major states.

# 

# \### Phase 2 — Orders Analysis

# 

# \- 99,441 unique orders.

# \- 96,478 orders marked as delivered.

# \- Cancellation rate of 0.63%.

# \- Average order approval time of 10.42 hours.

# \- Median order approval time of 0.34 hours.

# \- Average delivery duration of 12.56 days.

# \- Median delivery duration of 10.22 days.

# \- 6,534 late deliveries.

# \- Late delivery rate of 6.77%.

# \- Average delay among late orders of 10.62 days.

# \- Maximum delivery delay of 188 days.

# \- November 2017 recorded the highest monthly order volume, with 7,544 orders.

# \- Monday recorded the highest order volume among weekdays.

# \- 16:00–16:59 was the busiest purchasing hour.

# \- Order volumes increased across all comparable months between 2017 and 2018.

# \- Available historical data is insufficient to establish reliable recurring seasonal patterns.

# 

# \### Phase 3 — Product Analysis

# 

# \- 32,951 unique products.

# \- 73 known product categories.

# \- No duplicated product records.

# \- 610 products lack category and descriptive information.

# \- Four invalid zero-weight records were identified.

# \- The five largest categories represent approximately 40.46% of the product catalog.

# \- Six categories contain fewer than ten products.

# \- Average product name length of 48.48 characters.

# \- Average product description length of 771.50 characters.

# \- Average photography quantity of 2.19 photographs per product.

# \- Median photography quantity of one photograph per product.

# \- Average product weight of approximately 2.28 kg.

# \- Median product weight of 0.70 kg.

# \- Weight and volume have a Pearson correlation of 0.80.

# \- 8,582 products contain potential statistical outliers.

# \- Approximately 26.04% of products contain at least one flagged outlier.

# 

# Statistical outliers are not necessarily data errors. Category-specific validation is recommended.

# 

# \### Phase 4 — Sales and Revenue Analysis

# 

# \- 112,650 recorded order items.

# \- 98,666 unique orders containing items.

# \- 3,095 sellers.

# \- No completely duplicated records.

# \- No duplicated composite order-item identifiers.

# \- Total merchandise value: BRL 13,591,643.70.

# \- Total freight charges: BRL 2,251,909.54.

# \- Combined merchandise and freight value: BRL 15,843,553.24.

# \- Average item selling price: BRL 120.65.

# \- Median item selling price: BRL 74.99.

# \- Average merchandise value per order: BRL 137.75.

# \- Average combined order value: approximately BRL 160.58.

# \- Average number of items per order: 1.14.

# \- 90.06% of orders contain only one item.

# \- The top 10% of sellers generate 67.56% of merchandise value.

# \- The largest individual seller accounts for 1.69% of merchandise value.

# \- 4,124 items have freight charges exceeding their product prices.

# \- Average freight charge per item: BRL 19.99.

# \- Overall freight-to-merchandise ratio of 16.57%.

# \- Price and freight have a Pearson correlation of 0.4142.

# 

# Recorded merchandise values have not yet been filtered by order completion status and do not represent confirmed company revenue or profitability.

# 

# \## Analytical Techniques

# 

# | Technique | Application |

# |---|---|

# | Exploratory Data Analysis | Understanding dataset characteristics |

# | Data Validation | Identifying invalid and inconsistent records |

# | Missing Value Analysis | Investigating incomplete information |

# | Duplicate Detection | Identifying repeated records |

# | Composite Key Validation | Establishing unique record identifiers |

# | Data Cleaning | Preparing reliable analytical datasets |

# | Boolean Filtering | Selecting records based on conditions |

# | Feature Engineering | Creating calculated analytical features |

# | Named Aggregation | Calculating multiple business metrics |

# | Reusable Aggregation Dictionaries | Reusing analytical configurations |

# | Time-Series Analysis | Investigating purchasing patterns |

# | Growth Rate Analysis | Measuring changes over time |

# | Pivot Tables | Comparing multidimensional data |

# | Descriptive Statistics | Understanding numerical distributions |

# | Ranking Analysis | Identifying leading products and sellers |

# | Concentration Analysis | Measuring seller dependency |

# | Pearson Correlation | Investigating linear relationships |

# | IQR Outlier Detection | Identifying unusual numerical values |

# | Data Visualization | Communicating analytical findings |

# | Business KPI Analysis | Measuring operational performance |

# 

# \## Reports

# 

# \- \[Phase 1 — Customer Analysis](reports/01\_customer\_analysis.md)

# \- \[Phase 2 — Orders Analysis](reports/02\_orders\_analysis.md)

# \- \[Phase 3 — Product Analysis](reports/03\_product\_analysis.md)

# \- \[Phase 4 — Sales and Revenue Analysis](reports/04\_sales\_and\_revenue.md)

# 

# \## Notebooks

# 

# \- \[Phase 1 — Customer Analysis Notebook](notebooks/01\_customer\_analysis.ipynb)

# \- \[Phase 2 — Orders Analysis Notebook](notebooks/02\_orders\_analysis.ipynb)

# \- \[Phase 3 — Product Analysis Notebook](notebooks/03\_product\_analysis.ipynb)

# \- \[Phase 4 — Order Items and Sales Analysis Notebook](notebooks/04\_order\_items\_analysis.ipynb)

# 

# \## Business Opportunities Identified

# 

# | Business Area | Potential Improvement |

# |---|---|

# | Customer Retention | Encourage repeat purchases |

# | Order Approval | Reduce approval delays |

# | Delivery Efficiency | Reduce delivery duration |

# | Delivery Punctuality | Reduce late deliveries |

# | Product Information | Recover missing catalog information |

# | Product Presentation | Improve photography and descriptions |

# | Data Quality | Introduce category-specific validation |

# | Average Order Value | Introduce bundles and cross-selling |

# | Seller Concentration | Support seller diversification |

# | Freight Efficiency | Investigate disproportionate shipping charges |

# 

# These opportunities require further investigation and validation before implementation.

# 

# \## Project Status

# 

# | Metric | Progress |

# |---|---|

# | Total Planned Phases | 12 |

# | Completed Phases | 4 |

# | Remaining Phases | 8 |

# | Total Business Questions | 200 |

# | Completed Questions | 60 |

# | Remaining Questions | 140 |

# | Completed Notebooks | 4 |

# | Completed Reports | 4 |

# | Overall Progress | 30% |

# | Current Phase | Payment Analysis |

# 

# \## Objectives

# 

# \- Develop independent data analysis skills.

# \- Translate business requirements into analytical pipelines.

# \- Investigate and validate real-world data.

# \- Build efficient and reusable analytical solutions.

# \- Communicate findings through technical documentation.

# \- Integrate multiple interconnected datasets.

# \- Develop reproducible statistical and machine learning solutions.

# \- Generate evidence-based business recommendations.

# 

# \## Limitations

# 

# \- Some historical periods have incomplete data coverage.

# \- Individual datasets provide limited perspectives on business performance.

# \- Correlation does not establish causation.

# \- Statistical outliers are not necessarily invalid records.

# \- Merchandise value does not represent company profit.

# \- Product costs, operational expenses and other profitability information are unavailable.

# \- Customer satisfaction and commercial relationships require further multi-dataset analysis.

# \- Business recommendations require additional validation before implementation.

# 

# \## Development Status

# 

# This project is actively under development.

# 

# Additional notebooks, reports, statistical analyses and machine learning models will be added as subsequent phases are completed.

# 

# \*\*Current progress: 60 of 200 business questions completed (30%).\*\*



