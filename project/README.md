# Final Project: Real-Time Platform with an AI Agent

Throughout the course you build a real-time data platform with an AI agent on top.
Pick a domain: fintech (fraud detection), e-commerce (clickstream), IoT / logistics, or another agreed with the lecturer.

## Minimum requirements

1. **Two ingestion paths:** a high-load event stream (≥ 10,000 events/sec) and CDC from an operational PostgreSQL database, written from scratch (no Debezium, ≥ 5,000 operations/sec).
2. **Streaming:** Apache Kafka → stream processing → ClickHouse.
3. **Batch:** Apache Airflow for batch jobs, backfill and data quality checks.
4. **History:** Delta Lake tables (Apache Iceberg optional).
5. **Agent:** an MCP server over ClickHouse and an AI agent that answers business questions; eval suite of ≥ 30 questions with ≥ 85% accuracy.
6. **Design document:** Excalidraw diagrams + ADRs, in `design/`.
7. **Chaos test at the defense:** a Kafka broker is killed live; the system must recover with no data loss.

## Checkpoints

| # | When | What must be ready |
| --- | --- | --- |
| 1 | After lecture 12 | Design document, operational PostgreSQL database, CDC prototype |
| 2 | After lecture 19 | Kafka → ClickHouse streaming path, load test |
| 3 | After lecture 26 | Airflow pipelines, Delta history, data quality |
| Final | Lecture 34 | MCP agent, evals, chaos test, oral defense |

## Grading

| Criterion | Weight |
| --- | --- |
| Fault tolerance and chaos test | 20% |
| Correctness: idempotency, ordering, no data loss | 15% |
| Scalability and performance | 15% |
| AI agent and evals | 15% |
| System design document (Excalidraw, ADRs) | 15% |
| Oral defense | 10% |
| Code quality, tests, CI | 10% |

**Oral defense rule:** you must explain why your system works. "The agent wrote it" is not an answer.

**Bonus:** an on-call agent that reads ClickHouse metrics and Airflow failures, diagnoses incidents and proposes fixes.
