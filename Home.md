# Data Warehouse & ETL Architecture

This wiki documents the architecture, process flow, and tools involved in building the Claim Data Warehouse.

---

## 1. Star Schema – Data Warehouse Model

The star schema represents the analytical model with fact and dimension tables.  
It centralizes `fact_claim` and `fact_payment`, connected to dimensions such as patient, provider, facility, insurance, and date.

![Star Schema – Data Warehouse Model](Star_Schema_Data_Warehouse_Model.png)

---

## 2. ETL Process Flow – SQL Script to ClaimResults

This diagram explains the ETL pipeline as implemented in SQL Server using temporary tables.  
It shows how claims are extracted, transformed, validated, and aggregated into the final `ClaimResults` table.

![ETL Process Flow – SQL Script to ClaimResults](ETL_Process_Flow_SQL_Script_to_ClaimResults.png)

---

## 3. ETL Architecture with Tools and Technologies

This diagram shows the modernized ETL architecture, highlighting each tool and its role:  
- **SQLAlchemy + pyodbc** → extraction from SQL Server OLTP  
- **Polars/Pandas (Python)** → transformations  
- **Great Expectations/pandera** → data quality  
- **SQL Server DW / Synapse / Snowflake** → Data Warehouse  
- **dbt / SQL** → modeling and views  
- **Power BI/Tableau** → consumption layer  
- **Prefect/Airflow** → orchestration  
- **GitHub CI/CD** → version control and deployment  

![ETL Architecture with Tools and Technologies](ETL_Architecture_with_Tools_and_Technologies.png)

---


## Requirements
- Python 3.11+
- Flask / Django

