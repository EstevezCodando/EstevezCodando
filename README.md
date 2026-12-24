# Jean Estevez

**Software Engineer · Backend, Data Engineering and Geospatial Systems**

[Português](README.pt-BR.md) · [LinkedIn](https://www.linkedin.com/in/alvarezj)

Physicist and software engineer. I build backend services, data pipelines and geospatial systems.
Available for Backend, Data Engineering and GovTech roles.

*Ingeniero de software especializado en backend, procesamiento de datos y sistemas geoespaciales.*

> Much of my work is in private repositories, so the public code here is only part of it.

## Technologies

| Area | Tools |
|---|---|
| **Languages** | Java, Python, SQL, TypeScript |
| **Backend** | Spring Boot, Spring Cloud, FastAPI, REST, OpenAPI |
| **Messaging** | Apache Kafka, RabbitMQ, Transactional Outbox, retry and dead-letter topics |
| **Data** | PostgreSQL, PostGIS, DuckDB, Parquet, ETL pipelines, Flyway, Alembic |
| **Geospatial** | QGIS, QGIS plugins, spatial rules, topological validation |
| **Optimization and ML** | OR-Tools, HiGHS, scikit-learn |
| **DevOps and cloud** | Docker, Kubernetes, GitHub Actions, Terraform, Google Cloud, Linux |
| **Observability** | Grafana, Loki, Jaeger, Zipkin, ELK |

## Selected projects

| Project | What it shows |
|---|---|
| [**GestarAfeto**](https://github.com/EstevezCodando/GestarAfeto) [![CI](https://github.com/EstevezCodando/GestarAfeto/actions/workflows/ci.yml/badge.svg)](https://github.com/EstevezCodando/GestarAfeto/actions/workflows/ci.yml) | Prenatal care tracking with Spring Boot and React: a separate alerts microservice, RabbitMQ events, Kubernetes, logs and traces |
| [**CinePass**](https://github.com/EstevezCodando/CinePass) [![CI](https://github.com/EstevezCodando/CinePass/actions/workflows/ci.yml/badge.svg)](https://github.com/EstevezCodando/CinePass/actions/workflows/ci.yml) | Event-driven microservices built on a course base project: Kafka, Transactional Outbox, idempotent consumers, distributed tracing |
| [**FlexIA**](https://github.com/EstevezCodando/FlexIA) | Hackathon project: a chat assistant for the Brazilian power sector that answers with sources, over a data lake of about 415 million records |
| [**rj-energy-datalake**](https://github.com/EstevezCodando/EstevezCodando-rj-energy-datalake) | Collection, versioning and validation of official electricity data for Rio de Janeiro |
| [**localizacao-galpoes-milp**](https://github.com/EstevezCodando/localizacao-galpoes-milp) | Warehouse location with mixed-integer programming and heuristics, using Brazilian open data |
| [**capacidade_produtiva**](https://github.com/EstevezCodando/capacidade_produtiva) | Operational KPIs and reports with FastAPI, PostgreSQL and TypeScript |

## How I work on GitHub

- **Planning:** issues to record the work, branches to isolate it and pull requests to bring it back.
- **Commits:** descriptive messages, with [Conventional Commits](https://www.conventionalcommits.org/) (`feat`, `fix`, `refactor`, `docs`) in several projects.
- **Pull requests and merges:** changes grouped by purpose, with automated checks in projects that have CI.
- **Quality:** automated tests, static analysis with `ruff` and `mypy --strict`, and minimum coverage where the project calls for it.
- **Security:** secret scanning, dependency updates, and credentials kept out of the code.
- **Documentation:** setup steps, architecture diagrams and known limitations.

A concrete example is the [GestarAfeto pipeline](https://github.com/EstevezCodando/GestarAfeto/blob/HEAD/.github/workflows/ci.yml): secret scan, tests and coverage, type checking, Dockerfile lint, Kubernetes manifest validation, image builds and a trial deployment to a temporary cluster.

As of December 2026, across public and private repositories: **84 pull requests opened, 64 merged, 308 issues created**.
