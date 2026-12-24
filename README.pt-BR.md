# Jean Estevez

**Engenheiro de Software e Cientista de Dados · Engenheiro de Contexto Baseado em Dados · Especialista em IA na TAESA**

[English](README.md) · [LinkedIn](https://www.linkedin.com/in/alvarezj)

Trabalho na TAESA como especialista em IA, aplicando dados e inteligência artificial ao setor elétrico brasileiro. Atuo da coleta das fontes à resposta que chega a quem decide. A formação em física orienta a análise, e a engenharia de software sustenta as pipelines.

> Boa parte do meu trabalho está em repositórios privados. Os métodos e números abaixo vêm de projetos públicos, com link para conferência.

## Como trabalho em cada área

### RAG e recuperação de informação

Construo sistemas de perguntas e respostas sobre documentos em português: normas, atos regulatórios e relatórios. Cada técnica é comparada com uma base simples antes de ser adotada. Os números são do [benchmark com 931 atos da ANEEL](https://github.com/EstevezCodando/rag_cookbook-ptbr); *hit@1* é a fração de perguntas em que o documento certo aparece em primeiro lugar.

| Etapa | Como faço | O que medi |
|---|---|---|
| **Divisão do texto** | Por estrutura da norma (artigo, parágrafo, inciso), com o caput repetido em cada trecho | hit@1 de 0,38 para 0,52 em relação a blocos fixos de 200 palavras |
| **Busca híbrida** | BM25 para números e siglas, embeddings multilíngues (E5, Cohere) para significado, fusão por RRF | Dar peso maior aos embeddings piorou o hit@10 neste acervo |
| **Reranking** | Cross-encoders (mMiniLM, BGE-reranker-v2-m3) sobre os 20 primeiros candidatos | hit@1 de 0,38 para 0,53 com perguntas curtas; com consultas longas, o mMiniLM piorou o resultado |
| **Expansão da consulta** | HyDE e múltiplas consultas, só quando o teste justifica | O HyDE derrubou a busca por embeddings de 0,38 para 0,27: inventava prazos e valores |
| **Grafo de normas** | Relações de alteração e revogação extraídas por regras, sem LLM | "Qual ato alterou X?": acerto de 56% para 71% |
| **Resposta citada** | Citação literal obrigatória, conferida por código, e recusa quando falta base | Respostas com trecho literal passaram de 10% para 72%, sem perda detectável de acerto |

**Diagnóstico:** com o documento certo entre os cinco trechos recuperados, 82% das respostas estavam corretas; sem ele, 15%. Por isso, otimizo a recuperação antes de trocar o modelo.

### Agentes, contexto e consultas a bancos de dados

- **Roteamento de modelos:** um modelo pequeno classifica a pergunta, e só as complexas vão para um modelo maior. No [FlexIA](https://github.com/EstevezCodando/FlexIA), o Nemotron Nano 3 decide em 0,4 s entre Claude Haiku e Sonnet, com 90% de acerto na rota. Se ele falha, a pergunta segue para o modelo mais capaz.
- **Números por SQL:** o modelo escreve a consulta, e o servidor a executa em modo somente leitura. Cálculos e conversões ficam no SQL, não no texto gerado.
- **Engenharia de contexto:** o modelo recebe o dicionário de dados oficial, as regras de negócio e apenas as tabelas e os trechos necessários.
- **Segurança:** conteúdo coletado é tratado como dado, nunca como instrução, para conter *prompt injection*.
- **RAG ou fine-tuning:** uso RAG para conhecimento que muda. Nas resoluções normativas que analisei, cerca de 31% dos trechos já estavam superados ou revogados, e um modelo ajustado com eles aprenderia regras sem validade. Fine-tuning faz sentido para habilidades estáveis, como classificar e extrair campos.

### Avaliação de IA

- **Métricas por etapa:** hit@k, MRR e nDCG na recuperação; correção, recusa e fidelidade da citação na resposta.
- **Incerteza correta:** trechos do mesmo documento não são independentes. Em [um estudo com atos da ANEEL e relatórios da TAESA](https://github.com/EstevezCodando/Chunking-proof-LLM), intervalos de 95% que ignoravam isso continham o valor real em apenas 25% a 60% das vezes. Reamostro por documento e comparo sistemas nas mesmas perguntas.
- **Regressão:** os erros corrigidos com resposta conhecida viram casos de teste permanentes.

### Engenharia de dados

- **Camadas:** bruto imutável, tratado e pronto para uso (bronze, silver e gold). Uma versão só é promovida se passar em todas as verificações críticas; se falhar, vai para quarentena, e a anterior continua ativa.
- **Coleta incremental:** hash SHA-256 e manifesto de versões identificam o que mudou. Falhas têm novas tentativas com espera progressiva, e uma fonte fora do ar não interrompe as demais.
- **Qualidade com sentido físico:** no [data lake de energia do RJ](https://github.com/EstevezCodando/EstevezCodando-rj-energy-datalake), a API do ONS publicava zero nos intervalos ainda não consolidados, e uma hora de 6.300 MW virava 3.100 MW. O zero passou a ser tratado como ausência de dado, com teste de regressão.
- **Armazenamento e consulta:** Parquet comprimido e particionado por ano, consultado com DuckDB direto no S3. No FlexIA, 8,9 GB viraram 2,95 GB, com 415 milhões de registros; 3,7 GB eram arquivos duplicados.

### Ciência de dados e otimização

- **Validação que imita o uso:** origem móvel em séries temporais, blocos espaciais em dados geográficos e separação por entidade, para evitar vazamento de dados. O [guia de ciência de dados](https://github.com/EstevezCodando/data-science-field-guide) traz um experimento para cada caso.
- **Do modelo simples ao complexo:** comparo com uma referência, regressão linear, logística ou de Poisson e gradient boosting. O mais complexo só fica se o ganho resistir ao intervalo de confiança.
- **Decisão pelo custo:** probabilidades calibradas e limiar definido pelo custo de cada erro, em vez do 0,5 padrão.
- **Otimização:** programação inteira mista, heurísticas e busca em vizinhança ampla (LNS). Na [localização de galpões](https://github.com/EstevezCodando/localizacao-galpoes-milp), restringir a busca pela relaxação linear reduziu a integral primal, que mede a rapidez com que surgem boas soluções, a cerca de metade da obtida pelo SCIP. Uma rede neural em grafos treinada para a mesma tarefa foi pior, e o resultado negativo está publicado.

### Dados geoespaciais

- **Cruzamento de cadastros:** no [Observador Fundiário](https://github.com/EstevezCodando/ObservadorFundiario), CAR e SIGEF são tratados como o mesmo imóvel quando a sobreposição (IoU) é de pelo menos 0,5 ou um contém 80% do outro.
- **Leitura parcial:** baixei só os blocos de relevo que cruzam a área de estudo, por HTTP Range: cerca de 430 MB em vez de 10 GB.
- **Georreferenciamento de imagens:** correspondência de pontos, homografia com RANSAC e [verificação geométrica](https://github.com/EstevezCodando/GeorefWeb) antes de exportar.

### Software e operação

- **Eventos confiáveis:** Kafka e RabbitMQ com *Transactional Outbox*, consumidores idempotentes e fila de mensagens com falha.
- **Entrega:** GitHub Actions com testes, tipos, varredura de segredos e validação de manifestos Kubernetes.
- **Operação:** Docker, Terraform e Google Cloud, com logs, métricas e rastreamento distribuído.

## Tecnologias

| Área | Ferramentas |
|---|---|
| **Linguagens** | Python, SQL, Java, TypeScript |
| **Engenharia de dados** | PostgreSQL, DuckDB, Parquet, Amazon S3, Cavuca |
| **Ciência de dados** | scikit-learn, LightGBM, PyTorch, Jupyter |
| **Otimização** | OR-Tools, SCIP, HiGHS |
| **Inteligência artificial** | Claude, Nemotron, Amazon Bedrock e AgentCore, Strands, MCP, sentence-transformers, FAISS, BM25, cross-encoders |
| **Geoespacial** | PostGIS, QGIS e plugins, Rasterio, OpenCV |
| **DevOps e nuvem** | Docker, Kubernetes, GitHub Actions, Terraform, Google Cloud Platform (GCP), Linux |
| **Backend** | Spring Boot, Spring Cloud, FastAPI, REST, OpenAPI |
| **Mensageria** | Apache Kafka, RabbitMQ, Transactional Outbox, retry e dead-letter topics |
| **Observabilidade** | Grafana, Loki, Jaeger, Zipkin, ELK |

## Projetos selecionados

| Projeto | O que mostra |
|---|---|
| [**Cavuca**](https://github.com/EstevezCodando/Cavuca) | Biblioteca Python para extração de dados da web, crawlers e servidor MCP para clientes de IA. Construída sobre o [Scrapling](https://github.com/D4Vinci/Scrapling); acrescentei extração por esquema com validação de campos, novas tentativas em falhas temporárias e documentação em português |
| [**data-science-field-guide**](https://github.com/EstevezCodando/data-science-field-guide) [![CI](https://github.com/EstevezCodando/data-science-field-guide/actions/workflows/ci.yml/badge.svg)](https://github.com/EstevezCodando/data-science-field-guide/actions/workflows/ci.yml) | Decisões de ciência de dados organizadas por problema, da limpeza e das métricas ao vazamento de dados e à validação espacial. Cada ficha tem um experimento que qualquer pessoa pode rodar, testado no CI. Em inglês e português |
| [**rag_cookbook-ptbr**](https://github.com/EstevezCodando/rag_cookbook-ptbr) | Guia de RAG em português com benchmark sobre atos da ANEEL: chunking, busca híbrida, reranking, grafos, citação e avaliação com intervalos de confiança. Parte do conteúdo adapta materiais de terceiros, creditados no repositório |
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
