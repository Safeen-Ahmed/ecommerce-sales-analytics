
# E-Commerce Sales & Customer Analytics

## Project Overview

This project presents an end-to-end data analytics solution for an online retail business. It focuses on analysing sales performance, customer purchasing behaviour, revenue trends, product performance and geographical sales distribution.

The project demonstrates the complete data analytics lifecycle, including data collection, data cleaning, feature engineering, exploratory data analysis (EDA), SQL-based analysis, business intelligence and interactive dashboard development.

---

## Project Objectives

- Clean and validate large volumes of transactional data.
- Identify missing values, duplicate records and invalid transactions.
- Analyse sales performance and revenue trends.
- Identify best-selling products and high-value customers.
- Evaluate geographical revenue distribution.
- Identify peak purchasing hours.
- Develop an interactive business intelligence dashboard.
- Generate actionable business recommendations.

---

## Tools and Technologies

| Tool | Purpose |
|------|---------|
| Python | Data processing and analysis |
| Pandas | Data cleaning and manipulation |
| Matplotlib | Data visualization |
| Seaborn | Exploratory data visualization |
| SQL | Database querying and analysis |
| SQLite | Database management |
| Power BI | Interactive dashboard development |
| DAX | Business KPI calculations |
| Jupyter Notebook | Analysis and documentation |
| VS Code | Development environment |
| GitHub | Version control and project hosting |

---

## Dataset Information

**Dataset:** Online Retail Dataset

**Source:** UCI Machine Learning Repository

**Dataset Link:**  
https://archive.ics.uci.edu/dataset/352/online+retail

The dataset contains transactional records from a UK-based online retailer selling products to domestic and international customers.

| Attribute | Details |
|-----------|---------|
| Original records | 541,909 |
| Cleaned records | 392,692 |
| Original columns | 8 |
| Columns after feature engineering | 14 |
| Transaction period | December 2010 – December 2011 |
| Currency | GBP (£) |
| Dataset type | Real-world retail transactions |

### Dataset Attributes

| Column | Description |
|--------|-------------|
| InvoiceNo | Unique transaction identifier |
| StockCode | Product identifier |
| Description | Product description |
| Quantity | Number of units purchased |
| InvoiceDate | Transaction date and time |
| UnitPrice | Price per unit in GBP |
| CustomerID | Customer identifier |
| Country | Customer's country |

---

## Project Architecture

```mermaid
flowchart TD
    A[Raw Retail Dataset] --> B[Data Cleaning and Validation]
    B --> C[Feature Engineering]
    C --> D[Cleaned Dataset]
    D --> E[Python Exploratory Data Analysis]
    D --> F[SQLite Database]
    F --> G[SQL Analysis]
    D --> H[Power BI Dashboard]
    H --> I[DAX Measures and KPIs]
    E --> J[Business Insights]
    G --> J
    I --> J
    J --> K[Business Recommendations]
```

---

## Data Cleaning and Preprocessing

Data preprocessing was performed using Python and Pandas to improve data quality, accuracy and consistency.

### Cleaning Operations

- Identified and removed duplicate records.
- Removed records with missing CustomerID values.
- Removed records with missing product descriptions.
- Excluded cancelled invoices.
- Removed transactions with non-positive quantities.
- Removed transactions with non-positive unit prices.
- Converted transaction dates into appropriate datetime formats.
- Validated the cleaned dataset for missing values and duplicates.

### Data Cleaning Results

| Metric | Value |
|--------|------:|
| Original records | 541,909 |
| Records removed | 149,217 |
| Cleaned records | 392,692 |
| Data retained | 72.46% |
| Missing values after cleaning | 0 |
| Duplicate records after cleaning | 0 |

The cleaned dataset represents positive purchase transactions associated with identifiable customers. Cancelled transactions, returns and records without customer identifiers were excluded from the analytical scope.

---

## Feature Engineering

Additional variables were created to support detailed business and time-based analysis.

| Feature | Description |
|---------|-------------|
| TotalPrice | Quantity multiplied by UnitPrice |
| Year | Transaction year |
| Month | Transaction month |
| Day | Transaction day |
| Hour | Transaction hour |
| DayOfWeek | Day of the week |

Revenue calculation:

```python
df["TotalPrice"] = df["Quantity"] * df["UnitPrice"]
```

---

## Exploratory Data Analysis

Exploratory data analysis was conducted using Python, Pandas, Matplotlib and Seaborn.

### 1. Monthly Revenue Analysis

Analysed monthly revenue to identify sales trends, seasonal patterns and periods of high business activity.

![Monthly Revenue](visualizations/monthly_revenue.png)

### 2. Best-Selling Products

Identified the top 10 products based on total quantity purchased.

