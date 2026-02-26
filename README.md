# ETL Data Pipeline

[![GitHub Pipenv locked Python version](https://img.shields.io/github/pipenv/locked/python-version/andrii-0203/etl-pipeline-example?style=for-the-badge)](https://github.com/andrii-0203/etl-pipeline-example)
[![Code style: black](https://img.shields.io/badge/code%20style-black-000000.svg?style=for-the-badge)](https://github.com/psf/black)
[![GitHub Workflow Status (with event)](https://img.shields.io/github/actions/workflow/status/andrii-0203/etl-pipeline-example/sourcery-pr.yml?style=for-the-badge&label=sourcery)](https://github.com/andrii-0203/etl-pipeline-example/actions)
[![GitHub Workflow Status (with event)](https://img.shields.io/github/actions/workflow/status/andrii-0203/etl-pipeline-example/python-package.yml?style=for-the-badge&label=build)](https://github.com/andrii-0203/etl-pipeline-example/actions)

![FastAPI](https://img.shields.io/badge/fastapi-009688.svg?style=for-the-badge&logo=fastapi&logoColor=white)
![Pandas](https://img.shields.io/badge/pandas-150458.svg?style=for-the-badge&logo=pandas&logoColor=white)
![Redis](https://img.shields.io/badge/redis-DC382D.svg?style=for-the-badge&logo=redis&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/postgresql-4169E1.svg?style=for-the-badge&logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/docker-2496ED.svg?style=for-the-badge&logo=docker&logoColor=white)
![React](https://img.shields.io/badge/react-35495e.svg?style=for-the-badge&logo=react&logoColor=61DAFB)
![Tailwind CSS](https://img.shields.io/badge/tailwindcss-06B6D4.svg?style=for-the-badge&logo=tailwindcss&logoColor=white)

A production-style **Extract, Transform, Load (ETL)** pipeline that ingests user data via an external API, processes and stores it with Redis and PostgreSQL, and exposes it through a FastAPI backend and React frontend—fully containerized with Docker.

**Repository:** [https://github.com/andrii-0203/etl-pipeline-example](https://github.com/andrii-0203/etl-pipeline-example)

---

## Overview

This project demonstrates an end-to-end data pipeline that:

- **Extracts** user data from a random-user API
- **Transforms** and validates data with Pandas, with PII hashing before storage
- **Loads** data into Redis (cache) and PostgreSQL (persistent store)
- **Serves** data via FastAPI and a React dashboard

---

## Features

| Area | Description |
|------|-------------|
| **Data ingestion** | Fetch and validate user data from an external API; clean and transform with Pandas |
| **Caching** | Redis with configurable TTL for fast access to recent data |
| **Storage** | PostgreSQL schema for long-term storage; PII hashed before persistence |
| **API** | FastAPI endpoints for serialized data retrieval |
| **Frontend** | React + Tailwind CSS dashboard to visualize stored data |
| **DevOps** | Docker and Docker Compose for local and containerized runs |
| **Quality** | Black for formatting; unit tests for pipeline components |

---

## Architecture

```
┌─────────────┐     ┌──────────────┐     ┌─────────┐     ┌──────────┐     ┌─────────────┐
│ Random User │────▶│ Python/Pandas │────▶│  Redis  │────▶│ Postgres │────▶│   FastAPI   │
│    API      │     │  (ETL logic)  │     │ (cache)  │     │ (storage) │     │  + React UI │
└─────────────┘     └──────────────┘     └─────────┘     └──────────┘     └─────────────┘
```

1. **Extract** — Script fetches and validates data from the random-user API.
2. **Transform** — Pandas used for cleaning and transformation; PII is hashed.
3. **Load** — Processed data is written to Redis (cache) and PostgreSQL (persistent).
4. **Retrieve** — FastAPI serves data; React dashboard displays it.

---

## Prerequisites

- [Docker](https://www.docker.com/get-started) and Docker Compose
- (Optional) Python 3.x and [Pipenv](https://pipenv.pypa.io/) for local development

---

## Getting Started

### Clone the repository

```bash
git clone https://github.com/andrii-0203/etl-pipeline-example.git
cd etl-pipeline-example
```

### Run with Docker Compose

```bash
docker compose up
```

Once the stack is up:

- **Frontend (React):** [http://127.0.0.1:5173](http://127.0.0.1:5173)
- **API (FastAPI):** Check the logs for the API base URL (typically `http://127.0.0.1:8000`)

---

## Project Structure

```
etl-pipeline-example/
├── src/                 # ETL and API logic
│   ├── main.py          # Pipeline entry / orchestration
│   ├── api.py           # FastAPI app and endpoints
│   ├── storage.py       # PostgreSQL persistence
│   ├── validate.py      # Data validation
│   └── ...
├── static/              # React frontend (Vite + Tailwind)
├── tests/               # Unit tests
├── docker-compose.yml   # Redis, Postgres, app, frontend
├── Dockerfile           # Application image
├── Pipfile / Pipfile.lock
└── README.md
```

---

## Development

- **Code style:** [Black](https://github.com/psf/black)
- **Tests:** Run the test suite from the project root (see CI workflow or `tests/` for commands)
- **Debug:** Use `docker-compose.debug.yml` when needed for step-through debugging

---

## Learning Outcomes

This project illustrates:

- ETL pipeline design and implementation
- Use of Python, Pandas, Redis, PostgreSQL, FastAPI, and Docker
- Caching strategies and persistent storage with PII handling
- API design and a simple React dashboard for data visualization

---

## Possible Enhancements

- Additional data quality checks and transformations
- Monitoring and alerting (e.g., pipeline health, latency)
- Incremental loads and idempotent runs
- API authentication and rate limiting

---

## License

See the repository for license information.
