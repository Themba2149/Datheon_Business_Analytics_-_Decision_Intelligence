# Datheon Business Analytics & Decision Intelligence

## Programme Portfolio

Welcome to my **Datheon Business Analytics & Decision Intelligence** project portfolio.

This repository contains four practical Business Intelligence and Data Analytics projects designed to demonstrate my ability to work with business data, develop analytical solutions, build interactive dashboards and translate data into meaningful business insights.

The projects cover data modelling, financial performance analysis, customer retention and cohort analytics, and enterprise-level strategic decision support.

The overall objective is to demonstrate practical skills in data preparation, SQL, Power BI, data modelling, DAX, Python, data visualisation and business analysis.

---

## Portfolio Overview

| Task | Project | Main Focus |
|---|---|---|
| 1 | Data Modelling & Star Schema in Power Query | Data preparation and dimensional modelling |
| 2 | Executive Revenue & Profit Margin KPI Dashboard | Financial performance and DAX |
| 3 | Customer Retention & Cohort Churn Analytics | Customer behaviour, retention and churn |
| 4 | C-Suite Strategic Decision Portal & Executive Deck | Enterprise BI and strategic decision-making |

## Technologies and Tools

The projects use a combination of business intelligence, data analytics and programming tools.

| Technology | Application |
|---|---|
| Microsoft Power BI | Interactive dashboards and reporting |
| Power Query | Data cleaning, transformation and preparation |
| DAX | Measures, KPIs and time intelligence |
| SQL | Data querying and analytical operations |
| Python | Data preparation, analysis and synthetic data generation |
| Pandas | Data manipulation and analysis |
| Matplotlib | Data visualisation |
| Excel | Dataset inspection and supporting analysis |
| Git & GitHub | Version control and project documentation |

---

# Project 1: Data Modelling & Star Schema in Power Query

## Overview

This project focuses on transforming raw business data into a structured analytical model using Power Query and dimensional modelling principles.

The objective is to prepare data for efficient reporting and analysis by separating transactional information from descriptive dimensions.

## Key Objectives

- Import and inspect the source dataset.
- Identify missing values, duplicates and data-quality issues.
- Clean and transform the data using Power Query.
- Identify fact and dimension tables.
- Develop a Star Schema data model.
- Establish appropriate relationships between tables.
- Prepare the model for analytical reporting.

## Proposed Data Model

The model includes:

- **FactSales:** Transactional sales information.
- **DimDate:** Calendar attributes for time-based analysis.
- **DimCustomer:** Customer information.
- **DimProduct:** Product details and categories.
- **DimGeography:** Geographical information.
- **DimShipping:** Shipping and delivery attributes.

The final model and table definitions are documented alongside the Power BI implementation.

## Expected Deliverables

- Power BI project file (`.pbix`)
- Cleaned and transformed data
- Star Schema diagram
- Data dictionary
- Project documentation

---

# Project 2: Executive Revenue & Profit Margin KPI Dashboard

## Overview

This project focuses on developing an executive financial dashboard that provides visibility into revenue, cost of goods sold, profitability and financial performance over time.

The solution uses Microsoft Power BI and DAX to create financial KPIs and interactive visualisations that support management reporting and decision-making.

## Dataset

**Source:** Financial Sample Dataset (`Financial Sample.xlsx`).

The dataset contains financial information across products, countries, customer segments and reporting periods.

## Key Objectives

- Analyse revenue and profitability.
- Calculate Cost of Goods Sold (COGS).
- Calculate profit margin percentages.
- Develop Year-to-Date (YTD) calculations.
- Perform Year-over-Year (YoY) comparisons.
- Identify financial trends and performance differences.
- Build an interactive executive dashboard.

## Key Financial Measures

The project includes the following DAX measures:

| Measure | Purpose |
|---|---|
| Total Revenue | Calculates total sales revenue |
| Total COGS | Calculates total cost of goods sold |
| Total Profit | Calculates total profit |
| Profit Margin % | Measures profit as a percentage of revenue |
| Revenue YTD | Calculates year-to-date revenue |
| Revenue Previous Year | Calculates revenue for the comparable previous-year period |
| Revenue YoY Variance | Measures the difference in revenue between periods |
| Revenue YoY Growth % | Calculates percentage revenue growth |

