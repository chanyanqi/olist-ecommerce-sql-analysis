# Olist E-Commerce SQL Analysis

## Project Overview
The project analyses Brazilian e-commerce transaction data from Olist to investigate business performance, revenue growth, delivery efficiency, customer satisfaction and retention. 

The analysis uses SQL to transform raw transactional data into actionable business insights and recommendations.

## Business Objectives
- Evaluate monthly revenue growth and average order value.
- Identify top-performing product categories and products.
- Investigate the relationship between delivery delays and customer sastisfaction.
- Evaluate seller performance.
- Measure customer retention and repeat purchasing behaviour.
  
## Dataset
Source: [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
The dataset contains approximately 100,000 orders placed
between September 2016 and October 2018 across Brazilian
online marketplaces.

## Dataset Structure 
| Table | Row Count | Description |
|---|---:|---|
| customers | 99,441 | Customer information |
| orders | 99,441 | Order details and status |
| order_items | 112,650 | Individual products purchased |
| order_payments | 103,886 | Payment transactions |
| order_reviews | 99,224 | Customer reviews |
| products | 32,951 | Product information |
| sellers | 3,095 | Seller information |
| geolocation | 1,000,163 | Geographic coordinates |
| product_category_name_translation | 71 | English category translations |

## Tools and Technologies
- SQL
- SQLite
- Datagrip
- Github

## Data Validation and Exploration 

### 1. Row Count Validation 
All nine CSV files were imported into SQLite. Row counts were verified against the original datasets to identify potential missing or duplicated records. 

Result: All nine tables matched their expected row counts.

### 2. Order Date Range
The dataset covers purchases from September 2016 to October 2018. Since the first and last months may contain incomplete data, comparing them with complete months may lead to misleading conclusions about business growth. Hence, partial data coverage will be factored in when analysing monthly growth trends. 

### 3. Customer Identification 
The customers table contains two customer identifiers that serve different purposes. 
| Identifier | Distinct Count | Purpose |
|---|---:|---|
| customer_id | 99,441 | Order-specific customer identifier |
| customer_unique_id | 96,096 | Persistent customer identifier |

The difference between the two identifiers indicates that some customers have placed multiple orders. Therefore, customer_unique_id will be used to calculate customer retention and repeat purchase analysis as customer_id would incorrectly classify returning customers as new customers. 



## Exploratory Data Analysis

## Revenue and Growth Analysis

## Delivery and Customer Satisfaction

## Customer Retention and Cohort Analysis

## Key Findings

## Business Recommendations

## Limitations

## How to Reproduce

