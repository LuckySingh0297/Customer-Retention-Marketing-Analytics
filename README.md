# Customer Retention & Marketing Analytics

**An End-to-End Data Analytics Project | Excel · MySQL · Python · Power BI**

## 1. Project Overview

Customer retention plays an important role in sustainable business growth. Understanding customer purchasing behaviour, purchase frequency, and customer value helps businesses make informed decisions and identify opportunities to improve customer relationships.

In this project, I analysed the **UCI Online Retail II dataset** to investigate historical sales performance, customer purchasing behaviour, repeat purchases, and customer segmentation.

I followed an end-to-end data analytics workflow using Microsoft Excel, MySQL, Python, and Power BI to transform raw retail transaction data into meaningful business insights.

The primary objective was to understand customer behaviour, identify valuable customer segments, and provide practical recommendations that could support customer retention and marketing decisions.

## 2. Business Problem

An online retail business generates thousands of transactions, but raw transaction records alone do not provide a complete understanding of customer behaviour.

The business needs to understand:

- Which countries and products contribute the most revenue?
- How does sales performance change over time?
- How frequently do customers make purchases?
- Which customers contribute the most revenue?
- Which customers may need attention from a retention perspective?
- How can customers be grouped according to their purchasing behaviour?
- What opportunities exist to improve customer retention?

### Project Objectives

1. Understand and assess the quality of retail transaction data.
2. Analyse sales performance across time, countries, and products.
3. Measure customer purchasing frequency and repeat-purchase behaviour.
4. Perform customer segmentation using RFM analysis.
5. Identify customer groups that may require retention attention.
6. Develop interactive Power BI dashboards.
7. Translate analytical findings into practical business recommendations.

## 3. Dataset Information

**Dataset:** UCI Online Retail II

**Source:** [UCI Machine Learning Repository – Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii)

The dataset contains historical transactions from a UK-based online retailer.

### Dataset Summary

| Dataset Information | Details |
|---|---:|
| Original transaction records | 1,067,371 |
| Clean customer-sales records | 805,531 |
| Qualifying customers | 5,878 |
| Qualifying distinct invoices | 36,969 |
| Dataset type | Historical retail transactions |

### Important Dataset Columns

| Column | Description |
|---|---|
| Invoice | Invoice number |
| StockCode | Product identifier |
| Description | Product description |
| Quantity | Number of units purchased |
| InvoiceDate | Transaction date |
| Price | Unit price |
| Customer ID | Customer identifier |
| Country | Customer's country |

Additional analytical fields were created, including:

- **Line Total:** Quantity × Unit Price
- **Invoice Type:** Sale, Cancellation, or Return Adjustment

**Data consideration:** The original dataset contains returns, cancellations, missing customer identifiers, and other records that require careful treatment before customer-level analysis.

## 4. Tools & Technologies

| Tool / Technology | Application |
|---|---|
| Microsoft Excel | Data inspection, validation, analysis, and reporting |
| Power Query | Data cleaning and transformation |
| MySQL | Structured querying and customer-level analysis |
| Python | Exploratory data analysis and customer analytics |
| Pandas & NumPy | Data manipulation and numerical calculations |
| Matplotlib & Seaborn | Data visualization |
| Power BI | Interactive dashboards and business reporting |

## 5. Project Workflow

### Step 1 – Data Understanding & Quality Assessment

I started by examining the dataset structure, columns, data types, and transaction-level details.

The assessment included:

- Missing customer identifiers.
- Missing product descriptions.
- Negative quantities.
- Cancellation invoices.
- Unusual transaction values.
- Duplicate transaction candidates.

**Why this matters:**

Data quality is essential for reliable business analysis. Incorrectly treating returns or cancellations as normal purchases can produce misleading revenue and customer metrics.

The original source data was retained so that data preparation decisions could be reviewed.

### Step 2 – Data Cleaning & Preparation

I used Excel and Power Query to prepare the transaction data for analysis.

Key preparation activities included:

- Reviewing missing values.
- Identifying duplicate transaction candidates.
- Identifying cancellations and return transactions.
- Creating calculated fields.
- Separating qualifying sales from non-sales transactions.

For customer retention and RFM analysis, I used a defined positive-sales population based on:

- Valid Customer ID.
- Valid invoice.
- Valid invoice date.
- Positive quantity.
- Positive unit price.
- Sale transactions only.

The recorded clean customer-sales population contains **805,531 transaction rows**.

