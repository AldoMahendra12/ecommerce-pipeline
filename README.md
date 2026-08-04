# Ecommerce Data Pipeline

Modern end-to-end data stack pipeline built using a public dataset (Olist Brazilian E-commerce)

## Tech Stack

- PostgreSQL (data warehouse)
- Docker & Docker Compose (containerization)
- MinIO (object storage/data lake)

## Prerequisites

- Docker & Docker Compose Installed
- Git

## Setup 

1. Clone this repository
```bash
  git clone https://github.com/AldoMahendra12/ecommerce-pipeline.git
```

2. Copy `.env.example` to `.env` and fill in your own values
```bash
   cp .env.example .env
```

3. Start the services
```bash
   docker compose up -d
```

## Project Status

🚧 In Progress — Postgres and MinIO containers set up, working on Airflow orchestration next.