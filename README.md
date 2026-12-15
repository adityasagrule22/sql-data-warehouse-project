# Data Warehouse and Analytics project

Welcome to the **Data Warehouse and Analytics Project** repository.
This project demonstrates a comprehensive data warehousing and analytics solution, from building a data warehouse to generating actionable insights. Degined as a portfolio project, it highlights industry bet practices in data engineering and analytics.

---

sql-data-warehouse-project/
├── 00_setup/               the setup guide, and the one-click Docker start for Mac
├── 01_datasets/            the six source files the project loads
│   ├── source_crm/         three files from the CRM system
│   └── source_erp/         three files from the ERP system
├── 02_docs/                the requirements, the diagrams and the notes
├── 03_scripts/             the project scripts, in the order of the videos
│   ├── init_database.sql   creates the database: run it first
│   ├── bronze/             loads the raw files
│   ├── silver/             cleans and prepares the data
│   └── gold/               builds the tables for analysis
└── 04_tests/               checks the quality of the silver and gold data

---

### Data Architecture
The data architecture for this project follows medallion Architecture bronze, silver and gold layers:
1. **Bronze layer:** Stores raw data as-is from the source systems. Data is ingested from CSV files into SQL Server Database.
2. **Silver layer:** This layer includes data cleansing, standardization and normalization processes to prepare data for analysis.
3. **Gold layer:** Houses business-ready data modeled into a star schema required for reporting and analytics.
---
### Project Overview
In this project:
1. **Design the architecture:** a modern data warehouse with three layers, bronze, silver and gold.
2.  **Build the ETL pipelines:** load the source file and move the data through the layers.
3.  **Model the data:** facts and dimensions, ready for reports.
4.  **Analyze it:** answer business questions with SQL.

### Project Requirements

### Building the Data Warehouse

#### Objective
Develop a modern data warehouse using SQL Server to consolidate sales data, enabling analytical reporting and informed decision making.

#### Specifications
- **Data Sources**: Import data from two source systems (ERP and CRM) provided as CSV files.
- **Data Quality**: Cleanse and resolve data quality data issues prior ro analysis.
- **Integration**: Combine both sources into a single , user-friendly data model designed for analytical queries.
- **Scope**: Focus on the latest dataset only; historisation of data is not required.
- **Documentation**: Provide clear documentation of the data model to support both business stakeholders and analytics teams.

---

## BI: Analytics & Reporting (Data Analytics)

#### Objective
Develop SQL-based analytics to deliver detailed insights into:
- **Customer Behavior**
- **Product Performance**
- **Sales Trends**

These insights empower stakeholers with key business metrics, enabling strategic decision-making
