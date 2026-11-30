# Course repository: AI-Native Data Engineering

This repo holds course materials. Students fork it and do labs inside it.

## Layout

- `blocks/NN-block/NN-lecture/` — one folder per lecture: `README.md`, `slides/`, `lab/`
- `blocks/NN-block/design/` — Excalidraw diagrams (`.excalidraw`) from block design sessions
- `infra/` — shared Docker Compose stack; services are added lecture by lecture
- `project/` — final project spec

## Conventions

- Python 3.12+, managed with `uv`. Each lab has its own `pyproject.toml` when it needs dependencies.
- Tests with `pytest`. A lab is done when its tests pass.
- Services run through `infra/docker-compose.yml`; do not install databases on the host.
- Never commit secrets. Use `.env` (gitignored) and keep `.env.example` up to date.

## For the agent

- Explain what you change and why; the student must be able to defend it.
- Prefer small, verifiable steps. Run tests after changes.
- Do not edit `design/` diagrams: design sessions are done by humans.
