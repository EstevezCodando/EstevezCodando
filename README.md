# Jean Estevez

**Software Engineer and Data Scientist · Data-Driven Context Engineer · AI Specialist at TAESA**

[Português](README.pt-BR.md) · [LinkedIn](https://www.linkedin.com/in/alvarezj)

I work at TAESA as an AI specialist, applying data and artificial intelligence to the Brazilian power sector. My work runs from collecting the sources to the answer that reaches the decision-maker. A background in physics guides the analysis, and software engineering supports the pipelines.

*Ingeniero de software, científico de datos y especialista en IA para el sector eléctrico: integro fuentes, construyo pipelines y convierto datos en análisis para la toma de decisiones.*

> Much of my work is in private repositories. The linked examples below come from public projects.

## How I work in each area

### RAG and information retrieval

I build question-answering systems over technical and regulatory documents in Portuguese. Every technique is compared with a simple baseline before it is adopted.

| Stage | How I do it | Why |
|---|---|---|
| **Chunking** | By document structure (section, article, paragraph), repeating the parent context in each chunk | A chunk has to make sense on its own |
| **Hybrid search** | BM25 and multilingual embeddings (E5, Cohere), fused with RRF | BM25 finds numbers and acronyms; embeddings find meaning |
| **Reranking** | Cross-encoders (mMiniLM, BGE-reranker-v2-m3) over the top candidates | Reorders more precisely, but the effect depends on the type of question and has to be measured |
| **Query expansion** | HyDE and multi-query, only when a test justifies them | The hypothetical text can make up details and mislead the search |
| **Document graph** | Amendment, repeal and reference links, extracted by rules | Answers questions that connect documents, such as "what changed this text?" |
| **Current version** | Date and status metadata in each chunk | Avoids answering from text that has been replaced |
| **Cited answers** | Verbatim quotes checked by code, and refusal when there is no support | The answer can be verified at the source |

**Diagnosis:** I separate retrieval failures from generation failures. If the right passage never reaches the model, changing the model does not help.

### Agents, context and database queries

- **Model routing:** a small model classifies the question, and only complex ones go to a larger model. In [FlexIA](https://github.com/EstevezCodando/FlexIA), Nemotron Nano 3 chooses between Claude Haiku and Sonnet in 0.4 s, with 90% routing accuracy. If it fails, the question goes to the most capable model.
- **Numbers from SQL:** the model writes the query and the server runs it in read-only mode. Calculations and conversions stay in SQL, not in generated text.
- **Context engineering:** the model receives the official data dictionary, the business rules and only the tables and passages it needs.
- **Security:** collected content is treated as data, never as instructions, to contain prompt injection.
- **RAG or fine-tuning:** I use RAG for knowledge that changes and needs a source. Fine-tuning makes sense for stable skills, such as classification, field extraction and following a format.

### AI evaluation

- **Metrics per stage:** hit@k, MRR and nDCG for retrieval; correctness, refusal and citation fidelity for answers.
- **Honest uncertainty:** chunks from the same document are not independent, and ignoring this makes confidence intervals too narrow. I resample by document and compare systems on the same questions.
- **Regression:** corrected errors with a known answer become permanent test cases.

### Data engineering

- **Layers:** immutable raw data, cleaned data and data ready for use (bronze, silver and gold). A version is promoted only if it passes every critical check; if it fails, it goes to quarantine and the previous one stays active.
- **Incremental collection:** SHA-256 hashes and a version manifest show what changed. Failures are retried with backoff, and one source being down does not stop the others.
- **Quality checks with physical meaning:** an API published zero for intervals not yet consolidated, which halved the average for the latest hour. Zero is now treated as missing, with a regression test.
- **Storage and queries:** compressed Parquet, partitioned by year and queried with DuckDB directly on S3. In FlexIA, 8.9 GB became 2.95 GB, with 415 million records; 3.7 GB were duplicate files.

### Data science and optimization

- **Validation that mirrors real use:** rolling origin for time series, spatial blocks for geographic data and splits by entity, to prevent data leakage. The [data science field guide](https://github.com/EstevezCodando/data-science-field-guide) has an experiment for each case.
- **From simple to complex models:** I compare a baseline, linear, logistic or Poisson regression and gradient boosting. The more complex model stays only if its gain survives the confidence interval.
- **Cost-based decisions:** calibrated probabilities and a threshold set by the cost of each error, instead of the default 0.5.
- **Optimization:** mixed-integer programming, heuristics and large neighborhood search (LNS). In [warehouse location](https://github.com/EstevezCodando/localizacao-galpoes-milp), restricting the search with the linear relaxation cut the primal integral, which measures how fast good solutions appear, to about half that of SCIP. A graph neural network trained for the same task did worse, and that negative result is published.

### Geospatial data

- **Matching land registries:** in [Observador Fundiário](https://github.com/EstevezCodando/ObservadorFundiario), records from two official registries (CAR and SIGEF) are treated as the same property when their overlap (IoU) is at least 0.5 or one contains 80% of the other.
- **Partial reads:** I downloaded only the elevation tiles that cross the study area, using HTTP Range: about 430 MB instead of 10 GB.
- **Image georeferencing:** feature matching, homography with RANSAC and a [geometric check](https://github.com/EstevezCodando/GeorefWeb) before export.

### Software and operations

- **Reliable events:** Kafka and RabbitMQ with Transactional Outbox, idempotent consumers and dead-letter queues.
- **Delivery:** GitHub Actions with tests, type checks, secret scanning and Kubernetes manifest validation.
- **Operations:** Docker, Terraform and Google Cloud, with logs, metrics and distributed tracing.

## Technologies

| Area | Tools |
|---|---|
| **Languages** | Python, SQL, Java, TypeScript |
| **Data engineering** | PostgreSQL, DuckDB, Parquet, Amazon S3, Cavuca |
| **Data science** | scikit-learn, LightGBM, PyTorch, Jupyter |
| **Optimization** | OR-Tools, SCIP, HiGHS |
| **Artificial intelligence** | Claude, Nemotron, Amazon Bedrock and AgentCore, Strands, MCP, sentence-transformers, FAISS, BM25, cross-encoders |
| **Geospatial** | PostGIS, QGIS and plugins, Rasterio, OpenCV |
| **DevOps and cloud** | Docker, Kubernetes, GitHub Actions, Terraform, Google Cloud Platform (GCP), Linux |
| **Backend** | Spring Boot, Spring Cloud, FastAPI, REST, OpenAPI |
| **Messaging** | Apache Kafka, RabbitMQ, Transactional Outbox, retry and dead-letter topics |
| **Observability** | Grafana, Loki, Jaeger, Zipkin, ELK |

## Selected projects

| Project | What it shows |
|---|---|
| [**Cavuca**](https://github.com/EstevezCodando/Cavuca) | Python library for web data extraction, crawlers and an MCP server for AI clients. Built on [Scrapling](https://github.com/D4Vinci/Scrapling); I added schema-based extraction with field validation, retries for transient failures and Portuguese documentation |
| [**data-science-field-guide**](https://github.com/EstevezCodando/data-science-field-guide) [![CI](https://github.com/EstevezCodando/data-science-field-guide/actions/workflows/ci.yml/badge.svg)](https://github.com/EstevezCodando/data-science-field-guide/actions/workflows/ci.yml) | Data science decisions organized by problem, from data cleaning and metrics to leakage and spatial validation. Each guide has an experiment anyone can run, tested in CI. In English and Portuguese |
| [**rj-energy-datalake**](https://github.com/EstevezCodando/EstevezCodando-rj-energy-datalake) | Collection, versioning and validation of official electricity data for Rio de Janeiro |
| [**localizacao-galpoes-milp**](https://github.com/EstevezCodando/localizacao-galpoes-milp) | Warehouse location with mixed-integer programming and heuristics, using Brazilian open data |
| [**capacidade_produtiva**](https://github.com/EstevezCodando/capacidade_produtiva) | Operational KPIs and reports with FastAPI, PostgreSQL and TypeScript |
| [**GestarAfeto**](https://github.com/EstevezCodando/GestarAfeto) [![CI](https://github.com/EstevezCodando/GestarAfeto/actions/workflows/ci.yml/badge.svg)](https://github.com/EstevezCodando/GestarAfeto/actions/workflows/ci.yml) | Prenatal care tracking with Spring Boot and React: a separate alerts microservice, RabbitMQ events, Kubernetes, logs and traces |
| [**CinePass**](https://github.com/EstevezCodando/CinePass) [![CI](https://github.com/EstevezCodando/CinePass/actions/workflows/ci.yml/badge.svg)](https://github.com/EstevezCodando/CinePass/actions/workflows/ci.yml) | Event-driven microservices built on a course base project: Kafka, Transactional Outbox, idempotent consumers, distributed tracing |
| [**FlexIA**](https://github.com/EstevezCodando/FlexIA) | Hackathon project: a chat assistant for the Brazilian power sector that answers with sources, over a data lake of about 415 million records |

## How I work on GitHub

- **Planning:** issues to record the work, branches to isolate it and pull requests to bring it back.
- **Commits:** descriptive messages, with [Conventional Commits](https://www.conventionalcommits.org/) (`feat`, `fix`, `refactor`, `docs`) in several projects.
- **Pull requests and merges:** changes grouped by purpose, with automated checks in projects that have CI.
- **Quality:** automated tests, static analysis with `ruff` and `mypy --strict`, and minimum coverage where the project calls for it.
- **Security:** secret scanning, dependency updates, and credentials kept out of the code.
- **Documentation:** setup steps, architecture diagrams and known limitations.

A concrete example is the [GestarAfeto pipeline](https://github.com/EstevezCodando/GestarAfeto/blob/HEAD/.github/workflows/ci.yml): secret scan, tests and coverage, type checking, Dockerfile lint, Kubernetes manifest validation, image builds and a trial deployment to a temporary cluster.

As of December 2026, across public and private repositories: **84 pull requests opened, 64 merged, 308 issues created**.