## Dashboard Components

- Executive KPI cards
- Revenue and profit trend analysis
- Country-level financial performance
- Product-level revenue analysis
- Date, country and segment slicers
- Year-over-Year performance comparisons
- Financial waterfall analysis

## Expected Deliverables

- Power BI dashboard (`.pbix`)
- DAX measures and calculations
- Financial performance analysis
- Dashboard screenshots
- Project documentation

---

# Project 3: Customer Retention & Cohort Churn Analytics

## Overview

This project investigates customer purchasing behaviour, retention patterns and potential churn using longitudinal transaction data.

The objective is to understand how customer engagement changes over time, identify customer cohorts and evaluate retention performance.

The analysis uses customer identifiers and purchase timestamps to track customer activity across multiple periods.

## Dataset

**Recommended source:** [Olist Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

An alternative is the [Online Retail II Dataset](https://archive.ics.uci.edu/dataset/502/online+retail+ii).

The selected dataset must provide sufficient transaction history, unique customer identifiers and purchase dates to support cohort analysis.

## Key Objectives

- Prepare and clean customer transaction data.
- Identify each customer's first purchase period.
- Group customers into acquisition cohorts.
- Calculate monthly customer retention rates.
- Develop customer retention matrices.
- Identify potential customer churn patterns.
- Visualise customer behaviour and retention trends.
- Provide recommendations for improving customer retention.

## Key Analytical Components

| Analysis | Description |
|---|---|
| Customer Cohorts | Groups customers by their first purchase period |
| Retention Rate | Measures customers returning in subsequent periods |
| Cohort Analysis | Tracks customer activity over time |
| Churn Analysis | Identifies customers who stop purchasing based on a defined inactivity rule |
| Customer Segmentation | Groups customers according to purchasing behaviour |
| Retention Matrix | Displays customer retention across acquisition cohorts and periods |

## Planned Visualisations

- Customer cohort retention heatmap
- Monthly retention rate trends
- Customer acquisition trends
- Customer activity analysis
- Churn risk indicators
- Customer segmentation charts

## Expected Deliverables

- Prepared transaction dataset
- Customer cohort analysis
- Retention rate calculations
- Retention matrix visualisation
- Power BI dashboard or analytical report
- Project documentation

---

# Project 4: C-Suite Strategic Decision Portal & Executive Deck

## Overview

This capstone project brings together multiple business functions into a consolidated enterprise Business Intelligence solution.

The objective is to develop a strategic decision portal that integrates sales, supply-chain and delivery performance, and customer demographics.

The solution is designed to provide senior management with a comprehensive view of business performance and support evidence-based strategic decisions.

## Dataset

**Proposed source:** [Olist Brazilian E-Commerce Public Dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce).

Supplementary synthetic data may be generated using Python and Faker to introduce additional business attributes, such as customer age groups and income bands.

All generated data will be clearly identified and documented.

## Key Objectives

- Integrate multiple business datasets.
- Develop an enterprise analytical data model.
- Perform data cleaning and transformation.
- Build relationships between sales, delivery and customer dimensions.
- Develop DAX measures and business KPIs.
- Create a multi-page Power BI executive report.
- Identify business risks and growth opportunities.
- Develop strategic recommendations for C-suite stakeholders.

## Planned Power BI Report Pages

| Page | Focus |
|---|---|
| 1. Executive Overview | High-level business performance and KPIs |
| 2. Sales Performance | Revenue, products and geographical analysis |
| 3. Supply Chain & Delivery | Delivery performance and operational efficiency |
| 4. Customer Intelligence | Customer demographics and purchasing behaviour |
| 5. Strategic Insights | Business risks, opportunities and recommendations |

## Key Performance Indicators

- Total Revenue
- Total Orders
- Total Customers
- Average Order Value
- Average Delivery Time
- On-Time Delivery Rate
- Late Delivery Rate
- Customer Retention Rate
- Revenue Growth

Final KPI definitions and calculations will depend on the available data and validated business rules.

## Executive Summary Presentation

An 8–10 slide PDF presentation will accompany the Power BI report.

The presentation will communicate:

1. Business overview and project objectives.
2. Business problem and analytical approach.
3. Data sources and enterprise data model.
4. Sales performance findings.
5. Supply-chain and delivery findings.
6. Customer demographics and behaviour.
7. Business risks and opportunities.
8. Strategic recommendations.
9. Expected business impact and KPIs.
10. Conclusion and next steps.

## Expected Deliverables

- Multi-page Power BI report (`.pbix`)
- Executive Summary presentation (`.pdf`)
- Data dictionary
- Enterprise schema diagram
- Data source documentation
- Python scripts, where applicable
- Project README and supporting documentation

---

# Repository Structure

The repository is organised into separate folders to keep each project, dataset and supporting document easy to locate.

```text
Datheon_Business_Analytics_&_Decision_Intelligence/
│
├── README.md
│
├── Task_1_Data_Modeling/
│   ├── Data/
│   ├── PowerBI/
│   ├── Documentation/
│   └── README.md
│
├── Task_2_Executive_KPI_Dashboard/
│   ├── Data/
│   ├── PowerBI/
│   ├── Documentation/
│   └── README.md
│
├── Task_3_Customer_Retention/
│   ├── Data/
│   ├── Notebooks/
│   ├── PowerBI/
│   ├── Documentation/
│   └── README.md
│
└── Task_4_Capstone/
    ├── Data/
    │   ├── Raw/
    │   ├── Processed/
    │   └── Synthetic/
    ├── PowerBI/
    ├── Scripts/
    ├── Documentation/
    ├── Executive_Deck/
    └── README.md
```

*Note: Folder contents will be added as the individual projects progress. Large source datasets may be excluded from GitHub where licensing, file-size or repository limitations apply. Where necessary, dataset download instructions will be provided.*

---

# Data Sources and Documentation

Each project will include documentation identifying its data sources, preparation methods and analytical assumptions.

The documentation will cover:

- Original dataset source and download location.
- Data cleaning and transformation steps.
- Data dictionary and field definitions.
- Fact and dimension table structures.
- Schema and relationship diagrams.
- DAX calculations and KPI definitions.
- Synthetic data generation methods, where applicable.
- Data-quality checks and known limitations.

Original source data and synthetic data will be clearly distinguished.

---

# Skills Demonstrated

Through these projects, I aim to demonstrate practical capabilities in:

**Data Analytics**
- Data cleaning and preparation
- Exploratory data analysis
- Customer and financial analytics
- Business performance analysis

**Business Intelligence**
- Power BI report development
- Power Query transformations
- DAX calculations and measures
- KPI development
- Interactive data visualisation

**Data Modelling**
- Star Schema design
- Fact and dimension tables
- Data relationships
- Dimensional modelling principles

**Programming and Data Management**
- SQL querying
- Python data preparation
- Pandas
- Synthetic data generation
- Data validation

**Business and Decision Intelligence**
- Identifying trends and performance gaps
- Translating data into business insights
- Strategic recommendations
- Executive reporting and communication

---

# Project Status

The portfolio consists of four projects developed as part of the Datheon Business Analytics & Decision Intelligence programme.

| Task | Project | Status |
|---|---|---|
| 1 | Data Modelling & Star Schema | done |
| 2 | Executive Revenue & Profit Margin KPI Dashboard | In Progress |
| 3 | Customer Retention & Cohort Churn Analytics | Planned |
| 4 | C-Suite Strategic Decision Portal & Executive Deck | Planned |

Project statuses will be updated as deliverables are completed and validated.

---

# About This Portfolio

This repository serves as a practical portfolio of Business Intelligence and Data Analytics work.

It demonstrates the process of transforming raw datasets into structured analytical models, developing meaningful KPIs, creating interactive dashboards and communicating findings that can support business decisions.

The projects are intended to reflect practical business scenarios and demonstrate both technical capability and an understanding of how data analytics contributes to organisational performance.

**Programme:** Datheon Business Analytics & Decision Intelligence  
**Portfolio Author:** Themba Mkhulise  
**Primary Platform:** Microsoft Power BI  
**Repository:** Datheon Business Analytics & Decision Intelligence

