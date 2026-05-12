---
name: "Real-time Data Pipelines Mastery"
description: "Deep research on ETL/ELT, CDC, stream processing, and data pipeline architecture for interview prep"
---

# Real-time Data Pipelines Mastery

Deep research on data pipeline concepts, tools, and architecture for data engineering interview preparation.

---

## 📚 Books & Free PDFs

- [Kafka: The Definitive Guide (2nd Ed) — Confluent Free Resource](https://www.confluent.io/resources/ebook/kafka-the-definitive-guide/) — Official free ebook from Confluent engineers covering Kafka design, reliability, APIs, and production deployment
- [Kafka: The Definitive Guide PDF — Free Computer Books](https://freecomputerbooks.com/Kafka-The-Definitive-Guide-Real-Time-Data-and-Stream-Processing-at-Scale.html) — Direct link to the free PDF version
- [Data Pipelines Pocket Reference — O'Reilly](https://www.oreilly.com/library/view/data-pipelines-pocket/9781492087823/) — Comprehensive reference covering Airflow DAGs, orchestration, ELT pipelines, sensors, and advanced configurations
- [Understanding ETL: Data Pipelines for Modern Data Architectures (Early Release) — DOKUMEN.PUB](https://dokumen.pub/understanding-etl-data-pipelines-for-modern-data-architectures-early-release-9781098159252.html) — Covers CDC, staging, streaming methods, message services, declarative vs imperative solutions
- [ETL Data Pipelines Demystified 2026 — Amazon](https://www.amazon.com/Data-Pipelines-Demystified-2026-Architectures/dp/B0GTF92RHG) — Modern ETL/ELT architecture guide covering Airflow, dbt, Spark, and pipeline design patterns
- [Top 10 Data Engineering Books — Understanding Data](https://understandingdata.com/posts/top-10-data-engineering-books/) — Curated list with reviews including Python data engineering and pipeline books
- [The 3 Best Data Pipeline Books — Solutions Review](https://solutionsreview.com/data-integration/the-best-data-pipeline-books/) — Editor-selected pipeline books based on Amazon reviews and business value
- [5 Books for Data Engineers — Towards Data Science](https://towardsdatascience.com/5-books-for-data-engineers-f174bc1e7906/) — Includes "Rebuilding Reliable Data Pipelines Through Modern Tools" by Ted Malaska

---

## 🔄 ETL vs ELT — Data Transformation Patterns

- [Data Pipeline Architecture: ETL, ELT, and Streaming Patterns — Calmops](https://calmops.com/software-engineering/data-pipeline-architecture-etl-elt-streaming/) — Comprehensive guide covering ETL vs ELT trade-offs, modern architectures, Airflow, Kafka, dbt
- [ETL Frameworks in 2026 for Future-Proof Data Pipelines — Integrate.io](https://www.integrate.io/blog/etl-frameworks-in-2025-designing-robust-future-proof-data-pipelines/) — Key principles for building effective, scalable ETL frameworks
- [Understanding ETL vs ELT — Key Differences](https://www.integrate.io/blog/understanding-etl-vs-elt-key-differences/) — When to use ETL vs ELT with cloud data warehouse considerations
- [dbt (Data Build Tool) Tutorial — Start Data Engineering](https://www.startdataengineering.com/post/dbt-data-build-tool-tutorial/) — Hands-on ELT project simulation using dbt
- [DBT ETL: Learn How It Works for Building Data Pipelines — Portable.io](https://portable.io/learn/dbt-etl) — How dbt handles ETL/ELT with data modeling, validation, and version control
- [Wikipedia: Data Build Tool](https://en.wikipedia.org/wiki/Data_build_tool) — Analytics engineering transformation in ELT workflows
- [DBT Beginner’s Guide 2026 — Data Engineer Academy](https://dataengineeracademy.com/blog/dbt-tool-beginners-guide/) — dbt project setup, SQL transformations, and configurations
- [Mastering dbt: Data Transformation & ETL Pipelines — Orchestra](https://community.getorchestra.io/dbt/mastering-dbt-data-transformation-etl-pipelines/)

---

## 🔍 Change Data Capture (CDC)

- [Debezium — Official Site](https://debezium.io/) — Open source distributed CDC platform; monitor your databases and apps can respond to all inserts, updates, and deletes
- [Debezium GitHub Repository](https://github.com/debezium/debezium) — Official open source CDC for MySQL, PostgreSQL, MongoDB, SQL Server, Db2, Oracle
- [Apache Flink CDC — GitHub](https://github.com/apache/flink-cdc) — Streaming data integration tool that supports CDC sources with on-the-fly transformations, routing, filtering
- [PostgreSQL Change Data Capture Using Debezium — GitHub (canertosuner)](https://github.com/canertosuner/postgresql-change-data-capture-using-debezium)
- [CDC with Debezium & PostgreSQL — GitHub (rbiedrawa)](https://github.com/rbiedrawa/cdc-postgres) — Docker Compose demo for full CDC infrastructure (Kafka Connect, Debezium, PostgreSQL)
- [CDC-MySQL-Debezium-PostgreSQL — GitHub (amanlonare)](https://github.com/AmanLonare/CDC-MySQL-Debezium-PostgreSQL) — Streaming changes from MySQL to PostgreSQL in near real-time
- [Change Data Capture Architecture Using Debezium, Postgres, and Kafka — DZone](https://dzone.com/articles/change-data-capture-architecture-using-debezium-po) — Guide using Debezium, PostgreSQL, and Azure Event Hubs (Kafka)
- [Postgres Change Data Capture Using Debezium — GitHub (jessepinkman9900)](https://github.com/jessepinkman9900/postgres-cdc)
- [Change Data Capture with Debezium & PostgreSQL — PoC GitHub (.NET)](https://github.com/sezRR/poc-cdc-debezium-dotnet-postgres)
- [CDC with Debezium and PostgreSQL — GitHub (Limookiplimo)](https://github.com/Limookiplimo/Change-data-capture)

---

## ⚡ Stream Processing

- [Apache Flink vs Kafka Streams vs Spark Structured Streaming — OneHouse](https://www.onehouse.ai/blog/apache-spark-structured-streaming-vs-apache-flink-vs-apache-kafka-streams-comparing-stream-processing-engines) — Detailed side-by-side comparison of the three major engines
- [A Side-by-Side Comparison of Apache Spark and Apache Flink — AWS Big Data Blog](https://aws.amazon.com/blogs/big-data/a-side-by-side-comparison-of-apache-spark-and-apache-flink-for-common-streaming-use-cases/) — When to use Spark vs Flink with practical use cases
- [Stream Processing Tools Compared: Flink, Kafka Streams, Spark — Streamkap](https://streamkap.com/resources-and-guides/stream-processing-tools-compared) — TL;DR: Flink leads for stateful processing, Kafka Streams for Kafka-native apps, Spark for existing Spark teams
- [Spark Streaming vs Apache Flink: Modern Stream Processing Compared — Confluent](https://www.confluent.io/compare/spark-streaming-vs-flink/) — Exactly-once semantics, recovery, micro-batch vs continuous processing
- [The Stream Processing Showdown: Kafka Streams vs Flink vs Spark — Medium](https://medium.com/@balaji.rajan.ts/the-stream-processing-showdown-kafka-streams-vs-flink-vs-spark-99736ad2de76) — Design philosophies, deployment models, and optimal use cases
- [Real-time Data Processing: Flink vs Spark vs Kafka Streams — ZuniWeb](https://zuniweb.com/blog/real-time-data-processing-frameworks-flink-vs-spark-structured-streaming-vs-kafka-streams/) — Latency goals, windowing needs, state management complexity
- [Comparing Apache Flink and Spark for Modern Stream Data Processing — Decodable](https://www.decodable.co/blog/comparing-apache-flink-and-spark-for-modern-stream-data-processing) — Unaligned checkpoints, idle streams, data skew handling
- [Data Pipelines & ETL — Apache Flink (Official Docs)](https://nightlies.apache.org/flink/flink-docs-master/docs/learn-flink/etl/) — Official Flink tutorial on implementing ETL pipelines
- [Real-time Data Architecture with Kafka, Flink, DW, K8s — GitHub](https://github.com/jorgermduarte/real-time-data-architecture-kafka-flink-dw-k8s) — Complete project demonstrating scalable real-time pipeline with Flink ETL to data warehouse
- [Data Pipeline Evolution: Batch to Streaming with Apache Flink — GitHub (Aiven Labs)](https://github.com/Aiven-Labs/data-pipeline-evolution-batch-streaming-apache-flink) — Step-by-step repo transforming batch pipeline to streaming in Flink
- [Building a Data Pipeline with Flink and Kafka — Baeldung](https://www.baeldung.com/kafka-flink-data-pipeline) — Tutorial with accompanying GitHub code
- [Real-time Data Pipeline: Kafka, Flink, Iceberg, Trino — GitHub](https://github.com/abeltavares/real-time-data-pipeline) — Complete pipeline with Kafka, Flink, Iceberg, MinIO, Superset
- [Stream Processing Guidelines and Examples — GitHub (raycad)](https://github.com/raycad/stream-processing) — Flink and Spark stream processing examples
- [Confluent Kafka Examples & Demos — GitHub](https://github.com/confluentinc/examples) — Official Confluent demos including cp-demo (end-to-end streaming ETL with ksqlDB)

---

## 🏗️ Pipeline Architecture Patterns

- [15 Data Pipeline Architecture Patterns Every Engineer Should Know — Medium](https://medium.com/@reliabledataengineering/15-data-pipeline-architecture-patterns-every-engineer-should-know-ef0cf67935cb) — Code examples for Lambda speed layer, batch/speed merge, and more
- [Understanding Different Data Pipeline Architectures: Lambda, Kappa, Medallion, Delta — Medium](https://medium.com/@georgemichaeldagogomaynard/understanding-different-data-pipeline-architectures-lambda-kappa-medallion-and-delta-5feb35a32c38) — Comprehensive comparison of major architectures
- [Lambda, Kappa, Delta Architectures for Data — SubraBytes](https://subrabytes.dev/dataarchitectures) — Visual breakdown of batch vs stream separation
- [Kappa Architecture Overview with CDC, Pipeline and Event Streaming — DZone](https://dzone.com/articles/applying-kappa-architecture-to-make-data-available) — Architectural overview with CDC integration
- [Kappa vs Lambda Architecture: A Complete Comparison — Chaos Genius](https://www.chaosgenius.io/blog/kappa-vs-lambda-architecture/)
- [Kappa Architecture: A Data Engineering Perspective — Medium](https://medium.com/towards-data-engineering/data-processing-architectures-lambda-vs-kappa-for-big-data-8cc9a7edeffd)
- [Lambda and Kappa Architecture — Medium](https://medium.com/@nydas/lambda-and-kappa-architecture-594c54d7c81f)
- [Lambda Architecture vs Kappa Architecture in System Design — GeeksforGeeks](https://www.geeksforgeeks.org/system-design/lambda-architecture-vs-kappa-architecture-in-system-design/)
- [15 Data Pipeline Architecture Patterns — Medium](https://medium.com/@reliabledataengineering/15-data-pipeline-architecture-patterns-every-engineer-should-know-ef0cf67935cb)
- [Kappa vs Lambda Architecture — nexocode](https://nexocode.com/blog/posts/lambda-vs-kappa-architecture/)
- [Lambda Architecture 101 — Chaos Genius](https://www.chaosgenius.io/blog/lambda-architecture/)
- [Medallion Architecture — Azure Databricks / Microsoft Learn](https://learn.microsoft.com/en-us/azure/databricks/lakehouse/medallion) — Bronze (raw), Silver (cleaned), Gold (business-ready) layers
- [What is Medallion Architecture — Databricks](https://www.databricks.com/blog/what-is-medallion-architecture)
- [Medallion Architecture for Data Lakes: Complete Guide — ML4Devs](https://www.ml4devs.com/what-is/medallion-architecture/)
- [Medallion Architecture: Bronze, Silver, Gold — Tacnode](https://tacnode.io/post/medallion-architecture)
- [Medallion Architecture 101 — Flexera](https://www.flexera.com/blog/finops/medallion-architecture/)
- [Implement Medallion Lakehouse Architecture in Fabric — Microsoft Learn](https://learn.microsoft.com/en-us/fabric/onelake/onelake-medallion-lakehouse-architecture)
- [Medallion Architecture Explained: Bronze Silver Gold — PipelinePulse](https://pipelinepulse.dev/medallion-architecture-explained/) — Production code for every layer
- [The Medallion Architecture — Dtyped](https://dtyped.com/demystifying-the-medallion-architecture/)
- [Understanding ETL Data Pipelines for Modern Data Architectures (ORM Whitepaper PDF)](https://zdntzuxuw3xqvcia.public.blob.vercel-storage.com/whitepapers/orm-uetl.pdf) — Free whitepaper on modern data pipeline architectures

---

## 🛠️ Data Pipeline Tools

### Stream Processing Engines
- [Apache Kafka](https://kafka.apache.org/) — Distributed event streaming platform
- [Apache Flink](https://flink.apache.org/) — Stateful stream processing with exactly-once semantics
- [Apache Spark Structured Streaming](https://spark.apache.org/docs/latest/structured-streaming-programming-guide.html) — Micro-batch stream processing on top of Spark SQL
- [Apache Kafka Streams](https://kafka.apache.org/documentation/streams/) — Lightweight client library for building streaming applications
- [Apache Beam](https://beam.apache.org/) — Unified model for batch and streaming data processing; runs on Flink, Spark, Kafka, Dataflow
- [Apache Pulsar](https://pulsar.apache.org/) — Distributed pub-sub and messaging system
- [Redpanda](https://redpanda.com/) — Kafka-compatible streaming platform

### Orchestration Tools
- [Apache Airflow](https://airflow.apache.org/) — Platform to programmatically author, schedule, and monitor workflows (DAGs)
- [Dagster](https://dagster.io/) — Data orchestration tool built around asset-based approach with strong testability and observability
- [Prefect](https://www.prefect.io/) — Workflow orchestration with dynamic flows, hybrid execution, and runtime control (circuit-breakers, SLA alerting)
- [Mage](https://www.mage.ai/) — Open-source data pipeline tool for ETL, transformation, and synchronization
- [Orchestration Showdown: Dagster vs Prefect vs Airflow — ZenML](https://www.zenml.io/blog/orchestration-showdown-dagster-vs-prefect-vs-airflow)
- [Data Pipeline Orchestration: Airflow vs Prefect vs Dagster — Calmops](https://calmops.com/data-engineering/data-pipeline-orchestration-airflow-prefect-dagster/)
- [Dagster vs Airflow: Feature Comparison — Dagster Blog](https://dagster.io/blog/dagster-airflow)
- [Dagster vs Prefect — Dagster.io](https://dagster.io/vs/dagster-vs-prefect)
- [Airflow vs Dagster vs Prefect: Detailed Comparison — RisingWave](https://risingwave.com/blog/airflow-vs-dagster-vs-prefect-a-detailed-comparison/)
- [Decoding Data Orchestration Tools — Free Agent Engineering](https://engineering.freeagent.com/2025/05/29/decoding-data-orchestration-tools-comparing-prefect-dagster-airflow-and-mage/)

### Data Integration / CDC
- [Debezium](https://debezium.io/) — Open source CDC for MySQL, PostgreSQL, MongoDB, SQL Server, Oracle, Db2
- [Apache Kafka Connect](https://kafka.apache.org/documentation/#connect) — Framework for connecting Kafka with external systems (sources and sinks)
- [Flink CDC Connectors](https://github.com/apache/flink-cdc) — Connectors for streaming data integration from databases

### Data Quality & Validation
- [Great Expectations](https://greatexpectations.io/) — Open source Python library for data validation, documentation, and profiling
- [Soda Data](https://www.soda.io/) — Data quality platform that monitors data health across your pipelines
- [dbt Tests](https://docs.getdbt.com/docs/build/tests) — Built-in testing framework within dbt for data transformation validation

---

## 🔒 Fault Tolerance & Exactly-Once Processing

- [An Overview of End-to-End Exactly-Once Processing in Apache Flink — Flink Blog](https://flink.apache.org/2018/02/28/an-overview-of-end-to-end-exactly-once-processing-in-apache-flink-with-apache-kafka-too/) — Two-phase commit protocol for exactly-once semantics; detailed Chandy-Lamport snapshot algorithm
- [Exactly-Once Semantics is Possible: Here's How Apache Kafka Does It — Confluent](https://www.confluent.io/blog/exactly-once-semantics-are-possible-heres-how-apache-kafka-does-it/) — Deep dive on Kafka's exactly-once implementation
- [How to Implement Flink Exactly-Once Processing — OneUptime](https://oneuptime.com/blog/post/2026-01-28-flink-exactly-once-processing/view) — Practical guide covering checkpointing, two-phase commit, Kafka integration
- [Exactly Once Semantics in Flink — Medium (@vamsiarchitect2020)](https://medium.com/@vamsiarchitect2020/exactly-once-semantics-in-flink-8cbb09011373) — Kafka producer configuration with `semantic=EXACTLY_ONCE`, consumer `ISOLATION_LEVEL_CONFIG`
- [How We (Almost) Achieve End-to-End Exactly-Once Processing with Flink — Medium/CodeX](https://medium.com/codex/how-we-almost-achieve-end-to-end-exactly-once-processing-with-flink-28d2c013b5c1) — Chandy-Lamport snapshots, two-phase commit, external system integration
- [Exactly-Once Semantics in Kafka — Conduktor](https://www.conduktor.io/glossary/exactly-once-semantics-in-kafka) — Flink's integration with Kafka transactional producers
- [Kafka Interview Questions (100+) — We Create Problems](https://www.wecreateproblems.com/interview-questions/kafka-interview-questions) — Advanced Kafka topics including exactly-once, message retention, replication, partition rebalancing
- [Top 50 Kafka Interview Questions — HiPeople](https://www.hipeople.io/interview-questions/kafka-interview-questions) — Kafka-Flink integration, fault-tolerance, exactly-once capabilities

---

## ✅ Data Quality & Validation

- [Great Expectations — Official](https://greatexpectations.io/) — Open source data validation framework with profiling, expectations, and documentation
- [Soda Data](https://www.soda.io/) — Data quality monitoring for pipelines; detects schema changes, nulls, freshness issues
- [dbt Tests — Official Docs](https://docs.getdbt.com/docs/build/tests) — Built-in singular and generic tests for data transformation quality
- [Data Quality Framework for Pipelines — Towards Data Science](https://towardsdatascience.com/data-quality-framework-data-pipelines-b3c2e8b1e0b5) — Principles for ensuring data quality at scale
- [Apache Griffin — Apache ML Pipelines](https://griffin.apache.org/) — Open source data quality solution from Apache for accuracy, timeliness, uniqueness, validity checks

---

## 🎓 Learning & Interview Prep

- [Kafka Interview Questions (100+) — We Create Problems](https://www.wecreateproblems.com/interview-questions/kafka-interview-questions) — Exactly-once, Kafka Streams, connectors, security (SSL, SASL), monitoring
- [Top 50 Kafka Interview Questions — HiPeople](https://www.hipeople.io/interview-questions/kafka-interview-questions) — Kafka-Flink integration, fault-tolerance, stream processing
- [Understanding ETL: Data Pipelines for Modern Data Architectures — DOKUMEN.PUB](https://dokumen.pub/understanding-etl-data-pipelines-for-modern-data-architectures-early-release-9781098159252.html) — Source/destination checklist, CDC, staging, ingestion frequency (batch/micro-batch/streaming)
- [Data Pipeline Architecture: ETL, ELT, Streaming — Calmops](https://calmops.com/software-engineering/data-pipeline-architecture-etl-elt-streaming/) — Modern pipeline design patterns for interviews
- [The Stream Processing Showdown — Medium](https://medium.com/@balaji.rajan.ts/the-stream-processing-showdown-kafka-streams-vs-flink-vs-spark-99736ad2de76) — Design philosophy comparison for interview discussions

---

## 🐙 GitHub Repos with Pipeline Examples

- [confluentinc/examples](https://github.com/confluentinc/examples) — Official Confluent Kafka examples including end-to-end streaming ETL with ksqlDB
- [jorgermduarte/real-time-data-architecture-kafka-flink-dw-k8s](https://github.com/jorgermduarte/real-time-data-architecture-kafka-flink-dw-k8s) — Kafka + Flink + K8s + Data Warehouse pipeline
- [Aiven-Labs/data-pipeline-evolution-batch-streaming-apache-flink](https://github.com/Aiven-Labs/data-pipeline-evolution-batch-streaming-apache-flink) — Batch → Streaming migration tutorial in Flink
- [abeltavares/real-time-data-pipeline](https://github.com/abeltavares/real-time-data-pipeline) — Kafka, Flink, Iceberg, Trino, MinIO, Superset stack
- [raycad/stream-processing](https://github.com/raycad/stream-processing) — Flink and Spark streaming examples
- [apache/flink-cdc](https://github.com/apache/flink-cdc) — CDC streaming data integration with Flink
- [debezium/debezium](https://github.com/debezium/debezium) — CDC platform source code
- [canertosuner/postgresql-change-data-capture-using-debezium](https://github.com/canertosuner/postgresql-change-data-capture-using-debezium)
- [rbiedrawa/cdc-postgres](https://github.com/rbiedrawa/cdc-postgres) — Docker Compose CDC infrastructure
- [amanlonare/CDC-MySQL-Debezium-PostgreSQL](https://github.com/AmanLonare/CDC-MySQL-Debezium-PostgreSQL)
- [amanlonare/CDC-MySQL-Debezium](https://github.com/amanlonare/CDC-MySQL-Debezium)
- [sezRR/poc-cdc-debezium-dotnet-postgres](https://github.com/sezRR/poc-cdc-debezium-dotnet-postgres) — .NET CDC consumer example
- [Limookiplimo/Change-data-capture](https://github.com/Limookiplimo/Change-data-capture)
- [melkhazen/Kafka-The-Definitive-Guide-2nd-Edition-pdf](https://github.com/melkhazen/Kafka-The-Definitive-Guide-2nd-Edition-pdf) — PDF of the Kafka Definitive Guide book