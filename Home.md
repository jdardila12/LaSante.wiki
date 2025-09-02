# Data Warehouse & ETL Architecture

This wiki documents the architecture, process flow, and tools involved in building the Claim Data Warehouse.

---

## 1. Star Schema – Data Warehouse Model

The star schema represents the analytical model with fact and dimension tables.  
It centralizes `fact_claim` and `fact_payment`, connected to dimensions such as patient, provider, facility, insurance, and date.

<img src="https://github.com/user-attachments/assets/446d221c-a96f-4af2-a3fd-a1d519d85eb0" alt="Data Warehouse Model" width="600"/>


[![Star Schema – Data Warehouse Model](Star_Schema_Data_Warehouse_Model.png)](https://github.com/jdardila12/LaSante/blob/main/Images/Data%20Warehouse%20Model.png)

---

## 2. ETL Process Flow – SQL Script to ClaimResults

This diagram explains the ETL pipeline as implemented in SQL Server using temporary tables.  
It shows how claims are extracted, transformed, validated, and aggregated into the final `ClaimResults` table.

[(ETL_Process_Flow_SQL_Script_to_ClaimResults.png)](https://github.com/jdardila12/LaSante/blob/main/Images/ETL%20Process%20Flow.png)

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


<p align="center">
  <img src="https://github.com/jdardila12/LaSante/blob/main/Images/ETL%20Architecture%20with%20Tools%20and%20Technologies.png" alt="ETL Architecture with Tools and Technologies" width="700"/>
</p>

https://github.com/jdardila12/LaSante/blob/main/Images/ETL%20Process%20Flow.png



---


## Requirements
- Python 3.11+
- Flask / Django

