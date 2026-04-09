# VectorDoc

**Objetivo:** Desenvolver uma Prova de Conceito (POC) para um sistema de RAG (Retrieval-Augmented Generation) corporativo focado na ingestão assíncrona, processamento inteligente de múltiplos formatos de documentos, e armazenamento vetorial com técnicas de última geração.

## Visão Geral

O VectorDoc unifica uma API de alta eficiência para ingestões, processamento assíncrono flexível e análise avançada via **Docling**. Capaz de absorver desde plain text até PDFs complexos contendo elementos de layout ricos, tabelas e fórmulas matemáticas. Estes dados são estruturados nativamente (usando representações **DocTags** e Markdown) e permitem pipelines de Advanced RAG. No banco de dados final **PostgreSQL com PGVector**, combinaremos abordagens de retenção profundas, como Busca Híbrida (BM25 + Vetor Denso) e modelagens Multi-vector (ex: abordagens inspiradas no ColBERT) para mitigar perdas de precisão em jargões ou semântica densa.

## Arquitetura do Sistema

A arquitetura orientada a eventos garante escabilidade, desacoplando o recebimento rápido na web do processamento semântico denso utilizando mensageria e filas (**RabbitMQ**).

### Fluxo Principal

```mermaid
graph TD
    A[Usuário] -->|Upload de Arquivo PDF, PPTX, Imagem etc| B(API Python)
    B -->|Envia para Fila| C[RabbitMQ]
    C -->|Consome da Fila| D(Worker de Processamento Python)
    D -->|Conversão Inteligente Agnostic| E[Docling]
    E -->|Retorna Markdown/Dados Extraídos| D
    D -->|Executa VLM / Gera Embeddings Multi-Vetor| D
    D -->|Salva Arrays e Metadados Híbridos| F[PostgreSQL + PGVector]
```

### Processamento em Background

```mermaid
graph TD
    Start[Início Processamento] --> Consume[Consome da Fila]
    Consume --> Convert{Conversão com Docling}
    Convert -->|Preserva Hierarquia com DocTags| Markdown[Estrutura Markdown/JSON Unificado]
    Markdown --> Embed[Gera Embeddings Densos, Sparse/BM25 e/ou Multi-Vetor]
    Convert -->|Não/Erro| Error[Retry ou Trata Erro]
    Embed --> Save[Commit no PGVector]
    Save --> End[Fim Job / WebSocket Push Update]
```

### Sequência RAG Ingestion

```mermaid
sequenceDiagram
    participant U as Usuário
    participant API as API Python
    participant RMQ as RabbitMQ
    participant P as Processador
    participant DL as Docling (Information Extraction)
    participant DB as PostgreSQL (PGVector)

    U->>API: Envia Arquivos variados
    Note over API: Contrato Valida Mime-types
    API->>RMQ: Publica Evento na Fila
    API-->>U: Retorna Job ID Sucesso
    RMQ->>P: Entrega a spec do Arquivo
    P->>DL: Solicita Conversão (Heron Layout / OCR)
    DL-->>P: Envia Representação Rica (DocTags/DoclingDocument)
    Note over P: Calcula Estratégias Advanced RAG (Sparse+Dense)
    P->>DB: Persistência com Assinatura Vetorial e Tags
```

## Stack e Tecnologias

* **Back-end:** Python, FastAPI, RabbitMQ, Docling (integrável via MCP/LangChain).
* **Banco de Dados:** PostgreSQL com extensão nativa PGVector (suporte a RRF/BM25 via extensoes como `pg_search` ou similar).
* **Front-end:** React, TypeScript, UI/UX "Liquid Apple", WebSockets (Real-time tracking).
* **Engenharia e DevOps:** Docker, Makefile, **Spec-Driven Development** (Apoiando AI-Assisted Engineering).

## Documentação e Padrões (SDD)
Nesse ecossistema de arquitetura de alta performance guiado por Specs, confira as regras abaixo antes de gerar código:
- [Regras de Spec-Driven Development (SDD)](docs/sdd-rules.md)
- [Diretrizes de Arquitetura e Produto](docs/guidelines.md)
- [Habilidades Requeridas e Tecnologias (Stack)](docs/skills.md)
