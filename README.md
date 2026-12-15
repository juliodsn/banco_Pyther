# 🏦 Banking Microservices — Python

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white) ![Flask](https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask) ![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite)

A learning project implementing a customer-management system across two Flask REST services, with relational persistence and an illustrative credit-score rule.

## 🏗️ Architecture

```mermaid
flowchart LR
    A[API consumer] --> B[Request API :5000]
    B --> C[CRUD API :5001]
    C --> D[(SQLite)]
    B --> E[(Local SQLite)]
```

## 📂 Components

- `api_crud/` — customer CRUD service, models, resources and integration tests.
- `api_requisicao/` — request-facing API, customer resources, score endpoint and tests.

The code uses Flask, Flask-RESTful, SQLAlchemy and SQLite, rather than Spring Boot or H2.

## 🔌 API entry points

| Service | Route | Methods |
| --- | --- | --- |
| CRUD | /api/v1/clientes | GET, POST |
| CRUD | /api/v1/clientes/{id} | GET, PUT, DELETE |
| Request | /api/v1/conta/clientes | GET, POST |
| Request | /api/v1/conta/clientes/{id} | GET, PUT, DELETE |
| Request | /api/v1/conta/clientes/score_credito/{id} | GET |

Customer fields include name, phone, account-holder status, account balance and score. The score is an illustrative rule, not a validated credit-risk model.

## 🚀 Local development

Each service has its own requirements file. The original entry points are `api_crud/app.py` (port 5001) and `api_requisicao/app.py` (port 5000). Start the CRUD service first, then the request service, each from its own directory.

The legacy dependency pins and database initialization require compatibility review before claiming a reproducible clean-environment run. Do not expose these debug servers publicly.

## 🧪 Testing

Integration-test files are available under each service's `tests/` directory. They require local service/database setup.

## 🛣️ Roadmap

- [ ] Modernize Flask/SQLAlchemy dependencies and app initialization.
- [ ] Replace tracked generated databases and bytecode with synthetic fixtures and ignore rules.
- [ ] Add repeatable integration tests, structured logging and containerized development.
- [ ] Explore synthetic transaction-event ingestion and downstream analytics.

Academic software-engineering project; use synthetic customer records only.
