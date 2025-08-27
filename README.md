# Retail ETL and Data Warehouse

This project demonstrates the construction of a robust data warehouse from the ground up. It follows a modern Medallion Architecture to perform ETL (Extract, Transform, Load) on raw data from disparate retail systems (ERP and CRM), creating a unified and reliable single source of truth for analytics.

---

## Data Architecture

The project implements a multi-layered approach to progressively refine and model the data, ensuring quality and usability.

-   **Bronze Layer**: Ingests raw data from source systems with no transformations.
-   **Silver Layer**: Cleanses, conforms, and combines data, preparing it for business-level modeling.
-   **Gold Layer**: Structures the data into an aggregated, business-ready star schema optimized for analytical queries and reporting.
---

## Final Data Model (Star Schema)

The Gold layer is modeled as a star schema, comprising a central fact table and multiple dimension tables. This design simplifies queries for business intelligence and reporting tools.

---

## Key Processes

-   **Data Ingestion**: Scripts to load raw CSV files into the Bronze layer.
-   **Transformation & Cleansing**: Stored procedures to process data from Bronze to Silver, and Silver to Gold.
-   **Data Quality**: A dedicated `tests` directory contains SQL scripts to validate the data at each stage of the pipeline.

---
