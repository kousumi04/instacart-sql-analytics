# Instacart Market Basket Analysis

## Project Overview

This project analyzes Instacart's grocery order data to uncover useful insights into customer purchasing behavior, product popularity, and repeat purchases.

Using PostgreSQL, Python, and Power BI, I built a data analytics pipeline that transforms raw transactional data into meaningful business insights. The project demonstrates SQL-based data analysis, customer behavior analysis, and market basket analysis to identify products frequently purchased together.

**Dataset Used:** [Instacart Market Basket Analysis on Kaggle](https://www.kaggle.com/datasets/psparks/instacart-market-basket-analysis)

---

## Technology Stack

- **Database:** PostgreSQL, pgAdmin 4
- **Data Analysis:** SQL, Python, Pandas
- **SQL Techniques:** CTEs, Window Functions, Joins, Aggregations
- **Visualization:** Power BI
- **Version Control:** Git, GitHub

---

## Project Pipeline

The project follows an end-to-end data analytics workflow, from raw data ingestion to business reporting.

```text
      Raw Kaggle Dataset
              |
              v
      PostgreSQL Database
              |
              v
     SQL Data Exploration
              |
              v
   Advanced SQL Analytics
              |
              v
      Python Analysis
              |
              v
     Co-Purchase Metrics
              |
              v
       Power BI Dashboard
```

### 1. Data Extraction and Database Setup

- Downloaded the Instacart dataset containing millions of grocery orders and product records.
- Designed a relational database schema in PostgreSQL to organize the data.
- Imported the raw CSV files into the database for analysis.

### 2. SQL Data Analysis

- Explored the dataset to understand order patterns, product distribution, and customer behavior.
- Used CTEs, window functions, joins, and aggregations to perform advanced analysis.
- Created SQL queries and views to simplify data analysis and prepare results for reporting.

### 3. Market Basket Analysis with Python

- Used Python and Pandas to analyze historical order transactions.
- Identified products frequently purchased together in the same order.
- Calculated co-purchase counts and basket-share percentages to understand product associations.
- Generated analytical tables for further visualization.

### 4. Power BI Dashboard

- Connected Power BI to PostgreSQL to visualize the analyzed data.
- Created interactive reports to explore product popularity, department performance, and customer reorder behavior.
- Presented key business metrics in a clear and accessible format.

---

## Key Business Questions

The analysis focuses on answering the following retail business questions:

1. **Product Popularity:** Which products have the highest number of orders?
2. **Customer Loyalty:** Which departments have the highest reorder rates?
3. **Customer Behavior:** How do customers place orders and repeat purchases over time?
4. **Market Basket Analysis:** Which products are frequently purchased together in the same order?
5. **Cross-Selling Opportunities:** Which product combinations can support data-driven product recommendations?

---

## Executive Dashboard

The Power BI dashboard provides an overview of product performance, department-level metrics, and customer reorder behavior.

![Instacart Dashboard Overview](screenshots/dashboard_overview.png)

---

## Repository Structure

```text
instacart-sql-analytics/
|
├── data/
│   └── Raw CSV datasets and generated analytics tables
|
├── powerbi/
│   └── Power BI dashboard files
|
├── screenshots/
│   └── Dashboard screenshots
|
├── sql/
│   ├── 01_schema_setup.sql
│   ├── 02_data_exploration.sql
│   └── 03_advanced_analysis.sql
|
├── requirements.txt
└── README.md
```

---

## How to Explore the Project

### 1. Explore the SQL Analysis

Navigate to the `sql/` folder to review the database setup, exploratory queries, and advanced SQL analysis.

The scripts demonstrate the use of CTEs, window functions, joins, and aggregations to extract business insights from the dataset.

### 2. View the Power BI Dashboard

Check the `screenshots/` folder to view the dashboard and explore the visual insights generated from the analysis.

### 3. Run the Project Locally

**Step 1: Clone the repository**

```bash
git clone https://github.com/kousumi04/instacart-sql-analytics.git
cd instacart-sql-analytics
```

**Step 2: Download the dataset**

Download the CSV files from Kaggle and place them in the `data/` directory.

**Step 3: Set up PostgreSQL**

Create the database and tables using the scripts in the `sql/` folder. Import the dataset into the corresponding tables.

**Step 4: Set up the Python environment**

```bash
python -m venv venv
```

Activate the environment:

```bash
# Windows
venv\Scripts\activate

# Linux / macOS
source venv/bin/activate
```

Install the required dependencies:

```bash
pip install -r requirements.txt
```

**Step 5: Generate the co-purchase analytics table**

```bash
python app/build_da_tables.py
```

**Step 6: Open the Power BI dashboard**

Open the `.pbix` file in the `powerbi/` folder and configure the PostgreSQL data source to connect to your local database.

---

## Key Takeaways

This project demonstrates how SQL and Python can be used together to analyze large-scale transactional data, identify customer purchasing patterns, and prepare insights for business reporting.

It highlights practical skills in relational database design, advanced SQL analytics, data processing with Pandas, and Power BI visualization.
