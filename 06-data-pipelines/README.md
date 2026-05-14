---
name: "Real-time Data Pipelines Mastery"
description: "Deep research on ETL/ELT, CDC, stream processing, and data pipeline architecture for interview prep"
---

# Real-time Data Pipelines Mastery

Comprehensive resources for data pipeline interview preparation covering ETL/ELT patterns, CDC, stream processing, and orchestration.

## Table of Contents

- [Books & Free PDFs](#books--free-pdfs)
- [ETL vs ELT](#etl-vs-elt)
- [Change Data Capture (CDC)](#change-data-capture-cdc)
- [Stream Processing](#stream-processing)
- [Pipeline Architecture Patterns](#pipeline-architecture-patterns)
- [Data Pipeline Tools](#data-pipeline-tools)
- [Fault Tolerance & Exactly-Once Processing](#fault-tolerance--exactly-once-processing)
- [Data Quality & Validation](#data-quality--validation)
- [Orchestration Tools](#orchestration-tools)
- [Learning Resources & GitHub Repos](#learning-resources--github-repos)

---

## Books & Free PDFs

### Free Official Documentation
- [Apache Flink Documentation](https://nightlies.apache.org/flink/flink-docs-master/docs/dev/table/sql/gettingstarted/) - Official Flink SQL and streaming docs
- [Apache Beam Programming Guide](https://beam.apache.org/documentation/programming-guide/) - Comprehensive Beam model guide
- [Spark Structured Streaming Programming Guide](https://spark.apache.org/docs/latest/structured-streaming-programming-guide.html) - Official Spark streaming docs
- [Kafka: The Definitive Guide (2nd Edition) - GitHub](https://github.com/melkhazen/Kafka-The-Definitive-Guide-2nd-Edition-pdf) - Free PDF of essential Kafka reference

### Recommended Books
- [Building ETL Pipelines with Python](https://www.oreilly.com/library/view/building-etl-pipelines/9781804615256/) - Packt/O'Reilly, 2023
- [Designing Data-Intensive Applications](https://dataintensive.net/) - Martin Kleppmann (essential for distributed systems concepts)
- [Streaming Systems](https://www.oreilly.com/library/view/streaming-systems/9781491983874/) - O'Reilly (covers Flink, Beam, SQL)

---

## ETL vs ELT

### Core Concepts
- **ETL (Extract, Transform, Load)**: Transform data before loading to destination
- **ELT (Extract, Load, Transform)**: Load raw data first, transform in destination warehouse
- ELT leverages cloud data warehouse compute for cheaper transformations
- ETL preferred when: data needs cleaning before loading, compliance requires filtering

### Learning Resources
- [What is ELT?](https://www.getdbt.com/blog/elt-pipeline) - dbt Labs guide
- [Building ETL Pipelines with dbt](https://www.getorchestra.io/guides/building-etl-pipelines-with-dbt-a-comprehensive-guide) - Comprehensive Orchestra guide
- [dbt Tutorial for Beginners](https://www.startdataengineering.com/post/dbt-data-build-tool-tutorial/) - Start Data Engineering tutorial

### Tools
- [dbt](https://www.getdbt.com/) - Data transformation in warehouses using SQL
- [Airbyte](https://airbyte.com/) - Open-source ELT platform
- [Fivetran](https://www.fivetran.com/) - Managed ELT/CDC platform

---

## Change Data Capture (CDC)

### What is CDC?
CDC captures database changes (INSERT, UPDATE, DELETE) and propagates them to downstream systems in real-time, enabling event-driven architectures without database coupling.

### Implementation Patterns

#### Log-Based CDC (Recommended)
- Reads database transaction log for changes
- No impact on source database performance
- Supports real-time replication with low latency
- **Tools**: Debezium, AWS DMS, Azure Data Factory

#### Trigger-Based CDC
- Uses database triggers to capture changes
- Simpler to implement but impacts performance
- Not recommended for high-volume systems

#### Polling-Based CDC
- Periodically queries source tables
- Misses changes between polling intervals
- Highest latency, lowest accuracy

### CDC Implementation Guides
- [How CDC Works - Confluent](https://www.confluent.io/blog/how-change-data-capture-works-patterns-solutions-implementation/) - Excellent comprehensive guide
- [The CDC Design Pattern - Luis Soares](https://medium.com/@luishrsoares/the-change-data-capture-cdc-design-pattern-fa8d3adc964f)
- [Debezium PostgreSQL Connector](https://debezium.io/documentation/reference/stable/connectors/postgresql.html) - Official docs
- [Postgres CDC with Debezium - Step by Step](https://blog.sequinstream.com/postgres-cdc-with-debezium-complete-step-by-step-tutorial/)

### Denormalization Patterns
- **Materialized View**: Pre-join tables in database (recommended for relational sources)
- **Outbox Pattern**: Separate table for events, avoids direct coupling
- **Stream Application**: Denormalize in Flink/Kafka Streams consumer

### Tools & Connectors
- [Debezium](https://debezium.io/) - Open-source CDC framework (Postgres, MySQL, MongoDB, etc.)
- [Debezium Server](https://debezium.io/documentation/reference/stable/debezium-server.html) - Lightweight CDC without Kafka Connect
- [Confluent CDC Connectors](https://docs.confluent.io/cloud/current/connectors/) - Managed cloud connectors
- [AWS DMS](https://aws.amazon.com/dms/) - AWS Database Migration Service

---

## Stream Processing

### Apache Kafka
- Distributed event streaming platform
- Durable message storage with retention
- Partitioned logs for parallelism
- Exactly-once semantics with transactions

**Resources:**
- [Kafka: The Definitive Guide](https://github.com/melkhazen/Kafka-The-Definitive-Guide-2nd-Edition-pdf) - Free PDF
- [Confluent Kafka Streams vs Spark](https://www.confluent.io/learn/kafka-streams-vs-spark/) - Comparison guide

### Apache Flink
- True streaming (no micro-batches)
- Exactly-once processing guarantees
- Sophisticated windowing (tumbling, sliding, session)
- SQL support via Table API
- Checkpointing with two-phase commit

**Resources:**
- [Flink Documentation](https://nightlies.apache.org/flink/flink-docs-master/)
- [Getting Started with Flink SQL](https://www.confluent.io/blog/getting-started-with-apache-flink-sql/)
- [Flink SQL Demo](https://flink.apache.org/2020/07/28/flink-sql-demo-building-an-end-to-end-streaming-application/)
- [Rock the JVM: Streaming SQL with Flink](https://rockthejvm.com/articles/streaming-sql-with-apache-flink-introduction)

### Apache Spark Structured Streaming
- Micro-batch processing (~100-500ms latency)
- Easier integration with Spark ecosystem
- Good for teams already using Spark
- Checkpoint-based recovery

**Resources:**
- [Structured Streaming Programming Guide](https://spark.apache.org/docs/latest/structured-streaming-programming-guide.html)
- [Databricks Streaming Tutorial](https://www.databricks.com/spark/getting-started-with-apache-spark/streaming)
- [Delta Lake Streaming Guide](https://delta.io/blog/structured-spark-streaming/)

### Apache Beam
- Unified batch/streaming model
- Write once, run on Flink/Spark/Dataflow/etc.
- PCollections, PTransforms, Pipeline concepts
- Excellent for portability across runners

**Resources:**
- [Beam Programming Guide](https://beam.apache.org/documentation/programming-guide/) - Official comprehensive guide
- [Beam at Google Cloud](https://docs.cloud.google.com/dataflow/docs/concepts/beam-programming-model)

### Comparison Matrix

| Feature | Flink | Spark Streaming | Kafka Streams | Beam |
|---------|-------|----------------|---------------|------|
| Processing Model | True Streaming | Micro-batch | True Streaming | Both |
| Latency | Low (~100ms) | ~100-500ms | Low (~100ms) | Runner-dependent |
| Exactly-Once | Yes (2PC) | Yes (checkpoint) | Yes (transactions) | Runner-dependent |
| SQL Support | Excellent | Limited | Via ksqlDB | Via runners |
| Complexity | High | Medium | Low | Medium |

---

## Pipeline Architecture Patterns

### Lambda Architecture
- **Batch Layer**: Processes historical data completely
- **Speed Layer**: Processes real-time streaming data
- **Serving Layer**: Merges results from both layers
- Pros: Handles both batch and streaming, fault-tolerant
- Cons: Complex, dual codebases, maintenance burden

### Kappa Architecture
- Single streaming pipeline for all data
- Uses ordered, replayable streams (Kafka)
- Simpler than Lambda, no batch/speed split
- Good for scenarios where streaming can handle all use cases

### Medallion Architecture (Lakehouse)
- **Bronze**: Raw ingested data (immutable)
- **Silver**: Cleaned, transformed data
- **Gold**: Business-level aggregates, analytics-ready

**Resources:**
- [Medallion Architecture - Azure Databricks](https://learn.microsoft.com/en-us/azure/databricks/lakehouse/medallion)
- [Medallion Architecture Guide](https://www.ml4devs.com/what-is/medallion-architecture/)
- [Bronze/Silver/Gold - Databricks Blog](https://medium.com/@speaktoharisudhan/bronze-silver-gold-build-reliable-data-pipelines-with-medallion-architecture-by-databricks-ce17201b7bee)

### Event-Driven Architecture
- Decoupled services via event streams
- CDC to liberate data from databases
- Stream processing for enrichment
- Event sourcing and CQRS patterns

---

## Data Pipeline Tools

### Stream Processing Engines
- [Apache Kafka](https://kafka.apache.org/) - Event streaming platform
- [Apache Flink](https://flink.apache.org/) - Stateful stream processing
- [Apache Spark](https://spark.apache.org/) - Unified analytics engine
- [Apache Beam](https://beam.apache.org/) - Portable batch/streaming
- [Kafka Streams](https://kafka.apache.org/documentation/streams/) - Lightweight stream processing library

### Ingestion & CDC
- [Debezium](https://debezium.io/) - Open-source CDC
- [Kafka Connect](https://docs.confluent.io/platform/current/connect/) - Integration framework
- [AWS DMS](https://aws.amazon.com/dms/) - Database migration

### Orchestration
- [Apache Airflow](https://airflow.apache.org/) - Widely used workflow orchestration
- [Prefect](https://www.prefect.io/) - Modern Python-based orchestration
- [Dagster](https://dagster.io/) - Asset-focused orchestration
- [Mage](https://www.mage.ai/) - Open-source data pipeline工具

**Comparison:**
- [Orchestration Showdown: Dagster vs Prefect vs Airflow](https://www.zenml.io/blog/orchestration-showdown-dagster-vs-prefect-vs-airflow)
- [Dagster vs Airflow](https://dagster.io/vs/dagster-vs-airflow)

### Data Transformation
- [dbt](https://www.getdbt.com/) - SQL-based transformation
- [Apache Spark](https://spark.apache.org/) - Large-scale data processing
- [DataFusion](https://datafusion.rs/) - Rust-based query engine

---

## Fault Tolerance & Exactly-Once Processing

### What is Exactly-Once?
Each event is processed exactly once, even with failures. Neither duplicates nor data loss occur.

### How Flink Achieves It
1. **Checkpointing**: Periodic snapshots of operator state and source offsets
2. **Barrier Alignment**: Coordinates checkpoints across parallel operators
3. **Two-Phase Commit**: Ensures atomic writes to external systems

**Key Article:** [An Overview of End-to-End Exactly-Once Processing in Apache Flink](https://flink.apache.org/2018/02/28/an-overview-of-end-to-end-exactly-once-processing-in-apache-flink-with-apache-kafka-too/)

### How Kafka Achieves It
1. **Idempotent Producers**: Eliminates duplicate sends
2. **Transactions**: Atomic writes across partitions
3. **Consumer Offsets**: Tracked in transaction logs

**Key Article:** [Exactly-Once Semantics is Possible: Here's How Apache Kafka Does it](https://www.confluent.io/blog/exactly-once-semantics-are-possible-heres-how-apache-kafka-does-it/)

### Implementation Patterns

#### Two-Phase Commit (2PC)
1. **Pre-commit**: Sink writes data and prepares transaction
2. **Commit**: Coordinator signals all participants to commit
3. **Abort**: If any participant fails, all roll back

#### Checkpoint-Based Recovery
1. Periodic snapshots stored in durable storage (S3, HDFS)
2. On failure, restore state from latest checkpoint
3. Resume processing from recorded offset

#### At-Least-Once with Idempotency
1. Allow duplicates, track processed IDs
2. Upsert logic handles duplicates idempotently
3. Simpler but may process some events twice

### Failure Handling
- **Restart Strategy**: Configurable retries with backoff
- **State Recovery**: Automatic restoration from checkpoints
- **Exactly-Once Sinks**: TwoPhaseCommitSinkFunction interface

---

## Data Quality & Validation

### Data Quality Frameworks
- [Great Expectations](https://greatexpectations.io/) - Python-based data validation
- [dbt Tests](https://www.getdbt.com/docs/build/tests) - Built-in data testing
- [Soda](https://www.soda.io/) - Data observability platform

### Testing Patterns

#### Schema Validation
- Enforce expected schema on ingestion
- Catch breaking changes early
- Use Great Expectations or dbt-expectations

#### Data Contract Testing
- Define expectations for data quality
- Fail pipeline on contract violations
- Monitor trends over time

#### dbt-expectations
```yaml
models:
  - name: dim_customers
    columns:
      - name: customer_id
        tests:
          - not_null
          - unique
      - name: status
        tests:
          - accepted_values: [active, inactive, pending]
```

### Best Practices
- Test at ingestion (Bronze layer)
- Validate transformations (Silver layer)
- Verify business logic (Gold layer)
- Automate testing in CI/CD pipelines

---

## Orchestration Tools

### Apache Airflow
- Most widely adopted orchestration tool
- DAG-based workflow definition
- Extensive operator ecosystem
- Steeper learning curve, task-centric

**Resources:**
- [Airflow Documentation](https://airflow.apache.org/docs/)
- [Astronomer Learn Airflow](https://www.astronomer.io/learn/)

### Prefect
- Python-native, modern interface
- Dynamic workflows with flow_runs
- Hybrid execution (cloud + local)
- Better for task orchestration

**Resources:**
- [Prefect Documentation](https://docs.prefect.io/)
- [Prefect Cloud](https://app.prefect.io/)

### Dagster
- Asset-centric approach (data assets, not tasks)
- Strong CI/CD integration
- Federated orchestration support
- Better for data platform teams

**Resources:**
- [Dagster Documentation](https://docs.dagster.org/)
- [Dagster vs Airflow](https://dagster.io/vs/dagster-vs-airflow)

### Comparison

| Feature | Airflow | Prefect | Dagster |
|---------|---------|---------|---------|
| Paradigm | Task-based | Flow-based | Asset-based |
| Language | Python | Python | Python |
| Deployment | Self-managed | Self-managed / Cloud | Self-managed / Cloud |
| Learning Curve | Steeper | Moderate | Moderate |
| Best For | Enterprise, many integrations | Cloud-native teams | Data platform teams |

---

## Learning Resources & GitHub Repos

### Curated Lists
- [Awesome Data Engineering](https://github.com/awesomelistsio/awesome-data-engineering) - Comprehensive curated list
- [awesome-data-engineering by igorbarinov](https://github.com/igorbarinov/awesome-data-engineering)
- [Data Engineering Collection](https://github.com/exajobs/data-engineering-collection)
- [Open Source Data Engineering](https://github.com/gunnarmorling/awesome-opensource-data-engineering)

### Practice Projects
- [20 GitHub Repos to Learn Data Engineering](https://medium.com/@reliabledataengineering/20-github-repos-to-learn-data-engineering-with-real-projects-f90ea6ed375e)
- [10 GitHub Repositories to Master Data Engineering](https://www.kdnuggets.com/10-github-repositories-to-master-data-engineering)

### Key Repositories
- [apache/beam](https://github.com/apache/beam) - Beam SDK
- [apache/spark](https://github.com/apache/spark) - Spark
- [debezium/debezium](https://github.com/debezium/debezium) - CDC connectors
- [apache/flink](https://github.com/apache/flink) - Flink

---

## Interview Study Guide

### Key Concepts to Master
1. **ETL vs ELT tradeoffs** - When to use each pattern
2. **CDC implementation** - Log-based vs trigger-based vs polling
3. **Stream processing semantics** - At-least-once vs exactly-once vs at-most-once
4. **Checkpointing internals** - How state recovery works
5. **Two-phase commit** - How end-to-end exactly-once is achieved
6. **Windowing** - Tumbling, sliding, session windows
7. **Late data handling** - Watermarks, triggers
8. **Schema evolution** - Backward/forward compatibility

### Common Interview Questions
- How would you design a real-time pipeline to process 1M events/second?
- Explain the difference between Flink and Spark streaming
- How do you ensure exactly-once processing in a Kafka-based pipeline?
- What are the tradeoffs between Lambda and Kappa architectures?
- How would you handle late-arriving data in a streaming application?
- Describe how you would implement CDC from a production database
- What is the two-phase commit protocol and when would you use it?
- How do you monitor data quality in a streaming pipeline?

---

## References Folder

See the `/references` folder for downloaded artifacts including:
- Flink architecture documentation
- Exactly-once processing guide
- Debezium CDC documentation
- dbt tutorial materials