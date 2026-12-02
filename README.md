
# SQL Data Warehouse Project

## 📌 Overview
This project focuses on designing and implementing a modern SQL Data Warehouse using Microsoft SQL Server, inspired by the SQL Data Warehouse project by Data with Baraa.

It demonstrates an end-to-end data warehousing solution, covering data ingestion, transformation, data integration, and analytical modeling to convert raw data into meaningful business insights.

## 🎯 Project Objectives
- Build a modern SQL Data Warehouse.
- Integrate data from CRM and ERP systems.
- Implement ETL processes (Extract, Transform, Load).
- Clean and transform raw datasets.
- Design a Star Schema data model.
- Perform data quality checks.
- Enable analytical reporting using SQL.

## 🏗️ Data Architecture

The project follows the Medallion Architecture:

### 1. Bronze Layer
- Stores raw data from CRM and ERP source systems.
- Loads data from CSV files into SQL Server.
- Preserves source data with minimal transformation.

### 2. Silver Layer
- Cleans and standardizes raw data.
- Handles missing and inconsistent values.
- Removes duplicates and improves data quality.
- Integrates data from multiple sources.

### 3. Gold Layer
- Contains business-ready data.
- Uses a Star Schema model.
- Organizes data for analytical queries and reporting.

## 🛠️ Tools & Technologies
- Microsoft SQL Server
- SQL Server Management Studio (SSMS)
- T-SQL
- Git & GitHub
- Draw.io

## 📂 Project Components
- Database and schema creation
- Bronze, Silver, and Gold layers
- Data loading procedures
- Data cleansing and transformation
- Fact and Dimension modeling
- Data quality validation
- Analytical SQL queries

## 📊 Key Skills Demonstrated
- SQL Development
- Data Warehousing
- ETL Pipeline Development
- Data Cleaning and Transformation
- Data Modeling
- Star Schema Design
- Stored Procedures
- Data Quality Testing
- Analytical SQL

## 💡 Business Value
The data warehouse enables structured analysis of:
- Customer behaviour
- Product performance
- Sales trends
- Business performance

## 🙏 Acknowledgement
This project is inspired by the SQL Data Warehouse tutorial by Data with Baraa.

Original Learning Resource:
https://github.com/DataWithBaraa/sql-data-warehouse-project

## 👩‍💻 Author
Developed as a hands-on learning project to strengthen SQL, Data Warehousing, and Data Engineering skills.

