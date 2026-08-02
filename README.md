# SQL Data Warehouse - Enterprise ETL Pipeline

<p align="center">
  <img src="https://readme-typing-svg.demolab.com/?font=Fira+Code&weight=600&size=35&duration=2000&pause=1000&color=3B82F6&center=true&vCenter=true&width=800&lines=SQL+Data+Warehouse;Enterprise+ETL+Pipeline;Medallion+Data+Architecture;Star+Schema+Modeling" alt="Typing SVG" />
</p>

<p align="center">
  <img src="https://img.shields.io/badge/SQL_Server-CC2927?style=for-the-badge&logo=microsoft-sql-server&logoColor=white" alt="SQL Server" />
  <img src="https://img.shields.io/badge/Data_Engineering-2563EB?style=for-the-badge&logo=databricks&logoColor=white" alt="Data Engineering" />
  <img src="https://img.shields.io/badge/ETL_Pipeline-10B981?style=for-the-badge&logo=apache&logoColor=white" alt="ETL" />
  <img src="https://img.shields.io/badge/Star_Schema-F59E0B?style=for-the-badge&logo=graphql&logoColor=white" alt="Star Schema" />
</p>

<br>

> A modern, full-stack Data Engineering project implementing an end-to-end SQL Data Warehouse from scratch. This project demonstrates enterprise-level ETL (Extract, Transform, Load) processes, data modeling, and data architecture best practices using SQL Server.

<br>

## 🏗 Architecture & Tech Stack

* **Database:** SQL Server / SSMS
* **Architecture:** Medallion Architecture (Bronze, Silver, Gold Layers)
* **Design Pattern:** Star Schema (Fact and Dimension tables)
* **Source Systems:** CRM & ERP (CSV File Ingestion)

---

## 🗄️ Medallion Data Architecture

The data pipeline is designed with strict separation of concerns, moving data through three distinct layers. 

```mermaid
graph LR
    A[(Source CSVs)] -->|BULK INSERT| B[🥉 Bronze Layer]
    B -->|Cleanse & Standardize| C[🥈 Silver Layer]
    C -->|Star Schema Views| D[🥇 Gold Layer]
    
    style A fill:#1e1e1e,stroke:#333,stroke-width:2px,color:#fff
    style B fill:#cd7f32,stroke:#8c5622,stroke-width:2px,color:#fff
    style C fill:#c0c0c0,stroke:#808080,stroke-width:2px,color:#000
    style D fill:#ffd700,stroke:#b8860b,stroke-width:2px,color:#000
```

The data pipeline is designed with strict separation of concerns, moving data through three distinct layers:

### 🥉 Bronze Layer (Raw Data)
* **Purpose:** Landing zone for raw, unprocessed data exactly as it arrives from source systems.
* **Process:** Full load ingestion from CRM and ERP CSV files using `BULK INSERT`.
* **Execution:** Handled via stored procedures with built-in execution time tracking and try/catch error handling.

### 🥈 Silver Layer (Cleansed & Standardized)
* **Purpose:** Clean, standardized, and conformed data.
* **Transformations:** 
  * Deduplication and handling of missing/NULL values.
  * Data type casting (e.g., converting integer dates to standard `DATE` formats).
  * Text standardization (trimming spaces, standardizing categorical values like gender and marital status).
  * Deriving new columns and integrating tracking metadata (e.g., `dw_create_date`).

### 🥇 Gold Layer (Business-Ready & Modeled)
* **Purpose:** Highly refined data modeled for Business Intelligence and ad-hoc analytics.
* **Modeling:** Integrated into a Star Schema consisting of:
  * **Dimensions:** `dim_customers`, `dim_products` (with generated surrogate keys).
  * **Facts:** `fact_sales` (transactional records with calculated measures and metrics).
* **Implementation:** Built as database views over the Silver layer to provide a dynamic, real-time reporting layer without data duplication.

## 🚀 Features & Best Practices
* **Robust ETL Pipelines:** Stored procedures structure the data flow, utilizing dynamic execution logging, duration tracking, and structured error reporting.
* **Data Quality Checks:** Built-in SQL scripts to validate primary key uniqueness, data cardinality, date boundary rules, and calculation accuracy across layers.
* **Data Integration:** Seamlessly merging overlapping entity records from distinct CRM and ERP source systems into a unified single source of truth.
* **Data Lineage:** Clear tracking of data origins from raw CSV files to final analytical models.

## 📂 Repository Structure
```text
├── data_sets/       # Raw CRM and ERP CSV files
├── scripts/         
│   ├── bronze/      # DDL and Stored Procedures for raw data ingestion
│   ├── silver/      # DDL and Stored Procedures for data cleansing
│   └── gold/        # Views constructing the Fact and Dimension tables
├── tests/           # SQL queries for Data Quality (DQ) checks
└── docs/            # Data architecture diagrams, lineage mapping, and data dictionaries

```
## ⚙️ Setup Instructions
1. Clone this repository.
2. Initialize the database by running the setup script to create the target database and schemas (`bronze`, `silver`, `gold`).
3. Update the file paths in the Bronze layer `BULK INSERT` scripts to match your local environment's directory.
4. Execute the stored procedures in sequence: run `load_bronze` followed by `load_silver`.
5. Execute the Gold layer scripts to construct the analytical Star Schema views.

---
*Developed by ThevinduDha*