**Why this matters:**

Customer retention analysis requires identifiable customers and valid purchase activity. Returns and cancellations should not automatically be treated as positive purchases.

### Step 3 – Excel Analysis

I used Microsoft Excel and Power Query for data preparation, validation, and business analysis.

The analysis included:

- Data quality assessment.
- Monthly sales analysis.
- Country-wise revenue analysis.
- Product performance analysis.
- Customer purchasing behaviour.
- Cohort retention analysis.
- RFM segment summaries.

**Business value:** Excel provided a practical way to inspect the dataset, validate calculations, and prepare structured summaries before conducting deeper analysis.

### Step 4 – SQL Analysis Using MySQL

I used MySQL to perform structured business analysis and customer-level calculations.

Key analytical areas included:

- Sales performance analysis.
- Distinct invoice counts.
- Customer-level purchase frequency.
- Repeat customer identification.
- Customer retention analysis.
- Cohort analysis.
- RFM calculations and segmentation.

SQL concepts applied:

- SELECT, WHERE, ORDER BY.
- Aggregate functions.
- GROUP BY and HAVING.
- JOIN operations.
- Subqueries.
- Common Table Expressions (CTEs).
- Window functions.

**Important analytical decision:**

I used distinct invoice counts rather than transaction-row counts when measuring customer orders because a single invoice can contain multiple product lines.

**Business value:** SQL enabled structured analysis of transaction records and helped translate business questions into repeatable queries.

### Step 5 – Python Analysis

I used Python, primarily Pandas and NumPy, for customer-level analysis and exploratory data analysis.

The workflow included:

- Loading and inspecting the dataset.
- Checking missing values and duplicate candidates.
- Preparing the clean-sales population.
- Calculating customer-level metrics.
- Measuring repeat purchasing.
- Performing RFM analysis.
- Creating visualizations.

Libraries used:

- Pandas
- NumPy
- Matplotlib
- Seaborn

**Business value:** Python made the analytical process reproducible and provided flexibility for data manipulation, customer-level calculations, and visualization.

### Step 6 – RFM Customer Segmentation

I applied RFM analysis to understand customer purchasing behaviour through three dimensions.

| Metric | Business Meaning |
|---|---|
| Recency | How recently a customer made a purchase |
| Frequency | How many distinct qualifying invoices a customer placed |
| Monetary | How much positive purchase value a customer generated |

Customers were assigned relative scores from 1 to 5.

The analysis grouped customers into five segments:

1. Champions
2. Loyal Customers
3. New / Promising
4. At Risk
5. Needs Attention

**Business value:**

RFM segmentation helps businesses distinguish customers based on observed purchasing behaviour and provides a starting point for targeted retention strategies.

The scores are relative to the selected customer population and analysis snapshot.

### Step 7 – Power BI Dashboard Development

I developed an interactive Power BI dashboard to communicate the analytical results.

#### Key Performance Indicators

- Total Sales Revenue.
- Total Customers.
- Total Orders.
- Repeat Customers.
- Repeat Purchase Rate.

#### Sales Analysis

- Monthly Revenue Trend.
- Top 10 Countries by Revenue.
- Country-wise sales performance.

#### Customer Analysis

- Customer Segmentation.
- Repeat vs One-Time Customers.
- Customer purchasing patterns.

#### Interactive Filters

- Country.
- Date.
- Customer Segment.

**Business value:**

The dashboard allows business users to explore sales performance and customer behaviour through interactive visualizations instead of relying only on raw transaction records or SQL queries.

## 6. Key Analytical Results

The following results are recorded in the project analysis.

### Dataset Validation

| Metric | Result |
|---|---:|
| Original transaction records | 1,067,371 |
| Clean customer-sales records | 805,531 |
| Qualifying customers | 5,878 |
| Qualifying distinct invoices | 36,969 |

### Repeat Purchase Analysis

Repeat purchasing was analysed using distinct invoice counts per customer.

The repeat-customer count and repeat-purchase rate are excluded from the final KPI summary pending reconciliation across Excel, MySQL, Python, and Power BI.

This validation is necessary to ensure that all tools use the same customer population, repeat-purchase definition, and denominator.

### RFM Customer Segmentation Results

The recorded Python analysis produced the following segment distribution:

| Customer Segment | Customers | Share |
|---|---:|---:|
| Needs Attention | 2,615 | 44.49% |
| Champions | 1,292 | 21.98% |
| At Risk | 825 | 14.04% |
| Loyal Customers | 705 | 11.99% |
| New / Promising | 441 | 7.50% |
| **Total** | **5,878** | **100%** |

**Interpretation:** Needs Attention represents the largest recorded customer segment, while Champions represents approximately 22% of the customer population.

These results are recorded Python outputs and should be interpreted within the selected RFM methodology.

## 7. Key Business Insights

### 1. Customer Value Concentration

The Champions segment contributes the largest recorded revenue among the RFM groups.

Understanding the purchasing behaviour of these customers can help identify opportunities to maintain valuable customer relationships.

### 2. Large Needs Attention Segment

Approximately 44.49% of the recorded customer population falls into the Needs Attention segment.

This group could be investigated further to understand historical purchase patterns and potential retention opportunities.

### 3. Importance of Repeat Purchasing

Measuring distinct invoices per customer provides a clearer understanding of purchasing frequency than counting individual transaction rows.

### 4. Geographic Sales Concentration

Country-wise revenue analysis helps identify markets contributing most to historical sales.

The recorded Power BI analysis identifies the United Kingdom as the highest-revenue country.

## 8. Business Recommendations

Based on the analysis, the following actions could support business decision-making:

**1. Focus on High-Value Customers**

Study Champions to understand their purchasing frequency, order patterns, and product preferences.

**2. Investigate Customers Needing Attention**

Review the purchasing history of this segment to identify customers who may benefit from further retention analysis.

**3. Monitor At-Risk Customers**

Review customers in the At Risk segment based on their last purchase date and historical order frequency.

**4. Monitor Sales Performance**

Regularly review monthly revenue trends and country-wise performance to identify changes in business activity.

**5. Improve Customer Retention Measurement**

Track repeat purchasing and retention metrics consistently to understand changes in customer behaviour.

**6. Strengthen Marketing Measurement**

Collect additional campaign expenditure, marketing channel, and customer exposure data to enable future campaign performance and ROI analysis.

These recommendations represent potential business actions for further investigation, not proven campaign outcomes.

## 9. Project Limitations

- The dataset contains historical transactions and does not represent current customer behaviour.
- Some transactions have missing customer identifiers.
- Returns and cancellations require separate treatment from positive sales.
- RFM scores depend on the selected customer population, snapshot date, and scoring method.
- The dataset does not include marketing campaign expenditure or customer campaign exposure.
- Marketing campaign ROI cannot be calculated using the available data.
- The analysis cannot establish why an individual customer stopped purchasing.

## 10. Repository Structure

```text
Project-2-Customer-Retention-Marketing-Analytics/
│
├── README.md
│
├── Excel/
│   ├── Excel_Analysis.xlsx
│   └── Excel_Handoff.xlsx
│
├── SQL/
│   └── Customer_Retention_Analytics.sql
│
├── Python/
│   ├── Customer_Retention_Analysis.ipynb
│   └── requirements.txt
│
├── PowerBI/
│   ├── Customer_Retention_Analytics.pbix
│   └── Dashboard_Screenshots/
│
├── Documentation/
│   ├── Final_Data_Analyst_Report.docx
│   ├── Project_Guide.docx
│   ├── Excel_Report.docx
│   ├── SQL_Report.docx
│   ├── Python_Report.docx
│   └── PowerBI_Report.docx
│
└── Data/
    └── README.md
```

*Note: Confirm that the folder names and filenames match the actual repository before publishing.*

## 11. Conclusion

This project demonstrates how raw retail transaction data can be transformed into meaningful business information through a structured data analytics workflow.

By combining Excel, MySQL, Python, and Power BI, I analysed sales performance, customer purchasing patterns, repeat purchases, and customer segmentation.

The project strengthened my practical understanding of:

- Data quality assessment and preparation.
- SQL-based business analysis.
- Python-based customer analytics.
- RFM customer segmentation.
- Interactive dashboard development.
- Business insight generation and communication.

The objective was not simply to create charts or write SQL queries, but to understand the business questions behind the data, apply appropriate analytical methods, and communicate findings that could support informed business decisions.

---

**Project Category:** Data Analytics | Customer Analytics | Retail Analytics

**Tools:** Microsoft Excel | Power Query | MySQL | Python | Pandas | Power BI

**Dataset:** UCI Online Retail II

**Project Type:** End-to-End Business Analytics Portfolio Project