![Top Products](visualizations/top_products.png)

### 3. Revenue by Country

Analysed geographical revenue distribution to identify the retailer's strongest international markets.

![Country Revenue](visualizations/country_revenue.png)

### 4. High-Value Customers

Identified customers contributing the highest purchase revenue.

![Top Customers](visualizations/top_customers.png)

### 5. Peak Purchasing Hours

Analysed transaction frequency across different hours of the day to understand customer purchasing behaviour.

![Peak Hours](visualizations/peak_hours.png)

---

## SQL Analysis

The cleaned dataset was imported into a SQLite database to perform structured business analysis using SQL.

### SQL Concepts Implemented

- SELECT statements
- WHERE clauses
- ORDER BY
- GROUP BY
- HAVING clauses
- Aggregate functions
- DISTINCT
- Subqueries
- Common Table Expressions (CTEs)

### Business Questions Analysed

1. How many transaction records are available?
2. What are the characteristics of individual transactions?
3. Which transaction lines have values above £100?
4. Which transaction lines have the highest values?
5. Which countries generate the highest revenue?
6. What are the key business performance indicators?
7. Which customers place the most orders?
8. Which high-value customers spend above the average customer spending?

### Sample SQL Query

Revenue by country:

```sql
SELECT
    Country,
    ROUND(SUM(TotalPrice), 2) AS Revenue
FROM sales
GROUP BY Country
ORDER BY Revenue DESC
LIMIT 10;
```

### Customer Spending Analysis Using CTE

```sql
WITH CustomerSpending AS (
    SELECT
        CustomerID,
        SUM(TotalPrice) AS TotalSpending
    FROM sales
    GROUP BY CustomerID
)

SELECT
    CustomerID,
    ROUND(TotalSpending, 2) AS TotalSpending
FROM CustomerSpending
WHERE TotalSpending > (
    SELECT AVG(TotalSpending)
    FROM CustomerSpending
)
ORDER BY TotalSpending DESC
LIMIT 10;
```

---

## Key Performance Indicators

The following KPIs were calculated using Python, SQL and Power BI.

| KPI | Approximate Value |
|-----|------------------:|
| Total Purchase Revenue | £8.89 Million |
| Total Orders | 19K |
| Total Customers | 4K |
| Unique Product Codes | 4K |
| Average Order Value | £479.56 |

KPI values are rounded for presentation and are based on the cleaned analytical dataset.

---

## Power BI Dashboard

An interactive Power BI dashboard was developed to provide a consolidated view of business performance.

![Power BI Dashboard](dashboard.png)

### Dashboard Features

- Total revenue KPI
- Total orders KPI
- Total customers KPI
- Unique products KPI
- Average order value KPI
- Monthly revenue trend
- Top 10 best-selling products
- Top 10 countries by revenue
- Interactive country filter
- Interactive transaction date filter
- Dynamic KPI calculations
- Consistent business-oriented visual design

### DAX Measures

**Total Revenue**

```dax
Total Revenue =
SUM('cleaned_online_retail'[TotalPrice])
```

**Total Orders**

```dax
Total Orders =
DISTINCTCOUNT('cleaned_online_retail'[InvoiceNo])
```

**Total Customers**

```dax
Total Customers =
DISTINCTCOUNT('cleaned_online_retail'[CustomerID])
```

**Unique Products**

```dax
Unique Products =
DISTINCTCOUNT('cleaned_online_retail'[StockCode])
```

**Average Order Value**

```dax
Average Order Value =
DIVIDE([Total Revenue], [Total Orders], 0)
```

---

## Key Business Insights

### Revenue Performance

The cleaned transactional dataset generated approximately £8.89 million in positive purchase revenue, demonstrating substantial retail activity during the observed period.

### Seasonal Sales Trends

November 2011 recorded the highest monthly revenue, suggesting increased purchasing activity ahead of the holiday season.

December 2011 contains only partial-month data and should not be directly compared with complete months.

### Geographical Revenue Concentration

The United Kingdom contributed approximately £7.29 million in purchase revenue, representing around 82% of the total analysed revenue.

This indicates significant dependence on the domestic market.

### Product Performance

A relatively small group of products contributed substantial sales quantities, highlighting opportunities for inventory prioritisation and product-level demand analysis.

### Customer Behaviour

Customer-level revenue analysis identified high-value customers who contributed significantly to business revenue.

These customers represent potential opportunities for targeted retention strategies.

### Operational Performance

Hourly transaction analysis provides visibility into customer purchasing patterns and can support operational resource planning.

---

## Business Recommendations

