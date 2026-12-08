# CareSync Health Network — Databricks Medallion Lakehouse

PySpark transformation, governance, and analytics layer for the **CareSync Health Network** Azure Data Engineering project.

> **Companion Repository (ADF Ingestion & Orchestration):** [ADF Ingestion Repo](https://github.com/<your-username>/<your-adf-repo>)

## What This Repo Covers
- **Medallion Architecture:** Reusable PySpark notebooks moving data across **Bronze**, **Silver**, and **Gold** Delta tables using Source-to-Target Mapping (STTM).
- **Governance:** Tables managed through **Unity Catalog**.
- **Consumption:** Databricks AI/BI dashboard and natural-language querying via **Databricks Genie**.

## Lakehouse Flow

[ADLS Gen2 Landing] ──▶ [Bronze] ──▶ [Silver] ──▶ [Gold] ──▶ [Unity Catalog]
                                                                    │
                                                     ┌──────────────┴──────────────┐
                                              [AI/BI Dashboard]             [Databricks Genie]
