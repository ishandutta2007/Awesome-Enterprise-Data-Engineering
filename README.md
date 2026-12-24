![Awesome Enterprise Data Engineering Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a><a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Enterprise-Data-Engineering/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Enterprise-Data-Engineering?style=flat-square" alt="GitHub_Stars"/></a>
  <a href="https://github.com/ishandutta2007/Awesome-Enterprise-Data-Engineering/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome"/></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Enterprise Data Engineering

## 🏆 Top Enterprise Data Engineering Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on Distributed Batch & Stream Processing, Pipeline Orchestration, SQL Data Transformation, ELT/CDC Ingestion, Open Lakehouse Formats & Data Quality Observability*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Enterprise Data Engineering**. These platforms and frameworks automate end-to-end data pipelines—ingesting operational databases and SaaS APIs via ELT and Change Data Capture (CDC), orchestrating complex dependency DAGs and software-defined data assets, executing distributed Spark/Flink/SQL transformations, managing ACID lakehouse tables, and enforcing automated data quality contracts.

**Examples** include Databricks Data Engineering, Snowflake, dbt Cloud, Fivetran, Airbyte Cloud, Matillion, Qlik Talend Cloud, Informatica Intelligent Data Management Cloud (IDMC), Astronomer, and Dagster+ (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, pipeline orchestrators (Apache Airflow, Dagster, Prefect, Kestra, Mage), SQL/Python transformation engines (dbt Core, SQLMesh), ELT & CDC ingestion frameworks (Airbyte, dlt, Debezium, SeaTunnel, Meltano), distributed processing & query engines (Apache Spark, Apache Flink, Apache Kafka, Trino, Polars, DuckDB, RisingWave), lakehouse formats (Apache Iceberg, Delta Lake, Apache Hudi), and data quality validators (Great Expectations, Soda Core) — ideal for data engineers, analytics engineers, data platform architects, and CDOs.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [⭐ Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

## 📊 Sector Overview & Market Dynamics

The global Big Data & Data Engineering Services market is estimated at **$104B–$116B in 2026** (expanding at ~15–17% CAGR), driven by real-time lakehouse adoption and AI/ML data pipeline modernization. The sector exhibits a **hybrid structure**: **moderately concentrated at the core** around cloud hyperscalers and dominant lakehouse/warehouse platforms (such as Databricks and Snowflake), while remaining **highly fragmented across specialized tooling layers** (ingestion, orchestration, transformation, and data quality observability).

## ☁️ SaaS/Hosted Platforms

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

## 🛠️ Open-Source GitHub Projects

Sorted by GitHub Stars_Count (descending):

- **[Apache Airflow (`apache/airflow`)](https://github.com/apache/airflow)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/airflow?style=social&color=white)](https://github.com/apache/airflow/stargazers)  
  Flagship open-source platform for programmatically authoring, scheduling, and monitoring complex enterprise data engineering workflows as Python Directed Acyclic Graphs (DAGs).

- **[Apache Spark (`apache/spark`)](https://github.com/apache/spark)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/spark?style=social&color=white)](https://github.com/apache/spark/stargazers)  
  Ubiquitous open-source distributed data processing engine for large-scale batch ETL, Spark SQL, structured streaming, and machine learning across Kubernetes and cloud clusters.

- **[DuckDB (`duckdb/duckdb`)](https://github.com/duckdb/duckdb)** [![GitHub Repo stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  Blazing-fast, zero-dependency in-process analytical SQL OLAP engine revolutionizing single-node ETL, Parquet/Iceberg transformations, and local CI data pipeline testing.

- **[Polars (`pola-rs/polars`)](https://github.com/pola-rs/polars)** [![GitHub Repo stars](https://img.shields.io/github/stars/pola-rs/polars?style=social&color=white)](https://github.com/pola-rs/polars/stargazers)  
  Ultra-fast, multi-threaded DataFrame library written in Rust and backed by Apache Arrow offering lazy query optimization and streaming execution far faster than traditional Pandas.

- **[Apache Kafka (`apache/kafka`)](https://github.com/apache/kafka)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/kafka?style=social&color=white)](https://github.com/apache/kafka/stargazers)  
  Industry-standard distributed event streaming platform for high-throughput, fault-tolerant real-time data pipelines, event-driven architectures, and stream processing.

- **[Kestra (`kestra-io/kestra`)](https://github.com/kestra-io/kestra)** [![GitHub Repo stars](https://img.shields.io/github/stars/kestra-io/kestra?style=social&color=white)](https://github.com/kestra-io/kestra/stargazers)  
  Declarative, event-driven open-source orchestration and scheduling platform using YAML workflows and an intuitive UI to coordinate SQL, Python, dbt, Spark, and Airbyte jobs.

- **[Apache Flink (`apache/flink`)](https://github.com/apache/flink)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/flink?style=social&color=white)](https://github.com/apache/flink/stargazers)  
  Premier open-source stateful stream and batch processing engine delivering sub-second, exactly-once real-time data engineering pipelines and streaming SQL (`Flink CDC`).

- **[Prefect (`PrefectHQ/prefect`)](https://github.com/PrefectHQ/prefect)** [![GitHub Repo stars](https://img.shields.io/github/stars/PrefectHQ/prefect?style=social&color=white)](https://github.com/PrefectHQ/prefect/stargazers)  
  Developer-first open-source workflow orchestration framework in Python turning standard Python functions into observable, resilient data pipelines with automatic retries and dynamic task mapping.

- **[Airbyte (`airbytehq/airbyte`)](https://github.com/airbytehq/airbyte)** [![GitHub Repo stars](https://img.shields.io/github/stars/airbytehq/airbyte?style=social&color=white)](https://github.com/airbytehq/airbyte/stargazers)  
  Leading open-source ELT data integration platform offering 350+ containerized connectors, a low-code Connector Builder, and Python/Java CDK SDKs for custom API sources.

- **[Dagster (`dagster-io/dagster`)](https://github.com/dagster-io/dagster)** [![GitHub Repo stars](https://img.shields.io/github/stars/dagster-io/dagster?style=social&color=white)](https://github.com/dagster-io/dagster/stargazers)  
  Modern, asset-centric open-source data orchestrator engineered for building, testing, and observing software-defined data assets, tables, and ML pipelines with native lineage and partitions.

- **[dbt Core (`dbt-labs/dbt-core`)](https://github.com/dbt-labs/dbt-core)** [![GitHub Repo stars](https://img.shields.io/github/stars/dbt-labs/dbt-core?style=social&color=white)](https://github.com/dbt-labs/dbt-core/stargazers)  
  Industry-standard open-source analytics engineering transformation framework enabling teams to build modular SQL models, version-controlled macros, automated data tests, and lineage docs.

- **[Trino (`trinodb/trino`)](https://github.com/trinodb/trino)** [![GitHub Repo stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers)  
  Fast distributed SQL query engine for big data analytics across heterogeneous data sources including Iceberg, Delta Lake, Hive, PostgreSQL, and S3 data lakes.

- **[Debezium (`debezium/debezium`)](https://github.com/debezium/debezium)** [![GitHub Repo stars](https://img.shields.io/github/stars/debezium/debezium?style=social&color=white)](https://github.com/debezium/debezium/stargazers)  
  Standard open-source distributed Change Data Capture (CDC) platform streaming row-level database transactions from PostgreSQL, MySQL, Oracle, SQL Server, and MongoDB into Kafka or lakehouses.

- **[Great Expectations (`great-expectations/great_expectations`)](https://github.com/great-expectations/great_expectations)** [![GitHub Repo stars](https://img.shields.io/github/stars/great-expectations/great_expectations?style=social&color=white)](https://github.com/great-expectations/great_expectations/stargazers)  
  Leading open-source data quality and validation framework enabling data engineers to codify automated schema, null, distribution, and freshness assertions in CI/CD and production pipelines.

- **[Apache SeaTunnel (`apache/seatunnel`)](https://github.com/apache/seatunnel)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/seatunnel?style=social&color=white)](https://github.com/apache/seatunnel/stargazers)  
  High-performance, distributed open-source data integration engine engineered for massive-scale batch and real-time CDC synchronization across 100+ databases and lakehouses.

- **[Apache Iceberg (`apache/iceberg`)](https://github.com/apache/iceberg)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/iceberg?style=social&color=white)](https://github.com/apache/iceberg/stargazers)  
  High-performance open table format for huge analytic datasets bringing ACID transactions, time travel, hidden partitioning, and multi-engine interoperability to cloud object storage.

- **[RisingWave (`risingwavelabs/risingwave`)](https://github.com/risingwavelabs/risingwave)** [![GitHub Repo stars](https://img.shields.io/github/stars/risingwavelabs/risingwave?style=social&color=white)](https://github.com/risingwavelabs/risingwave/stargazers)  
  PostgreSQL-compatible distributed SQL streaming database designed for real-time event processing, incremental materialized views, and low-latency analytics.

- **[Delta Lake (`delta-io/delta`)](https://github.com/delta-io/delta)** [![GitHub Repo stars](https://img.shields.io/github/stars/delta-io/delta?style=social&color=white)](https://github.com/delta-io/delta/stargazers)  
  Open-source storage framework enabling reliable lakehouse architectures with ACID transactions, scalable metadata handling, and unified streaming/batch data processing.

- **[Mage (`mage-ai/mage-ai`)](https://github.com/mage-ai/mage-ai)** [![GitHub Repo stars](https://img.shields.io/github/stars/mage-ai/mage-ai?style=social&color=white)](https://github.com/mage-ai/mage-ai/stargazers)  
  Modern open-source hybrid data pipeline tool combining an interactive notebook-style UI with modular Python/SQL/R blocks and production DAG scheduling.

- **[Apache Hudi (`apache/hudi`)](https://github.com/apache/hudi)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/hudi?style=social&color=white)](https://github.com/apache/hudi/stargazers)  
  Streaming data lakehouse platform bringing record-level upserts, deletes, incremental data processing, and ACID transactions to cloud data lakes.

- **[Apache NiFi (`apache/nifi`)](https://github.com/apache/nifi)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/nifi?style=social&color=white)](https://github.com/apache/nifi/stargazers)  
  Enterprise open-source visual dataflow automation platform providing a drag-and-drop pipeline designer with data provenance and backpressure management.

- **[dlt (`dlt-hub/dlt`)](https://github.com/dlt-hub/dlt)** [![GitHub Repo stars](https://img.shields.io/github/stars/dlt-hub/dlt?style=social&color=white)](https://github.com/dlt-hub/dlt/stargazers)  
  Lightweight, open-source Python library for building declarative, self-healing ELT pipelines with automatic schema inference, state checkpoints, and incremental loading into warehouses and lakes.

- **[SQLMesh (`TobikoData/sqlmesh`)](https://github.com/TobikoData/sqlmesh)** [![GitHub Repo stars](https://img.shields.io/github/stars/TobikoData/sqlmesh?style=social&color=white)](https://github.com/TobikoData/sqlmesh/stargazers)  
  Next-generation open-source data transformation and modeling framework offering virtual data environments (zero-copy dev previews), column-level lineage, and automated incremental state tracking.

- **[Meltano (`meltano/meltano`)](https://github.com/meltano/meltano)** [![GitHub Repo stars](https://img.shields.io/github/stars/meltano/meltano?style=social&color=white)](https://github.com/meltano/meltano/stargazers)  
  Open-source DataOps platform for ELT+ pipelines built around the Singer ecosystem, enabling version-controlled, CLI-driven data integration and transformation workflows.

- **[Soda Core (`sodadata/soda-core`)](https://github.com/sodadata/soda-core)** [![GitHub Repo stars](https://img.shields.io/github/stars/sodadata/soda-core?style=social&color=white)](https://github.com/sodadata/soda-core/stargazers)  
  Developer-friendly open-source data reliability CLI and Python library using human-readable YAML checks (`SodaCL`) to test data quality across SQL warehouses and Spark.

- **[OpenLineage & Marquez (`MarquezProject/marquez`)](https://github.com/MarquezProject/marquez)** [![GitHub Repo stars](https://img.shields.io/github/stars/MarquezProject/marquez?style=social&color=white)](https://github.com/MarquezProject/marquez/stargazers)  
  CNCF open-source metadata standard and lineage server capturing run-level dataset lineage automatically from Airflow, Dagster, Spark, dbt, and Flink jobs.

- **[Apache Hop (`apache/hop`)](https://github.com/apache/hop)** [![GitHub Repo stars](https://img.shields.io/github/stars/apache/hop?style=social&color=white)](https://github.com/apache/hop/stargazers)  
  Metadata-driven, visual open-source data orchestration and ETL platform designed as a lightweight, modern alternative to legacy enterprise ETL suites.

## 🤝 How to Contribute

Contributions are welcome! Please open a Pull Request to add new enterprise data engineering platforms, update pricing/star details, or improve descriptions. Keep entries factual and link to official documentation or GitHub repositories.

## ⭐ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Enterprise-Data-Engineering&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Enterprise-Data-Engineering&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome Enterprise Data Engineering**! If you find this curated list helpful, please consider:
- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing improvements
- 📢 **Sharing** it with your data engineering team and community
- ☕ **[Sponsoring / Buying a Coffee on GitHub Sponsors](https://github.com/sponsors/ishandutta2007)**

## ⚠️ Disclaimer

Pricing, free tier limits, valuations, and revenue figures are compiled from publicly available sources and vendor documentation as of December 2026 and are subject to change. Always verify current pricing directly with the respective vendor.
