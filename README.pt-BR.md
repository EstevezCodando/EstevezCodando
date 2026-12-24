# Jean Estevez

**Engenheiro de Software e Cientista de Dados · Engenheiro de Contexto Baseado em Dados · Especialista em IA na TAESA**

[English](README.md) · [LinkedIn](https://www.linkedin.com/in/alvarezj)

Atualmente trabalho na TAESA como especialista em IA, aplicando dados e inteligência artificial ao setor elétrico nacional. Atuo em todo o ciclo de vida dos dados, da ingestão das fontes brutas à explicação do que os números significam para uma decisão. A formação em física orienta a análise, e a engenharia de software orienta as pipelines.

> Boa parte do meu trabalho está em repositórios privados. O código público aqui é só uma parte.

## O que eu faço

**Engenharia de dados**
- **Ingestão:** coleto dados de fontes múltiplas e heterogêneas, como APIs, bancos de dados, arquivos, documentos e páginas web.
- **Modelagem e transformação:** limpo, padronizo e estruturo dados brutos em bases prontas para análise.
- **Orquestração de pipelines:** organizo pipelines ETL/ELT com agendamento, validação da qualidade dos dados e rastreabilidade até a fonte (*data lineage*).

**Ciência de dados**
- **Análise exploratória e estatística:** busco padrões, sazonalidade, valores atípicos e relações entre variáveis.
- **Tendências e variações:** explico o que mudou, quando mudou e quais fatores ajudam a explicar a mudança.
- **Data storytelling:** transformo resultados em insights claros, com fontes e limitações declaradas, para apoiar decisões.

**Inteligência artificial**
Projeto sistemas de IA para dados e documentos do setor elétrico, com foco em precisão e respostas verificáveis.
- **Geração aumentada por recuperação (RAG):** construo o fluxo completo, da ingestão e divisão dos documentos em *chunks* à recuperação e à resposta fundamentada.
- **Fine-tuning:** adapto modelos ao vocabulário e às tarefas do domínio.
- **Engenharia de contexto baseada em dados:** seleciono, estruturo e valido os dados, as instruções e o conhecimento do domínio que chegam ao modelo, para tornar as respostas mais precisas e rastreáveis.
- **Consultas estruturadas em bancos de dados:** conecto modelos a bancos de dados, para que os números venham de consultas e não da memória do modelo.
- **Validação de chunks e rastreabilidade:** verifico a integridade e a relevância de cada trecho e ligo cada resposta ao documento de origem.

**Nuvem e ambiente local:** opero essas cargas no Google Cloud Platform (GCP) e em ambiente local com Docker.

## Tecnologias

| Área | Ferramentas |
|---|---|
| **Linguagens** | Python, SQL, Java, TypeScript |
| **Engenharia de dados** | PostgreSQL, PostGIS, DuckDB, Parquet, pipelines ETL/ELT, data lakes |
| **Ciência de dados** | Jupyter, scikit-learn, classificação, clusterização, feature engineering, OR-Tools |
| **Inteligência artificial** | RAG, fine-tuning, engenharia de contexto, agentes com LLM e uso de ferramentas, consultas estruturadas em bancos de dados, validação de chunks, Amazon Bedrock |
| **Geoespacial** | QGIS, plugins para QGIS, regras espaciais, validação topológica |
| **DevOps e nuvem** | Docker, Kubernetes, GitHub Actions, Terraform, Google Cloud Platform (GCP), Linux |
| **Backend** | Spring Boot, Spring Cloud, FastAPI, REST, OpenAPI |
| **Mensageria** | Apache Kafka, RabbitMQ, Transactional Outbox, retry e dead-letter topics |
| **Observabilidade** | Grafana, Loki, Jaeger, Zipkin, ELK |

## Projetos selecionados

| Projeto | O que mostra |
|---|---|
| [**Cavuca**](https://github.com/EstevezCodando/Cavuca) | Biblioteca Python para extração de dados da web, crawlers e servidor MCP para clientes de IA. Construída sobre o [Scrapling](https://github.com/D4Vinci/Scrapling); acrescentei extração por esquema com validação de campos, novas tentativas em falhas temporárias e documentação em português |
| [**data-science-field-guide**](https://github.com/EstevezCodando/data-science-field-guide) [![CI](https://github.com/EstevezCodando/data-science-field-guide/actions/workflows/ci.yml/badge.svg)](https://github.com/EstevezCodando/data-science-field-guide/actions/workflows/ci.yml) | Decisões de ciência de dados organizadas por problema, da limpeza e das métricas ao vazamento de dados e à validação espacial. Cada ficha tem um experimento que qualquer pessoa pode rodar, testado no CI. Em inglês e português |
| [**rj-energy-datalake**](https://github.com/EstevezCodando/EstevezCodando-rj-energy-datalake) | Coleta, versionamento e validação de dados oficiais de energia elétrica do Rio de Janeiro |
| [**localizacao-galpoes-milp**](https://github.com/EstevezCodando/localizacao-galpoes-milp) | Localização de galpões com programação inteira mista e heurísticas, usando dados abertos brasileiros |
| [**capacidade_produtiva**](https://github.com/EstevezCodando/capacidade_produtiva) | Indicadores e relatórios operacionais com FastAPI, PostgreSQL e TypeScript |
| [**GestarAfeto**](https://github.com/EstevezCodando/GestarAfeto) [![CI](https://github.com/EstevezCodando/GestarAfeto/actions/workflows/ci.yml/badge.svg)](https://github.com/EstevezCodando/GestarAfeto/actions/workflows/ci.yml) | Acompanhamento pré-natal com Spring Boot e React: microsserviço próprio de alertas, eventos no RabbitMQ, Kubernetes, logs e traces |
| [**CinePass**](https://github.com/EstevezCodando/CinePass) [![CI](https://github.com/EstevezCodando/CinePass/actions/workflows/ci.yml/badge.svg)](https://github.com/EstevezCodando/CinePass/actions/workflows/ci.yml) | Microsserviços orientados a eventos, a partir de um projeto-base de curso: Kafka, Transactional Outbox, consumidores idempotentes, rastreamento distribuído |
| [**FlexIA**](https://github.com/EstevezCodando/FlexIA) | Projeto de hackathon: assistente em chat para o setor elétrico que responde com fontes, sobre um data lake de cerca de 415 milhões de registros |

## Como trabalho no GitHub

- **Planejamento:** issues para registrar o trabalho, branches para isolar e pull requests para integrar.
- **Commits:** mensagens descritivas, com [Conventional Commits](https://www.conventionalcommits.org/pt-br/) (`feat`, `fix`, `refactor`, `docs`) em vários projetos.
- **Pull requests e merges:** mudanças agrupadas por objetivo, com verificações automáticas nos projetos que têm CI.
- **Qualidade:** testes automatizados, análise estática com `ruff` e `mypy --strict`, e cobertura mínima quando o projeto pede.
- **Segurança:** varredura de segredos, atualização de dependências e credenciais fora do código.
- **Documentação:** passos de instalação, diagramas de arquitetura e limitações conhecidas.

Um exemplo concreto é o [pipeline do GestarAfeto](https://github.com/EstevezCodando/GestarAfeto/blob/HEAD/.github/workflows/ci.yml): varredura de segredos, testes e cobertura, checagem de tipos, lint dos Dockerfiles, validação dos manifests do Kubernetes, build das imagens e implantação de teste em um cluster temporário.

Até dezembro de 2026, somando repositórios públicos e privados: **84 pull requests abertos, 64 mesclados e 308 issues criadas**.
