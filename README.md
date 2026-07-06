# Microsoft Fabric Banking Data Engineering Project

## Project Overview

This project implements an end-to-end banking data engineering pipeline using Microsoft Fabric. The solution ingests on-premises fact data using Dataflow Gen2, accesses dimension data from ADLS Gen2 through OneLake Shortcut, performs transformation and validation in a Fabric Notebook, implements SCD Type 1 on the customer dimension, creates final Delta tables in a Lakehouse, and prepares a semantic model for Power BI reporting.

## Technology Stack

- Microsoft Fabric
- Dataflow Gen2
- Fabric Lakehouse
- OneLake Shortcut
- Azure Data Lake Storage Gen2
- On-premises Data Gateway
- PySpark Notebook
- Delta Lake
- SQL Analytics Endpoint
- Semantic Model
- Power BI

## Architecture

On-premises Fact CSV Files  
→ On-premises Data Gateway  
→ Dataflow Gen2  
→ Fabric Lakehouse Staging Tables  

ADLS Gen2 Dimension CSV Files  
→ OneLake Shortcut  
→ Fabric Lakehouse Files  

Fabric Notebook  
→ Data Quality Checks  
→ Audit Columns  
→ SCD Type 1 on Customer Dimension  
→ Final Dimension Tables  
→ Final Fact Tables  
→ SQL Analytics Endpoint  
→ Semantic Model  
→ Power BI Report  

## Main Components

### Staging Fact Tables

- stg_fact_daily_account_balance
- stg_fact_loan_payments
- stg_fact_transactions

### Final Dimension Tables

- final_dim_account
- final_dim_branch
- final_dim_channel
- final_dim_customer_type1
- final_dim_date
- final_dim_employee
- final_dim_product

### Final Fact Tables

- final_fact_daily_account_balance
- final_fact_loan_payments
- final_fact_transactions

## SCD Type 1 Implementation

SCD Type 1 was implemented on the customer dimension using hash-based change detection. A hash value was generated from descriptive columns such as customer name, city, state, segment, KYC status, and onboard date.

Tested change:

- city: Hyderabad → Toronto
- state: Telangana → Ontario
- customer_segment: Mass → Premium

Validation result:

- Changed records detected: 1
- New records detected: 0
- Final row count remained unchanged

## Power BI Report

A Power BI Banking Transactions Dashboard was created using the final curated tables and semantic model. The report includes KPIs and visuals for transaction amount, transaction count, transaction fees, customer segments, channel distribution, date trends, and transaction-level details.

## Supporting Materials

The supporting materials zip includes source files, exported notebook, screenshots, lineage view, architecture diagram, validation evidence, and final project documentation.

## Author

Shrey Parmar
