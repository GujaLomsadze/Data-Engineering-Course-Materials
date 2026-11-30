# Pre-course Setup

Finish this before lecture 2. Lecture 2 builds on it.

## Hardware

- 16 GB RAM minimum (the full Docker stack runs Postgres, Kafka, ClickHouse, Airflow)
- 40 GB free disk

## Software

| Tool | Notes |
| --- | --- |
| Git | + a GitHub account |
| Docker Desktop (or Docker Engine + Compose v2) | Windows: use WSL2 |
| Python 3.12+ | `uv` recommended for environments |
| Claude Code | needs a paid Claude plan (Pro or higher) or API access |
| VS Code (or any editor) | |
| DBeaver / DataGrip | optional database GUI |
| Excalidraw | web app at excalidraw.com, nothing to install |

## Check

```bash
git --version
docker compose version
python3 --version
claude --version
```

All four must print a version. If one fails, bring it to lecture 2 and we fix it there.
