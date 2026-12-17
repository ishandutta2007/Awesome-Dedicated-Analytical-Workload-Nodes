# Awesome-Dedicated-Analytical-Workload-Nodes

## Top Dedicated Analytical Workload Nodes Ecosystem



**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on Dedicated OLAP Compute Nodes, Real-Time Analytical Engines, Workload Isolation, Columnar Storage & HTAP Read Replicas*  

**Last updated: December 2026**



This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Dedicated Analytical Workload Nodes**. These tools isolate heavy Business Intelligence (BI), ad-hoc reporting, and real-time OLAP queries from mission-critical operational (OLTP) transactions using dedicated read-only analytics nodes, vectorized columnar execution engines, MPP (Massively Parallel Processing) compute clusters, real-time indexing, and decoupled storage-compute architectures.



**Examples** include MongoDB Analytics Node, ClickHouse Cloud, Snowflake, BigQuery, Redshift, Firebolt, Rockset, Tinybird, MotherDuck, and StarRocks (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, high-concurrency OLAP databases, vectorized SQL query engines, PostgreSQL/MySQL analytical extensions, and real-time analytics nodes — ideal for data engineers, DBAs, analytics architects, and backend teams.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## Table of Contents

- [SaaS/Hosted Platforms](#saashosted-platforms)

- [Open-Source GitHub Projects](#open-source-github-projects)

- [How to Contribute](#how-to-contribute)

- [Disclaimer](#disclaimer)



## SaaS/Hosted Platforms

| Product | Description | Starting Pricing | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Google BigQuery](https://google.com)** | Serverless, petabyte-scale enterprise data warehouse offering dedicated slot reservations and workload isolation for high-concurrency BI and ML analytics. | $6.25 per TiB scanned (on-demand) | Free forever: 1 TiB/month query processing + 10 GiB/month active storage | ~$3.22T–$3.54T market cap (~$471.1B TTM revenue) |
| **[Amazon Redshift](https://amazon.com)** | Cloud-native MPP data warehouse supporting RA3 nodes with managed storage and Concurrency Scaling clusters to isolate unpredictable analytical read workloads. | $0.25/hr (`dc2.large` provisioned) or $1.50/hr min (4 RPUs Serverless at $0.375/RPU-hr) | 90-day free trial with $300 Serverless credits (or 750 hrs/mo `dc2.large` for 2 months) | ~$2.71T market cap (~$797.5B TTM revenue) |
| **[Rockset (OpenAI / Real-Time Indexing)](https://rockset.com)** | Real-time search and analytics cloud engine built on Converged Indexing (row, column, and inverted indexes) for millisecond-latency analytical queries over live operational streams. | Discontinued as standalone SaaS (acquired by OpenAI in June 2024; internalized) | No public free tier or trial (standalone service sunsetted) | ~$1.25T valuation (~$35B–$40B+ est. annual revenue) |
| **[Snowflake](https://snowflake.com)** | Cloud data platform utilizing independent, auto-scaling Virtual Warehouses (dedicated MPP compute clusters) to isolate BI, ETL, and data science workloads over shared storage. | $2.00 per credit (Standard Edition on-demand, AWS US East) | 30-day free trial with $400 in usage credits (no credit card required) | ~$94B–$99B market cap (~$4.68B FY26 revenue) |
| **[ClickHouse Cloud](https://clickhouse.com)** | Serverless, cloud-native OLAP database service separating storage and compute to deliver sub-second analytical aggregations over petabytes of streaming and batch data. | ~$44–$50+/month (Basic Tier, usage-based scaling to zero) | 30-day free trial with $300 in usage credits | $25B valuation (Series E, Dec 2026) |
| **[MongoDB Atlas Dedicated Analytics Nodes](https://mongodb.com)** | Dedicated, non-electable replica set nodes in MongoDB Atlas isolated specifically for heavy BI queries, aggregation pipelines, and reporting workloads without impacting primary OLTP latency. | ~$8–$30/month (Flex Tier) or $0.08/hr (~$58/month, Dedicated M10+) | Free forever (M0): 512 MB storage, shared RAM/vCPU, 500 connections, 100 ops/sec | ~$20.7B–$21.2B market cap (~$2.46B FY26 revenue) |
| **[MotherDuck](https://motherduck.com)** | Serverless cloud analytics platform powered by DuckDB enabling hybrid local-and-cloud SQL execution with dedicated per-user analytical compute instances. | $250/month base (Business Plan) | Free forever (Lite): 3 users, 10 GB storage, 10 compute hours/month | ~$400M+ valuation (Series B+) |
| **[StarRocks Cloud (CelerData)](https://celerdata.com)** | Managed cloud lakehouse analytics platform built on StarRocks delivering low-latency, high-concurrency multi-table joins directly on Apache Iceberg, Hudi, and Delta Lake. | Usage-based CCU billing (CelerData Cloud Units via AWS Marketplace) | Free forever Developer Tier (1 FE + 1 BE node) + 30-day unlimited-node free trial | ~$250M–$500M valuation (Series B, Jun 2026) |
| **[Tinybird](https://tinybird.co)** | Real-time data platform built on ClickHouse that lets developers ingest high-velocity event streams and expose low-latency analytical SQL queries as instant REST APIs. | ~$25/month (Developer Plan, 3 vCPUs, 25 GB storage) | Free forever: 0.5 vCPU, 300 vCPU hrs/mo, 10 GB storage, 1,000 req/day, 10 QPS | ~$240M valuation (Series B) |
| **[Firebolt](https://firebolt.io)** | Cloud data warehouse engineered for sub-second, customer-facing analytics using decoupled engines, sparse indexing, and vectorized query execution. | $1.00/hour compute + $0.0264/GB-month storage (per-second billing) | Free trial with $200 in usage credits (no permanent free tier) | ~$164M acquisition price by MongoDB (Nov 2026; peak $1.4B in 2022) |



## Open-Source GitHub Projects



- **[ClickHouse](https://github.com)**  

  Flagship open-source column-oriented OLAP database management system built in C++ featuring vectorized query execution, SIMD acceleration, and extreme compression for real-time analytics.



- **[StarRocks](https://github.com)**  

  High-performance open-source MPP analytical database with a native vectorized engine, cost-based optimizer (CBO), and real-time primary-key updates for sub-second OLAP and lakehouse queries.



- **[Apache Doris](https://github.com)**  

  Easy-to-operate, high-concurrency open-source MPP real-time data warehouse supporting sub-second point lookups, complex joins, and federated lakehouse querying.



- **[Apache Druid](https://github.com)**  

  Distributed, real-time analytical data store designed for sub-second OLAP queries, time-series slicing and dicing, and high-concurrency user-facing dashboards over Kafka and object stores.



- **[Apache Pinot](https://github.com)**  

  Real-time distributed OLAP datastore originally created at LinkedIn using Star-Tree and inverted indexes to serve ultra-low-latency, high-QPS user-facing analytics.



- **[DuckDB](https://github.com)**  

  Fast, embeddable, zero-dependency in-process OLAP database management system featuring a vectorized execution engine for local analytical nodes and Parquet/S3 querying.



- **[Trino](https://github.com)**  

  Distributed, high-concurrency MPP SQL query engine designed to run fast interactive analytical queries across heterogeneous data lakes (Iceberg, Delta, Hive) and operational databases.



- **[Presto (PrestoDB)](https://github.com)**  

  Open-source distributed SQL query engine originated at Meta for running interactive analytical workloads at petabyte scale across decoupled storage systems.



- **[pg_analytics / ParadeDB](https://github.com)**  

  Open-source PostgreSQL extension powered by Rust, Tantivy, and Apache DataFusion that transforms Postgres read replicas into dedicated search and analytical OLAP nodes.



- **[pg_duckdb](https://github.com)**  

  Official open-source PostgreSQL extension embedding DuckDB's vectorized columnar engine directly inside Postgres to accelerate analytical queries on read replicas.



- **[TimescaleDB](https://github.com)**  

  Open-source time-series and analytical SQL database built on PostgreSQL featuring automatic hypertable partitioning, continuous aggregates, and columnar compression.



- **[Citus (PostgreSQL Distributed)](https://github.com)**  

  Open-source PostgreSQL extension that transforms Postgres into a distributed MPP database by sharding tables across worker nodes for parallel analytical aggregations.



- **[Apache DataFusion](https://github.com)**  

  Extensible, high-performance open-source query execution framework written in Rust using Apache Arrow's in-memory columnar format to build custom analytical compute nodes.



- **[Velox (Meta)](https://github.com)**  

  Unified open-source C++ vectorized database acceleration library powering analytical execution engines in Presto, Apache Spark (Gluten), and PyTorch data pipelines.



- **[QuestDB](https://github.com)**  

  High-throughput open-source time-series and analytical database built in Java and zero-GC C++ using column-oriented storage and SIMD instructions for ultra-fast ingestion and SQL queries.



- **[VictoriaMetrics](https://github.com)**  

  Fast, cost-effective open-source time-series database and monitoring analytical node capable of ingesting and querying millions of metrics per second with minimal RAM.



- **[GreptimeDB](https://github.com)**  

  Cloud-native, distributed open-source time-series and analytical database written in Rust supporting SQL, PromQL, and object-storage-backed compute nodes.



- **[Apache Kylin](https://github.com)**  

  Open-source distributed analytical engine providing pre-computed OLAP multidimensional cubes and sub-second SQL query responses over massive Hadoop and Spark datasets.



- **[Hydra (Columnar Postgres)](https://github.com)**  

  Open-source PostgreSQL extension adding vectorized columnar storage and parallel analytical execution to standard Postgres instances for dedicated reporting nodes.



- **[Cube (Cube Core)](https://github.com)**  

  Open-source semantic layer and pre-aggregation caching engine sitting in front of analytical nodes to accelerate BI queries and enforce consistent metrics across tools.



### Additional Strong Open-Source Options



- **[Apache Impala](https://github.com)** — Native C++ MPP SQL query engine for Apache Hadoop and Apache Iceberg delivering low-latency interactive analytics.

- **[MonetDB](https://github.com)** — Pioneering open-source column-store relational database management system designed for high-speed analytical and data mining workloads.

- **[Manticore Search](https://github.com)** — Fast open-source C++ search and columnar analytical engine serving as a lightweight alternative to Elasticsearch for log and event analytics.

- **[Quickwit](https://github.com)** — Cloud-native open-source search and log analytics engine written in Rust designed to execute sub-second queries directly on Amazon S3 and object storage.

- **[Apache Arrow Flight SQL](https://github.com)** — High-performance wire protocol for transferring columnar analytical result sets between dedicated compute nodes and BI clients without serialization bottlenecks.
