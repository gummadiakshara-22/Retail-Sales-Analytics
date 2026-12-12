# Retail Sales Analytics & Business Recommendations

## Project Overview

An end-to-end retail data analytics project designed to analyze sales
performance, identify profitability issues, evaluate discount strategies,
and generate actionable business recommendations.

The project combines Python, SQL, Excel, and Power BI to transform raw
retail transaction data into meaningful business insights and support
data-driven decision-making.

## Business Objectives

- Analyze sales and profitability across products, categories, and regions.
- Identify loss-making products and underperforming categories.
- Evaluate the relationship between discounts and profitability.
- Understand monthly sales trends and customer purchasing patterns.
- Generate actionable product-level business recommendations.
- Develop interactive dashboards for business decision-making.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Data processing and analysis |
| Pandas | Data cleaning and transformation |
| NumPy | Numerical computations |
| Matplotlib | Data visualization |
| Seaborn | Statistical visualization |
| SQL (SQLite) | Business queries and database management |
| Power BI | Interactive dashboards and reporting |
| DAX | KPI calculations and business metrics |
| Microsoft Excel | Business analysis (In Progress) |
| Jupyter Notebook | Analysis and experimentation |

## Dataset

The project uses the Sample Superstore retail dataset.

- Total records: 9,994
- Original attributes: 21
- Time period: 2014–2017
- Unique customers: 793

The dataset contains order details, customer information, product
categories, geographical information, sales, quantities, discounts,
and profit.

## Project Workflow

Raw Dataset
    → Data Cleaning and Validation
    → Feature Engineering
    → Exploratory Data Analysis
    → SQL-Based Business Analysis
    → Rule-Based Recommendation Engine
    → Power BI Dashboards

## Data Cleaning and Preprocessing

- Checked for missing values and duplicate records.
- Standardized column names.
- Resolved inconsistent date formats.
- Validated sales, quantity, discount, and shipping information.
- Retained negative profit records for profitability analysis.

## Feature Engineering

Created additional business attributes to support analysis:

- Profit Margin
- Shipping Days
- Order Year
- Order Month
- Year-Month
- Profit Status
- Discount Level

## Exploratory Data Analysis

Performed exploratory analysis to understand:

- Monthly and yearly sales trends
- Category and sub-category profitability
- Regional sales performance
- Discount and profit relationships
- Loss-making products
- Correlation between business variables

## SQL-Based Business Analysis

Used SQLite to store structured retail data and perform analytical
queries for business reporting.

SQL analysis supports revenue aggregation, profitability analysis,
product performance evaluation, and regional comparisons.

## Key Performance Indicators

| Metric | Value |
|---|---:|
| Total Revenue | $2.30 Million |
| Total Profit | $286.4K |
| Total Orders | Approximately 5,000 |
| Total Customers | 793 |
| Average Order Value | $459 |
| Overall Profit Margin | 12.47% |
| Loss-Making Sales Records | 1,871 |

## Key Business Insights

- Technology generates the highest overall profit among product
  categories.

- Furniture contributes significant revenue but comparatively
  low profitability.

- Discount levels above 20% are associated with negative aggregate
  profit margins.

- Products receiving discounts above 30% show particularly poor
  profitability.

- The West region contributes approximately 31.58% of total revenue.

- Monthly sales demonstrate an overall upward trend with recurring
  fluctuations.

- High sales revenue does not necessarily translate into high
  profitability.

## Data-Driven Business Recommendation Engine

Developed a rule-based recommendation engine that evaluates
product-level business performance using:

- Total Revenue
- Total Profit
- Profit Margin
- Average Discount
- Availability of Historical Data

Based on these metrics, the system generates recommendations such as:

| Recommendation | Business Purpose |
|---|---|
| Review Discount Strategy | Investigate excessive discounting |
| Investigate Pricing and Costs | Identify potential profitability issues |
| Investigate Low Profitability | Review products with weak margins |
| Consider Targeted Promotion | Explore sales growth opportunities |
| Monitor Current Performance | Track existing product performance |
| Insufficient Data - Monitor Performance | Avoid unsupported decisions |

Products are classified into three priority levels:

- High Priority: Products requiring immediate investigation.
- Medium Priority: Products requiring further review or potential action.
- Low Priority: Products requiring routine monitoring.

The system uses historical business metrics and predefined decision
rules rather than a trained machine learning model.

## Power BI Dashboards

### 1. Sales Overview

An interactive dashboard presenting:

- Revenue and profit KPIs
- Total orders and customers
- Average order value
- Overall profit margin
- Monthly sales trends
- Category-wise profitability
- Regional revenue distribution
- Discount impact analysis
- Interactive year, category, and region filters

![Sales Overview](screenshots/Sales_Overview.png)

### 2. Business Recommendations

A product-level decision-support dashboard presenting:

- Total products analyzed
- High, medium, and low-priority products
- Recommendation distribution
- Product-level revenue and profitability
- Recommended business actions
- Interactive category, priority, and recommendation filters
- Conditional formatting for profitability

![Business Recommendations](screenshots/Business_Recommendations.png)

## Excel-Based Business Analysis (In Progress)

The Excel component will complement the existing analysis through:

- Pivot Tables and Pivot Charts
- XLOOKUP
- SUMIFS and COUNTIFS
- Conditional Formatting
- Sales and Profitability Reporting

The Excel workbook will be added upon completion.

## Business Recommendations

1. Review aggressive discount strategies for loss-making products.
2. Investigate pricing and cost structures in low-margin categories.
3. Consider targeted promotions for suitable profitable products.
4. Monitor historical sales trends for business planning.
5. Prioritize products requiring immediate business attention.
6. Avoid strong business decisions when historical data is insufficient.

## Repository Structure

Retail-Sales-Analytics/
├── data/
│   ├── Sample - Superstore.csv
│   ├── Cleaned_Sales.csv
│   ├── Recommendations.csv
│   └── retail_sales.db
├── dashboard/
│   └── Retail_Sales_Dashboard.pbix
├── screenshots/
│   ├── Sales_Overview.png
│   └── Business_Recommendations.png
├── excel/ (In Progress)
├── Retail_Sales_Analysis.ipynb
├── requirements.txt
├── .gitignore
└── README.md

## How to Run the Project

1. Clone or download the repository.
2. Install the required Python libraries:

   pip install -r requirements.txt

3. Launch Jupyter Lab:

   jupyter lab

4. Open Retail_Sales_Analysis.ipynb.
5. Execute the notebook cells sequentially.
6. Open the Power BI dashboard using Power BI Desktop.
7. Update the Power BI data source paths to the CSV files in the
   data folder if required.

## Future Enhancements

- Sales forecasting using time-series analysis.
- Customer segmentation using RFM analysis.
- Product demand forecasting.
- Automated dashboard refresh.
- Evaluation of recommendation effectiveness using additional
  business data.

## Limitations

The recommendations are based on historical sales data and predefined
business rules. Observed relationships do not establish causation,
and the effectiveness of the recommendations would require further
business validation.

## Conclusion

This project demonstrates the practical application of data cleaning,
exploratory analysis, SQL, business intelligence, and rule-based
recommendations to solve retail business problems.

The primary objective is to move beyond descriptive reporting and
translate historical data into actionable business insights.
