# Awesome-Enterprise-Data-Engineering

## Top Enterprise Data Engineering Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Distributed Batch & Stream Processing, Pipeline Orchestration, SQL Data Transformation, ELT/CDC Ingestion, Open Lakehouse Formats & Data Quality Observability*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Data Engineering**. These platforms and frameworks automate end-to-end data pipelines—ingesting operational databases and SaaS APIs via ELT and Change Data Capture (CDC), orchestrating complex dependency DAGs and software-defined data assets, executing distributed Spark/Flink/SQL transformations, managing ACID lakehouse tables, and enforcing automated data quality contracts.



**Examples** include Databricks Data Engineering, Snowflake, dbt Cloud, Fivetran, Airbyte Cloud, Matillion, Talend (Qlik Talend Cloud), Informatica Intelligent Data Management Cloud (IDMC), Astronomer, and Dagster+ (Dagster Cloud) (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, pipeline orchestrators (Apache Airflow, Dagster, Prefect, Kestra, Mage), SQL/Python transformation engines (dbt Core, SQLMesh), ELT & CDC ingestion frameworks (Airbyte, dlt, Debezium, SeaTunnel), distributed processing engines (Apache Spark, Apache Flink, Polars, DuckDB), and data quality validators (Great Expectations, Soda Core) — ideal for data engineers, analytics engineers, data platform architects, and CDOs.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Databricks Data Engineering](https://databricks.com)** | Cloud lakehouse data engineering platform uniting Apache Spark, Delta Live Tables (DLT) declarative ETL pipelines, Photon vectorized compute, Unity Catalog, and Databricks Workflows. | From $0.069/DBU (Jobs/AI), $0.22/DBU (SQL Warehouse), $0.40/DBU (All-Purpose) + cloud VM costs | 14-day free trial (~$400 in platform/compute credits; underlying cloud VM costs still apply) | $236B valuation ($8B+ ARR) |
| **[Snowflake AI Data Cloud](https://snowflake.com)** | Managed cloud data platform offering Snowpark Python/Java/Scala pipelines, Dynamic Tables for declarative streaming transformations, Streams & Tasks, and Apache Iceberg support. | Standard Edition: $2.00/credit (Enterprise: $3.00/credit; storage ~$23/TB/mo) | 30-day free trial with $400 in usage credits | ~$100B–$105B market cap ($6B+ product revenue run-rate) |
| **[Qlik Talend Cloud (formerly Talend)](https://qlik.com)** | Enterprise data integration, quality, and governance suite combining visual ETL/ELT job design, API services, and automated data trust scoring across hybrid environments. | From ~$15,000+/year (Starter/Standard capacity-metered enterprise bundles) | 14-day free trial (no credit card required; core integration & shaping features) | ~$10B valuation ($1B–$1.5B annual revenue) |
| **[Informatica Intelligent Data Management Cloud (IDMC)](https://informatica.com)** | Enterprise cloud data management platform powered by CLAIRE AI offering high-scale ETL/ELT, Master Data Management (MDM), data catalog, and cloud application integration. | From ~$131,760/year (baseline 120 IPU/month AWS Marketplace enterprise bundle) | 30-day free trial for Cloud Data Integration & Real-Time Integration modules (corporate email required) | ~$7.6B–$7.9B market cap (~$1.6B–$1.7B annual revenue) |
| **[Fivetran](https://fivetran.com)** | Zero-maintenance automated ELT data movement service offering 500+ pre-built connectors with automated schema drift handling, incremental syncs, and log-based CDC. | ~$500 per million MAR (Standard tier; $5/mo minimum base charge per connection) | Free forever plan up to 500,000 MAR/month + 14-day account trial | $5.6B valuation ($300M+ ARR) |
| **[dbt Cloud](https://getdbt.com)** | Managed analytics engineering platform providing a cloud IDE, CI/CD slim builds, automated job scheduling, dbt Mesh cross-project governance, and a unified Semantic Layer. | Starter Plan: $100/developer seat/month (up to 5 seats, 15,000 model builds/mo) | Free forever Developer plan: 1 seat, 1 project, up to 3,000 successful model builds/month | $4.2B valuation ($100M+ ARR) |
| **[Airbyte Cloud](https://airbyte.com)** | Managed cloud ELT platform built on the open-source Airbyte connector catalog featuring a visual Connector Builder, AI-assisted schema mapping, and automated warehouse loading. | Standard Plan: $20/month (includes 5 credits / ~1 GB sync; $5 per extra credit) | 14-day free trial with 400 trial credits (no upfront credit card required) | $1.5B–$2B valuation (~$10M–$20M est. revenue) |
| **[Matillion Data Productivity Cloud](https://matillion.com)** | Cloud-native visual and code-optional data pipeline platform engineered to ingest, transform, and orchestrate high-volume workloads directly inside Snowflake, Databricks, BigQuery, and Redshift. | From ~$1,000/month ($12,000+/year) + cloud warehouse compute costs | 14-day free trial with 500 free trial credits (1–3 credits/task hour) | $1.5B valuation (~$90M–$93M annual revenue) |
| **[Astronomer (Astro)](https://astronomer.io)** | Enterprise commercial platform for Apache Airflow delivering managed cloud deployments, Astro Runtime optimizations, lineage observability, and CI/CD developer workflows. | Developer Plan: $0.35/hr per deployment + $0.13/hr worker compute (Team: $0.42/hr) | 14-day free trial with ~$20 in trial credits (no permanent free tier) | ~$775M–$778M primary valuation (tens of millions ARR) |
| **[Dagster+ (formerly Dagster Cloud)](https://dagster.io)** | Managed cloud orchestration platform built around software-defined data assets featuring serverless/hybrid execution, automated branch deployments, and built-in data lineage. | Solo Plan: $10/month base + $0.040/credit & $0.010/min serverless compute (Starter: $100/mo) | 30-day free trial on paid tiers (no permanent free cloud tier; OSS self-hosted is free) | $47M total funding raised (private; revenue/valuation undisclosed) |



## Open-Source GitHub Projects



- **[Apache Airflow (`apache/airflow`)](https://github.com)**  

  Flagship open-source platform for programmatically authoring, scheduling, and monitoring complex enterprise data engineering workflows as Python Directed Acyclic Graphs (DAGs).



- **[Dagster (`dagster-io/dagster`)](https://github.com)**  

  Modern, asset-centric open-source data orchestrator engineered for building, testing, and observing software-defined data assets, tables, and ML pipelines with native lineage and partitions.



- **[Prefect (`PrefectHQ/prefect`)](https://github.com)**  

  Developer-first open-source workflow orchestration framework in Python turning standard Python functions into observable, resilient data pipelines with automatic retries and dynamic task mapping.



- **[dbt Core (`dbt-labs/dbt-core`)](https://github.com)**  

  Industry-standard open-source analytics engineering transformation framework enabling teams to build modular SQL models, version-controlled macros, automated data tests, and lineage docs.



- **[SQLMesh (`TobikoData/sqlmesh`)](https://github.com)**  

  Next-generation open-source data transformation and modeling framework offering virtual data environments (zero-copy dev previews), column-level lineage, and automated incremental state tracking.



- **[Airbyte (`airbytehq/airbyte`)](https://github.com)**  

  Leading open-source ELT data integration platform offering 350+ containerized connectors, a low-code Connector Builder, and Python/Java CDK SDKs for custom API sources.



- **[dlt (`dlt-hub/dlt` - data load tool)](https://github.com)**  

  Lightweight, open-source Python library for building declarative, self-healing ELT pipelines with automatic schema inference, state checkpoints, and incremental loading into warehouses and lakes.



- **[Debezium (`debezium/debezium`)](https://github.com)**  

  Standard open-source distributed Change Data Capture (CDC) platform streaming row-level database transactions from PostgreSQL, MySQL, Oracle, SQL Server, and MongoDB into Kafka or lakehouses.



- **[Apache Spark (`apache/spark`)](https://github.com)**  

  Ubiquitous open-source distributed data processing engine for large-scale batch ETL, Spark SQL, structured streaming, and machine learning across Kubernetes and cloud clusters.



- **[Apache Flink (`apache/flink`)](https://github.com)**  

  Premier open-source stateful stream and batch processing engine delivering sub-second, exactly-once real-time data engineering pipelines and streaming SQL (`Flink CDC`).



- **[Apache Iceberg (`apache/iceberg`) & Delta Lake (`delta-io/delta`)](https://github.com)**  

  Foundational open-source lakehouse table formats bringing ACID transactions, time travel, schema/partition evolution, and multi-engine interoperability to Parquet object storage.



- **[DuckDB (`duckdb/duckdb`)](https://github.com)**  

  Blazing-fast, zero-dependency in-process analytical SQL OLAP engine revolutionizing single-node ETL, Parquet/Iceberg transformations, and local CI data pipeline testing.



- **[Polars (`pola-rs/polars`)](https://github.com)**  

  Ultra-fast, multi-threaded DataFrame library written in Rust and backed by Apache Arrow offering lazy query optimization and streaming execution far faster than traditional Pandas.



- **[Kestra (`kestra-io/kestra`)](https://github.com)**  

  Declarative, event-driven open-source orchestration and scheduling platform using YAML workflows and an intuitive UI to coordinate SQL, Python, dbt, Spark, and Airbyte jobs.



- **[Mage (`mage-ai/mage-ai`)](https://github.com)**  

  Modern open-source hybrid data pipeline tool combining an interactive notebook-style UI with modular Python/SQL/R blocks and production DAG scheduling.



- **[Apache NiFi (`apache/nifi`) & Apache Hop (`apache/hop`)](https://github.com)**  

  Enterprise open-source visual ETL and dataflow automation platforms providing drag-and-drop pipeline designers as open alternatives to Informatica, Talend, and Matillion.



- **[Apache SeaTunnel (`apache/seatunnel`)](https://github.com)**  

  High-performance, distributed open-source data integration engine engineered for massive-scale batch and real-time CDC synchronization across 100+ databases and lakehouses.



- **[Great Expectations (`great-expectations/great_expectations`)](https://github.com)**  

  Leading open-source data quality and validation framework enabling data engineers to codify automated schema, null, distribution, and freshness assertions in CI/CD and production pipelines.



- **[Soda Core (`sodadata/soda-core`)](https://github.com)**  

  Developer-friendly open-source data reliability CLI and Python library using human-readable YAML checks (`SodaCL`) to test data quality across SQL warehouses and Spark.



- **[OpenLineage & Marquez (`MarquezProject/marquez`)](https://github.com)**  

  CNCF open-source metadata standard and lineage server capturing run-level dataset lineage automatically from Airflow, Dagster, Spark, dbt, and Flink jobs.



### Additional Strong Open-Source Options