- Prioritise inventory availability for high-demand products.
- Increase inventory planning and marketing preparation ahead of peak seasonal periods.
- Develop customer retention strategies for high-value customers.
- Evaluate opportunities to expand into promising international markets.
- Monitor revenue concentration to reduce dependence on a single geographical market.
- Align operational resources with peak purchasing hours.
- Implement regular data validation and transaction reconciliation processes.
- Monitor business KPIs through interactive management dashboards.

These recommendations are exploratory and should be validated against additional operational and financial information before implementation.

---

## Project Structure

```text
ecommerce-sales-analytics/
│
├── 01_data_exploration.ipynb
├── 02_exploratory_data_analysis.ipynb
├── 03_sql_analysis.ipynb
├── sql_queries.sql
├── cleaned_online_retail.csv
├── ecommerce.db
├── Ecommerce_Sales_Dashboard.pbix
├── dashboard.png
│
├── visualizations/
│   ├── monthly_revenue.png
│   ├── top_products.png
│   ├── country_revenue.png
│   ├── top_customers.png
│   └── peak_hours.png
│
└── README.md
```

Large generated data files may be omitted from the repository and can be recreated using the provided notebooks.

---

## How to Run the Project

### 1. Clone the Repository

```bash
git clone https://github.com/Safeen-Ahmed/ecommerce-sales-analytics.git
```

### 2. Navigate to the Project Directory

```bash
cd ecommerce-sales-analytics
```

### 3. Install Required Python Libraries

```bash
pip install pandas matplotlib seaborn openpyxl jupyter
```

### 4. Download the Dataset

Download the Online Retail dataset from the UCI Machine Learning Repository.

Save the original dataset as:

```text
Online Retail.xlsx
```

Place it in the project root directory.

### 5. Execute the Notebooks

Run the notebooks in the following order:

1. `01_data_exploration.ipynb`
2. `02_exploratory_data_analysis.ipynb`
3. `03_sql_analysis.ipynb`

The notebooks perform data preprocessing, exploratory analysis and database creation.

### 6. Open the Power BI Dashboard

Open the following file using Microsoft Power BI Desktop:

```text
Ecommerce_Sales_Dashboard.pbix
```

If the dataset source path differs on your computer, update the data source settings before refreshing the report.

---

## Skills Demonstrated

- Data cleaning and preprocessing
- Data validation and quality assurance
- Large-scale transaction data analysis
- Feature engineering
- Exploratory data analysis
- SQL querying and database management
- Financial transaction analysis
- Customer behaviour analysis
- Business intelligence
- KPI development
- DAX calculations
- Dashboard design
- Business reporting
- Analytical problem-solving
- Technical documentation

---

## Industry Relevance

This project demonstrates transferable analytical skills applicable to several business and financial services roles:

- Data Analyst
- Business Analyst
- Business Intelligence Analyst
- Reporting Analyst
- Credit Onboarding Analyst
- Banking Operations Analyst
- Financial Operations Analyst

The project's emphasis on transaction validation, data integrity, discrepancy identification, customer-level analysis and financial reporting is particularly relevant to data-intensive business and banking operations.

---

## Project Limitations

- Records without CustomerID values were excluded.
- Cancelled invoices and returns were excluded.
- Revenue represents retained positive purchases rather than net company revenue.
- Profitability could not be calculated because product cost information was unavailable.
- December 2011 contains incomplete monthly data.
- Product quantities may be influenced by unusually large transactions.
- The analysis is descriptive and does not establish causal relationships.
- The dataset does not contain creditworthiness, KYC or credit risk information.

---

## Future Enhancements

- RFM customer segmentation
- Customer lifetime value analysis
- Month-over-month revenue growth
- Customer retention and cohort analysis
- Advanced SQL window functions
- Sales forecasting
- Automated ETL pipelines
- Anomaly detection
- Advanced Power BI data modelling
- Transaction reconciliation and automated data quality checks

---

## Conclusion

This project demonstrates an end-to-end approach to transforming raw transactional data into structured, meaningful and actionable business information.

By integrating Python, SQL and Power BI, the project highlights the importance of data accuracy, analytical reasoning, financial transaction analysis and effective business reporting.

It provides a practical foundation for applying data analytics techniques to retail, banking, financial services and business operations.

---

## Dataset Attribution

Chen, D. (2015). Online Retail [Dataset].
UCI Machine Learning Repository.

DOI: https://doi.org/10.24432/C5BW33

Dataset:
https://archive.ics.uci.edu/dataset/352/online+retail

Please refer to the original dataset page for licensing and usage requirements.

---

## Author

**Safeen Ahmed**

Bachelor of Engineering Undergraduate

Interests: Data Analytics, Business Intelligence, Financial Analytics and Banking Operations.

**GitHub:** https://github.com/Safeen-Ahmed

---

If you found this project useful, consider giving the repository a star.
