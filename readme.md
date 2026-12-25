# EpsilonBank Metadata-Driven Databricks Pipeline

An end-to-end, metadata-driven **Medallion Architecture** data pipeline built on **Databricks (Unity Catalog & Serverless Compute)**. It ingests banking data from **Azure SQL Server** and **Databricks Volumes (raw CSV files)**, applies incremental and full-load transformations into Delta Lake tables, and prepares curated **Gold** marts for BI dashboards and **Databricks Genie**.

![Pipeline Architecture](Architecture.png)

## Architecture Overview

The pipeline separates orchestration, ingestion, transformation, governance, and serving into modular, reusable layers:

* **Sources:** Azure SQL Server (`azure_sql_conn_catalog` via Unity Catalog JDBC federation) and raw CSV files in Databricks Volumes (`/Volumes/banking/source/blob_volume/`)
* **Ingestion:** Apache Spark JDBC reads for SQL Server and **Databricks Auto Loader** (`cloudFiles`, `trigger(availableNow=True)`) for raw file ingestion
* **Transformation (Medallion):** PySpark & Delta Lake across `bronze`, `silver`, and `gold` schemas under the `banking` catalog
* **Orchestration & Control Plane:** Lakeflow Jobs (in progress) driven by metadata and audit tables in `banking.metadata`
* **Governance & Alerting:** Unity Catalog for centralized access and credential isolation; Email/Gmail alerting planned
* **Serving:** BI Dashboards and Databricks Genie (planned)

## Repository Structure

```text
EpsilonBank_Pipeline/
├── 01_MetaDataSetup/
│   ├── 01_Metadata_Init.ipynb              # Initializes metadata, watermark, and audit tables
│   └── 2_Check_Metadata.ipynb              # Validates metadata configuration
├── 02_Source_to_Silver/
│   ├── 1_ReadTables.ipynb                  # Reads active table list for orchestration
│   ├── 2_ReadTableParameters.ipynb         # Loads per-table parameters (load_type, keys, watermarks)
│   ├── 3_SourceToBronze.ipynb              # Ingests SQL Server & Volume files into Bronze Delta tables
│   └── 4_BronzeToSilver.ipynb              # Applies FULL, APPEND, or MERGE loads & updates watermarks
├── 3_Silver_To_Gold/
│   ├── 00_Gold_Driver.ipynb                # Generic Gold runner with audit logging
│   └── gold_transformations/
│       ├── Branch_performance.ipynb
│       ├── Customers_360.ipynb
│       ├── Daily_Bank_Kpi.ipynb
│       ├── risk_customer_summary.ipynb
│       └── transactions_channel_summary.ipynb
├── Architecture.png
└── readme.md
