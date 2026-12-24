# Jean Estevez

**Data Engineer and Data Scientist · Software Engineering and Geospatial Systems**

[Português](README.pt-BR.md) · [LinkedIn](https://www.linkedin.com/in/alvarezj)

I work across the full data lifecycle, from ingesting raw sources to explaining what the numbers mean for a decision. My background in physics shapes the analysis, and my background in software engineering shapes the pipelines.

Available for Data Engineering, Data Science, Backend and GovTech roles.

*Ingeniero y científico de datos: integro fuentes, construyo pipelines y convierto datos en análisis para la toma de decisiones.*

> Much of my work is in private repositories, so the public code here is only part of it.

## What I do

**Data engineering**
- **Ingestion:** I collect data from multiple, heterogeneous sources, such as APIs, databases, files, documents and web pages.
- **Modeling and transformation:** I clean, standardize and structure raw data into analysis-ready datasets.
- **Pipeline orchestration:** I organize ETL/ELT pipelines with scheduling, data quality checks and lineage back to the source.

**Data science**
- **Exploratory and statistical analysis:** I look for patterns, seasonality, outliers and relationships between variables.
- **Trends and variations:** I explain what changed, when it changed and which factors help explain it.
- **Data storytelling:** I turn results into clear insights, with sources and limitations stated, to support decisions.

**Cloud and local:** I run these workloads on Google Cloud Platform (GCP) and in local environments with Docker.

## Technologies

| Area | Tools |
|---|---|
| **Languages** | Java, Python, SQL, TypeScript |
| **Backend** | Spring Boot, Spring Cloud, FastAPI, REST, OpenAPI |
| **Messaging** | Apache Kafka, RabbitMQ, Transactional Outbox, retry and dead-letter topics |
| **Data engineering** | PostgreSQL, PostGIS, DuckDB, Parquet, ETL/ELT pipelines, data lakes |
| **Geospatial** | QGIS, QGIS plugins, spatial rules, topological validation |
| **Data science** | Jupyter, scikit-learn, classification, clustering, feature engineering, OR-Tools |
| **DevOps and cloud** | Docker, Kubernetes, GitHub Actions, Terraform, Google Cloud Platform (GCP), Linux |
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
