# AI-Native Data Engineering

*Agentic engineering with Claude Code: data platforms built with AI, for AI*

Commschool · 34 lectures · 68 hours · 17 weeks · online

This repository holds all course materials: slides, labs, homework and the shared infrastructure.
Start with [SETUP.md](SETUP.md) before lecture 2.

## How the course works

- **Agent-first.** You build with Claude Code from day one. You direct the agent, verify its work and own the result.
- **AI in every lecture.** Agentic development, AI inside pipelines, or data for AI.
- **Design without AI.** Every block ends with an Excalidraw design session. You design; the agent only critiques.
- **One system, all course.** Everything you build feeds the [final project](project/).

## Repository layout

```
blocks/NN-block-name/
  README.md              block overview + project checkpoint
  design/                Excalidraw diagrams from the design session
  NN-lecture-name/
    README.md            what we cover, materials, homework
    slides/
    lab/
infra/                   shared Docker Compose stack (built during the course)
project/                 final project spec and rubric
```

## Lectures

| # | Lecture |
| --- | --- |
| **Block 0** | **[AI-Native Setup](blocks/00-ai-native-setup/)** |
| 01 | [Data Engineering in the AI Era](blocks/00-ai-native-setup/01-data-engineering-in-the-ai-era/) |
| 02 | [Claude Code: Setup and Workflow](blocks/00-ai-native-setup/02-claude-code-setup-and-workflow/) |
| 03 | [Agentic Engineering Discipline](blocks/00-ai-native-setup/03-agentic-engineering-discipline/) |
| **Block 1** | **[Distributed Systems](blocks/01-distributed-systems/)** |
| 04 | [Distributed Systems Fundamentals](blocks/01-distributed-systems/04-distributed-systems-fundamentals/) |
| 05 | [Replication and Partitioning](blocks/01-distributed-systems/05-replication-and-partitioning/) |
| 06 | [Consistency, Time and Coordination](blocks/01-distributed-systems/06-consistency-time-and-coordination/) |
| 07 | [Consensus: Paxos and Raft](blocks/01-distributed-systems/07-consensus-paxos-and-raft/) |
| **Block 2** | **[Storage and Compute Fundamentals](blocks/02-storage-and-compute-fundamentals/)** |
| 08 | [File Formats: Parquet, Avro, Arrow](blocks/02-storage-and-compute-fundamentals/08-file-formats-parquet-avro-arrow/) |
| 09 | [Embedded Analytics and Query Execution (DuckDB)](blocks/02-storage-and-compute-fundamentals/09-embedded-analytics-and-query-execution/) |
| **Block 3** | **[PostgreSQL](blocks/03-postgresql/)** |
| 10 | [PostgreSQL Internals](blocks/03-postgresql/10-postgresql-internals/) |
| 11 | [Advanced SQL and Performance](blocks/03-postgresql/11-advanced-sql-and-performance/) |
| 12 | [Replication and Change Data Capture](blocks/03-postgresql/12-replication-and-change-data-capture/) |
| **Block 4** | **[Kafka and Streaming](blocks/04-kafka-and-streaming/)** |
| 13 | [Kafka Architecture](blocks/04-kafka-and-streaming/13-kafka-architecture/) |
| 14 | [Producers, Consumers and Delivery Semantics](blocks/04-kafka-and-streaming/14-producers-consumers-and-delivery-semantics/) |
| 15 | [Schemas, Contracts and the Kafka Ecosystem](blocks/04-kafka-and-streaming/15-schemas-contracts-and-the-kafka-ecosystem/) |
| 16 | [Stream Processing](blocks/04-kafka-and-streaming/16-stream-processing/) |
| **Block 5** | **[ClickHouse](blocks/05-clickhouse/)** |
| 17 | [ClickHouse Architecture and Table Engines](blocks/05-clickhouse/17-clickhouse-architecture-and-table-engines/) |
| 18 | [Real-Time Ingestion and Materialized Views](blocks/05-clickhouse/18-real-time-ingestion-and-materialized-views/) |
| 19 | [Distributed ClickHouse and Performance](blocks/05-clickhouse/19-distributed-clickhouse-and-performance/) |
| **Block 6** | **[Orchestration and Transformation](blocks/06-orchestration-and-transformation/)** |
| 20 | [Airflow Architecture](blocks/06-orchestration-and-transformation/20-airflow-architecture/) |
| 21 | [Pipeline Design with Airflow](blocks/06-orchestration-and-transformation/21-pipeline-design-with-airflow/) |
| 22 | [Airflow in Production](blocks/06-orchestration-and-transformation/22-airflow-in-production/) |
| 23 | [Data Modeling and the Transformation Layer](blocks/06-orchestration-and-transformation/23-data-modeling-and-the-transformation-layer/) |
| 24 | [AI Inside Pipelines](blocks/06-orchestration-and-transformation/24-ai-inside-pipelines/) |
| **Block 7** | **[Lakehouse and Federation](blocks/07-lakehouse-and-federation/)** |
| 25 | [Table Formats and the Lakehouse](blocks/07-lakehouse-and-federation/25-table-formats-and-the-lakehouse/) |
| 26 | [Data Federation and Query Engines](blocks/07-lakehouse-and-federation/26-data-federation-and-query-engines/) |
| **Block 8** | **[Agentic Data Systems](blocks/08-agentic-data-systems/)** |
| 27 | [MCP Over Your Data](blocks/08-agentic-data-systems/27-mcp-over-your-data/) |
| 28 | [Retrieval, Embeddings and Evals](blocks/08-agentic-data-systems/28-retrieval-embeddings-and-evals/) |
| 29 | [Data Agents in Production](blocks/08-agentic-data-systems/29-data-agents-in-production/) |
| **Block 9** | **[System Design and Production](blocks/09-system-design-and-production/)** |
| 30 | [System Design Method](blocks/09-system-design-and-production/30-system-design-method/) |
| 31 | [System Design Workshop: Case Studies](blocks/09-system-design-and-production/31-system-design-workshop-case-studies/) |
| 32 | [System Design Workshop: Mock Interviews](blocks/09-system-design-and-production/32-system-design-workshop-mock-interviews/) |
| 33 | [Production Engineering](blocks/09-system-design-and-production/33-production-engineering/) |
| 34 | [Final Project Defense](blocks/09-system-design-and-production/34-final-project-defense/) |

## Staying up to date

```bash
git pull
```

New materials are published after each lecture.
