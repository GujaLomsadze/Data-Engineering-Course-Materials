# Shared infrastructure

One Docker Compose stack for the whole course. Services are added as lectures introduce them:

| Service | Added in |
| --- | --- |
| PostgreSQL | L02 |
| Redis | L06 |
| Kafka (KRaft, 3 brokers) | L13 |
| Schema Registry, Kafka Connect | L15 |
| ClickHouse (+ Keeper) | L17 / L19 |
| Airflow 3 | L20 |
| Trino | L26 |
| Ollama | L24 |
| Prometheus, Grafana | L33 |

`docker-compose.yml` and `.env.example` land here in lecture 2.
