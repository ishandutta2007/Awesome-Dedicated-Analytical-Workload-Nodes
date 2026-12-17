![Awesome Dedicated Analytical Workload Nodes Banner](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Dedicated-Analytical-Workload-Nodes/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Dedicated-Analytical-Workload-Nodes?style=flat-square&color=gold" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Dedicated-Analytical-Workload-Nodes/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🚀 Awesome Dedicated Analytical Workload Nodes

> **Curated List of SaaS/Commercial Cloud Data Warehouses & Open-Source OLAP / HTAP Engines**  
> *Focused on Dedicated OLAP Compute Nodes, Real-Time Analytical Engines, Workload Isolation, Columnar Storage & HTAP Read Replicas*  
> **Last updated: December 2026**

This repository tracks the leading **SaaS/commercial platforms** and **open-source GitHub projects** for **Dedicated Analytical Workload Nodes**. Modern data-intensive applications isolate heavy Business Intelligence (BI), ad-hoc SQL reporting, and real-time OLAP queries from mission-critical operational (OLTP) transactions using dedicated read-only analytics nodes, vectorized columnar execution engines, MPP (Massively Parallel Processing) compute clusters, real-time indexing, and decoupled storage-compute architectures.

Whether you are evaluating **MongoDB Analytics Nodes**, **ClickHouse Cloud**, **Snowflake**, **Google BigQuery**, **Amazon Redshift**, **DuckDB**, or **Polars**, this guide helps data engineers, DBAs, and analytics architects compare pricing, free tiers, company scale, and open-source community adoption.

---

## 📑 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS / Hosted Platforms](#️-saas--hosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [🤝 How to Contribute](#-how-to-contribute)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)
- [⚠️ Disclaimer](#️-disclaimer)

---

## 📊 Sector Overview & Market Dynamics

The global cloud data warehouse and dedicated analytical workload market is estimated at **$45B–$55B+ in 2026**, growing rapidly as enterprises decouple OLAP compute from OLTP databases and adopt real-time AI/agentic analytics. The sector is **moderately fragmented** rather than winner-take-all: hyperscalers (Google BigQuery, Amazon Redshift) and cloud-native giants (Snowflake) anchor enterprise workloads, while specialized real-time and embedded engines (ClickHouse, DuckDB/MotherDuck, Tinybird) capture high-growth developer and customer-facing analytics segments.

---

## ☁️ SaaS / Hosted Platforms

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

---

## 🛠️ Open-Source GitHub Projects

*Sorted by GitHub Stars_Count (descending). Click any Stars_Badge to view the repository's stargazers.*

- **[ClickHouse](https://github.com/ClickHouse/ClickHouse)** [![GitHub_Stars](https://img.shields.io/github/stars/ClickHouse/ClickHouse?style=social&color=white)](https://github.com/ClickHouse/ClickHouse/stargazers)  
  Flagship open-source column-oriented OLAP database management system built in C++ featuring vectorized query execution, SIMD acceleration, and extreme compression for real-time analytics.

- **[DuckDB](https://github.com/duckdb/duckdb)** [![GitHub_Stars](https://img.shields.io/github/stars/duckdb/duckdb?style=social&color=white)](https://github.com/duckdb/duckdb/stargazers)  
  Fast, embeddable, zero-dependency in-process OLAP database management system featuring a vectorized execution engine for local analytical nodes and Parquet/S3 querying.

- **[Polars](https://github.com/pola-rs/polars)** [![GitHub_Stars](https://img.shields.io/github/stars/pola-rs/polars?style=social&color=white)](https://github.com/pola-rs/polars/stargazers)  
  Lightning-fast DataFrame library and query engine written in Rust on top of Apache Arrow, enabling multi-threaded, lazy-evaluated analytical workloads on single nodes.

- **[TimescaleDB](https://github.com/timescale/timescaledb)** [![GitHub_Stars](https://img.shields.io/github/stars/timescale/timescaledb?style=social&color=white)](https://github.com/timescale/timescaledb/stargazers)  
  Open-source time-series and analytical SQL database built on PostgreSQL featuring automatic hypertable partitioning, continuous aggregates, and columnar compression.

- **[Cube (Cube Core)](https://github.com/cube-js/cube)** [![GitHub_Stars](https://img.shields.io/github/stars/cube-js/cube?style=social&color=white)](https://github.com/cube-js/cube/stargazers)  
  Open-source semantic layer and pre-aggregation caching engine sitting in front of analytical nodes to accelerate BI queries and enforce consistent metrics across tools.

- **[VictoriaMetrics](https://github.com/VictoriaMetrics/VictoriaMetrics)** [![GitHub_Stars](https://img.shields.io/github/stars/VictoriaMetrics/VictoriaMetrics?style=social&color=white)](https://github.com/VictoriaMetrics/VictoriaMetrics/stargazers)  
  Fast, cost-effective open-source time-series database and monitoring analytical node capable of ingesting and querying millions of metrics per second with minimal RAM.

- **[QuestDB](https://github.com/questdb/questdb)** [![GitHub_Stars](https://img.shields.io/github/stars/questdb/questdb?style=social&color=white)](https://github.com/questdb/questdb/stargazers)  
  High-throughput open-source time-series and analytical database built in Java and zero-GC C++ using column-oriented storage and SIMD instructions for ultra-fast ingestion and SQL queries.

- **[Apache Arrow / Flight SQL](https://github.com/apache/arrow)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/arrow?style=social&color=white)](https://github.com/apache/arrow/stargazers)  
  Cross-language in-memory columnar format and Flight SQL wire protocol for transferring analytical result sets between dedicated compute nodes and BI clients without serialization bottlenecks.

- **[Presto (PrestoDB)](https://github.com/prestodb/presto)** [![GitHub_Stars](https://img.shields.io/github/stars/prestodb/presto?style=social&color=white)](https://github.com/prestodb/presto/stargazers)  
  Open-source distributed SQL query engine originated at Meta for running interactive analytical workloads at petabyte scale across decoupled storage systems.

- **[Apache Doris](https://github.com/apache/doris)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/doris?style=social&color=white)](https://github.com/apache/doris/stargazers)  
  Easy-to-operate, high-concurrency open-source MPP real-time data warehouse supporting sub-second point lookups, complex joins, and federated lakehouse querying.

- **[Apache Druid](https://github.com/apache/druid)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/druid?style=social&color=white)](https://github.com/apache/druid/stargazers)  
  Distributed, real-time analytical data store designed for sub-second OLAP queries, time-series slicing and dicing, and high-concurrency user-facing dashboards over Kafka and object stores.

- **[Trino](https://github.com/trinodb/trino)** [![GitHub_Stars](https://img.shields.io/github/stars/trinodb/trino?style=social&color=white)](https://github.com/trinodb/trino/stargazers)  
  Distributed, high-concurrency MPP SQL query engine designed to run fast interactive analytical queries across heterogeneous data lakes (Iceberg, Delta, Hive) and operational databases.

- **[Citus (PostgreSQL Distributed)](https://github.com/citusdata/citus)** [![GitHub_Stars](https://img.shields.io/github/stars/citusdata/citus?style=social&color=white)](https://github.com/citusdata/citus/stargazers)  
  Open-source PostgreSQL extension that transforms Postgres into a distributed MPP database by sharding tables across worker nodes for parallel analytical aggregations.

- **[StarRocks](https://github.com/StarRocks/starrocks)** [![GitHub_Stars](https://img.shields.io/github/stars/StarRocks/starrocks?style=social&color=white)](https://github.com/StarRocks/starrocks/stargazers)  
  High-performance open-source MPP analytical database with a native vectorized engine, cost-based optimizer (CBO), and real-time primary-key updates for sub-second OLAP and lakehouse queries.

- **[Manticore Search](https://github.com/manticoresoftware/manticoresearch)** [![GitHub_Stars](https://img.shields.io/github/stars/manticoresoftware/manticoresearch?style=social&color=white)](https://github.com/manticoresoftware/manticoresearch/stargazers)  
  Fast open-source C++ search and columnar analytical engine serving as a lightweight alternative to Elasticsearch for log and event analytics.

- **[Quickwit](https://github.com/quickwit-oss/quickwit)** [![GitHub_Stars](https://img.shields.io/github/stars/quickwit-oss/quickwit?style=social&color=white)](https://github.com/quickwit-oss/quickwit/stargazers)  
  Cloud-native open-source search and log analytics engine written in Rust designed to execute sub-second queries directly on Amazon S3 and object storage.

- **[OceanBase](https://github.com/oceanbase/oceanbase)** [![GitHub_Stars](https://img.shields.io/github/stars/oceanbase/oceanbase?style=social&color=white)](https://github.com/oceanbase/oceanbase/stargazers)  
  Enterprise-grade open-source distributed HTAP database supporting both high-concurrency OLTP and isolated OLAP analytical workloads within a single cluster.

- **[Apache DataFusion](https://github.com/apache/datafusion)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/datafusion?style=social&color=white)](https://github.com/apache/datafusion/stargazers)  
  Extensible, high-performance open-source query execution framework written in Rust using Apache Arrow's in-memory columnar format to build custom analytical compute nodes.

- **[pg_analytics / ParadeDB](https://github.com/paradedb/paradedb)** [![GitHub_Stars](https://img.shields.io/github/stars/paradedb/paradedb?style=social&color=white)](https://github.com/paradedb/paradedb/stargazers)  
  Open-source PostgreSQL extension powered by Rust, Tantivy, and Apache DataFusion that transforms Postgres read replicas into dedicated search and analytical OLAP nodes.

- **[GreptimeDB](https://github.com/GreptimeTeam/greptimedb)** [![GitHub_Stars](https://img.shields.io/github/stars/GreptimeTeam/greptimedb?style=social&color=white)](https://github.com/GreptimeTeam/greptimedb/stargazers)  
  Cloud-native, distributed open-source time-series and analytical database written in Rust supporting SQL, PromQL, and object-storage-backed compute nodes.

- **[Apache Pinot](https://github.com/apache/pinot)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/pinot?style=social&color=white)](https://github.com/apache/pinot/stargazers)  
  Real-time distributed OLAP datastore originally created at LinkedIn using Star-Tree and inverted indexes to serve ultra-low-latency, high-QPS user-facing analytics.

- **[Velox (Meta)](https://github.com/facebookincubator/velox)** [![GitHub_Stars](https://img.shields.io/github/stars/facebookincubator/velox?style=social&color=white)](https://github.com/facebookincubator/velox/stargazers)  
  Unified open-source C++ vectorized database acceleration library powering analytical execution engines in Presto, Apache Spark (Gluten), and PyTorch data pipelines.

- **[Apache Kylin](https://github.com/apache/kylin)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/kylin?style=social&color=white)](https://github.com/apache/kylin/stargazers)  
  Open-source distributed analytical engine providing pre-computed OLAP multidimensional cubes and sub-second SQL query responses over massive Hadoop and Spark datasets.

- **[pg_duckdb](https://github.com/duckdb/pg_duckdb)** [![GitHub_Stars](https://img.shields.io/github/stars/duckdb/pg_duckdb?style=social&color=white)](https://github.com/duckdb/pg_duckdb/stargazers)  
  Official open-source PostgreSQL extension embedding DuckDB's vectorized columnar engine directly inside Postgres to accelerate analytical queries on read replicas.

- **[Hydra (Columnar Postgres)](https://github.com/hydradatabase/hydra)** [![GitHub_Stars](https://img.shields.io/github/stars/hydradatabase/hydra?style=social&color=white)](https://github.com/hydradatabase/hydra/stargazers)  
  Open-source PostgreSQL extension adding vectorized columnar storage and parallel analytical execution to standard Postgres instances for dedicated reporting nodes.

- **[Apache Impala](https://github.com/apache/impala)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/impala?style=social&color=white)](https://github.com/apache/impala/stargazers)  
  Native C++ MPP SQL query engine for Apache Hadoop and Apache Iceberg delivering low-latency interactive analytics.

- **[MonetDB](https://github.com/MonetDB/MonetDB)** [![GitHub_Stars](https://img.shields.io/github/stars/MonetDB/MonetDB?style=social&color=white)](https://github.com/MonetDB/MonetDB/stargazers)  
  Pioneering open-source column-store relational database management system designed for high-speed analytical and data mining workloads.

---

## 🤝 How to Contribute

Contributions are welcome! Open a Pull Request to add or update entries. Please keep descriptions factual, include official links, and follow the existing formatting.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Dedicated-Analytical-Workload-Nodes&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Dedicated-Analytical-Workload-Nodes&type=date&legend=top-left)

---

## 💖 Support

Thank you for exploring **Awesome Dedicated Analytical Workload Nodes**! 🙏  
If you found this curated list helpful, please consider:
- ⭐ **Starring** this repository
- 🍴 **Forking** it to customize or contribute
- 📢 **Sharing** it with your data engineering and analytics team

☕ **[Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)**

---

## ⚠️ Disclaimer

Pricing, free tier limits, company valuations, and GitHub Stars_Counts are point-in-time estimates as of December 2026 and are subject to change. Always verify current terms on the official vendor or project websites.
