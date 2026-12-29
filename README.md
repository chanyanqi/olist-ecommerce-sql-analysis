# Olist E-Commerce SQL Analysis

## 1. Project Overview
The project analyses Brazilian e-commerce transaction data from Olist to investigate business performance, revenue growth, delivery efficiency, customer satisfaction and retention. 

The analysis uses SQL to transform raw transactional data into actionable business insights and recommendations.

## 2. Business Objectives
- Evaluate monthly revenue growth and average order value.
- Identify top-performing product categories and products.
- Investigate the relationship between delivery delays and customer sastisfaction.
- Evaluate seller performance.
- Measure customer retention and repeat purchasing behaviour.
  
## 3. Dataset
Source: [Brazilian E-Commerce Public Dataset by Olist](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)
The dataset contains approximately 100,000 orders placed
between September 2016 and October 2018 across Brazilian
online marketplaces.

### 3.1 Dataset Structure 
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

## 4. Tools and Technologies
- SQL
- SQLite
- Datagrip
- Github

## 5. Data Validation and Exploration 

### 5.1 Row Count Validation 
All nine CSV files were imported into SQLite. Row counts were verified against the original datasets to identify potential missing or duplicated records. 

**Observation**: All nine tables matched their expected row counts.

### 5.2 Order Date Range
The dataset covers purchases from September 2016 to October 2018. Since the first and last months may contain incomplete data, comparing them with complete months may lead to misleading conclusions about business growth. Hence, partial data coverage will be factored in when analysing monthly growth trends. 

### 5.3 Customer Identification 
The customers table contains two customer identifiers that serve different purposes. 
| Identifier | Distinct Count | Purpose |
|---|---:|---|
| customer_id | 99,441 | Order-specific customer identifier |
| customer_unique_id | 96,096 | Persistent customer identifier |

The difference between the two identifiers indicates that some customers have placed multiple orders. Therefore, customer_unique_id will be used to calculate customer retention and repeat purchase analysis as customer_id would incorrectly classify returning customers as new customers. 

### 5.4 Missing Customer and Order Identifiers

- Key identifiers in the orders and customers tables were checked for missing values to ensure reliable table joins and customer-level analysis. 

**Observation**: There are no missing values identified in both orders and customers tables. 

### 5.5 Missing Timestamp Analysis
| Timestamp | Missing Values|
|---|---:|
|Order approval date | 160 |
|Carrier handover date | 1,783 |
|Customer delivery date | 2,965 |
|Estimated delivery date | 0 |

**Observations:**
- Customer delivery rates recorded the highest proportion of missing values
- Missing timestamps increased at later stages of order fulfilment process.
- All 99,441 orders contained an estimated delivery date.

**Interpretation:**
- Missing timestamps may reflect orders that were cancelled, unavailable or still in transit when the dataset was collected. 
- Further investigation by order status is required to distinguish between expected missing values from potential data quality issues. 

### 5.6 Order Status and Delivery Date Consistency 
Delivery timestamps were cross-checked against order statuses to distinguish expected missing values from potential data quality anomalies. 

| Order status | Total orders | Missing delivery dates | Assessment |
|---|---:|---:|---:|
|Delivered|96,478|8|Unexpected|
|Shipped|1,107|1,107|Expected|
|Cancelled|625|619|Unexpected, 6 have delivery dates|
|Unavailable|609|609|Expected|
|Invoiced|314|314|Expected|
|Processing|301|301|Expected|
|Created|5|5|Expected|
|Approved|2|2|Expected|

**Observations:**
- Missing delivery dates across the remaining order statuses were consistent with their respective stages of fulfilment.
- However, there were **two** inconsistencies identified: 
  1. 8 delivered orders had missing delivery timestamps.
  2. 6 cancellled orders had recorded delivery timestamps.

**Interpretation:**
- All 14 anomalous records were flagged for further investigation and retained in the raw dataset.
- Delivery performance calculations will include only orders marked as delivered with valid delivery timestamps.
- Cancelled orders will remain included in order status and cancellation rate analysis.

**Further Investigation of Delivered Orders**
Of the eight delivered orders with missing customer delivery timestamps:
- All eight had recorded payment approval timestamps.
- Seven had recorded carrier handover timestamps.
- One lacked both carrier handover and customer delivery timestamps.

The presence of carrier handover records suggests that seven orders progressed through the shipping stage despite the final delivery timestamps being missing. 

The remaining order presents a greater inconsistency, as neither shipping nor delivery timestamps were recorded despite its delivered status. 

All eight records will be retained in the raw dataset but excluded from the delivery duration and lateness calculations. 

**Further Investigation of Cancelled Orders**
Of the 625 cancelled orders, six recorded customer delivery timestamps. 
- All six orders had recorded payment approvals.
- All six followed the expected chronological sequence of purchase, approval and recorded customer delivery.
- Five of the six orders were purchased between 3 and 9 October 2016.
- Five orders were recorded earlier than estimated.
- One order was recorded as delivered 12 days late.

The findings suggest that delivery delays were unlikely to be a common explanation for these cancellations. 

The concentration of anomalies during the early period of the dataset could point to potential data recording issue. 

Other possible explanations include post-delivery cancellations, returns or incorrect status updates. However, the absence of cancellation timestamps and reason prevents the confirmation of such reasons. 

Hence, the records will be retained in the raw dataset and included in cancellation rate calculations but excluded from delivery performance analysis. 
   
### 5.7 Duplicate Order ID Analysis 

The order table was checked for duplicate order IDs to verify the uniqueness of individual transactions. 

All
### 5.8 Referential Integrity Checks

## Exploratory Data Analysis

## Revenue and Growth Analysis

## Delivery and Customer Satisfaction

## Customer Retention and Cohort Analysis

## Key Findings

## Business Recommendations

## Limitations

## How to Reproduce

