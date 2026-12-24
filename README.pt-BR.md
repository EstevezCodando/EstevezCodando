# Jean Estevez

**Engenheiro de Software · Backend, Engenharia de Dados e Sistemas Geoespaciais**

[English](README.md) · [LinkedIn](https://www.linkedin.com/in/alvarezj)

Físico e engenheiro de software. Construo serviços de backend, pipelines de dados e sistemas geoespaciais.
Disponível para vagas em Backend, Engenharia de Dados e GovTech.

> Boa parte do meu trabalho está em repositórios privados. O código público aqui é só uma parte.

## Tecnologias

| Área | Ferramentas |
|---|---|
| **Linguagens** | Java, Python, SQL, TypeScript |
| **Backend** | Spring Boot, Spring Cloud, FastAPI, REST, OpenAPI |
| **Mensageria** | Apache Kafka, RabbitMQ, Transactional Outbox, retry e dead-letter topics |
| **Dados** | PostgreSQL, PostGIS, DuckDB, Parquet, pipelines ETL, Flyway, Alembic |
| **Geoespacial** | QGIS, plugins para QGIS, regras espaciais, validação topológica |
| **Otimização e ML** | OR-Tools, HiGHS, scikit-learn |
| **DevOps e nuvem** | Docker, Kubernetes, GitHub Actions, Terraform, Google Cloud, Linux |
| **Observabilidade** | Grafana, Loki, Jaeger, Zipkin, ELK |

## Projetos selecionados

| Projeto | O que mostra |
|---|---|
| [**GestarAfeto**](https://github.com/EstevezCodando/GestarAfeto) [![CI](https://github.com/EstevezCodando/GestarAfeto/actions/workflows/ci.yml/badge.svg)](https://github.com/EstevezCodando/GestarAfeto/actions/workflows/ci.yml) | Acompanhamento pré-natal com Spring Boot e React: microsserviço próprio de alertas, eventos no RabbitMQ, Kubernetes, logs e traces |
| [**CinePass**](https://github.com/EstevezCodando/CinePass) [![CI](https://github.com/EstevezCodando/CinePass/actions/workflows/ci.yml/badge.svg)](https://github.com/EstevezCodando/CinePass/actions/workflows/ci.yml) | Microsserviços orientados a eventos, a partir de um projeto-base de curso: Kafka, Transactional Outbox, consumidores idempotentes, rastreamento distribuído |
| [**FlexIA**](https://github.com/EstevezCodando/FlexIA) | Projeto de hackathon: assistente em chat para o setor elétrico que responde com fontes, sobre um data lake de cerca de 415 milhões de registros |
| [**rj-energy-datalake**](https://github.com/EstevezCodando/EstevezCodando-rj-energy-datalake) | Coleta, versionamento e validação de dados oficiais de energia elétrica do Rio de Janeiro |
| [**localizacao-galpoes-milp**](https://github.com/EstevezCodando/localizacao-galpoes-milp) | Localização de galpões com programação inteira mista e heurísticas, usando dados abertos brasileiros |
| [**capacidade_produtiva**](https://github.com/EstevezCodando/capacidade_produtiva) | Indicadores e relatórios operacionais com FastAPI, PostgreSQL e TypeScript |

## Como trabalho no GitHub

- **Planejamento:** issues para registrar o trabalho, branches para isolar e pull requests para integrar.
- **Commits:** mensagens descritivas, com [Conventional Commits](https://www.conventionalcommits.org/pt-br/) (`feat`, `fix`, `refactor`, `docs`) em vários projetos.
- **Pull requests e merges:** mudanças agrupadas por objetivo, com verificações automáticas nos projetos que têm CI.
- **Qualidade:** testes automatizados, análise estática com `ruff` e `mypy --strict`, e cobertura mínima quando o projeto pede.
- **Segurança:** varredura de segredos, atualização de dependências e credenciais fora do código.
- **Documentação:** passos de instalação, diagramas de arquitetura e limitações conhecidas.

Um exemplo concreto é o [pipeline do GestarAfeto](https://github.com/EstevezCodando/GestarAfeto/blob/HEAD/.github/workflows/ci.yml): varredura de segredos, testes e cobertura, checagem de tipos, lint dos Dockerfiles, validação dos manifests do Kubernetes, build das imagens e implantação de teste em um cluster temporário.

Até dezembro de 2026, somando repositórios públicos e privados: **84 pull requests abertos, 64 mesclados e 308 issues criadas**.
