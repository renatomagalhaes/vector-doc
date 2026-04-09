# Configuração de Skills e Stack Tecnológica

O desenvolvimento do **VectorDoc** exige o domínio das seguintes áreas e tecnologias, fundamentais para operar eficientemente e escalar uma POC de sistema RAG corporativo.

## 🐍 Backend
* **Linguagem Principal:** Python.
* **Framework Web:** [FastAPI](https://fastapi.tiangolo.com/), visando performance asíncrona e validação robusta baseada em contratos claros.
* **Manipulação e Extração de Documentos:** Adoção profunda da biblioteca [Docling](https://www.docling.ai). O foco vai bem além de simular conversões de PDF. É necessário dominar:
  - **Extração Semântica e Multi-formato:** Extração massiva a partir de PDF, DOCX, PPTX, XLSX, HTML, Imagens e áudio WebVTT.
  - **Compreensão de Estrutura:** Utilização de modelos semânticos avançados (Heron layout model) preservando estruturas como tabelas e código-fonte gerando **DocTags** essenciais.
  - **Integração de Sistema AI:** Integrações com LangChain, Crew AI e uso de *MCP Server protocolos*.
  - **Visão e ASR:** Manipulação via VLMs (Visual Language Models como GraniteDocling).
* **Mensageria Assíncrona e Filas:** RabbitMQ. Design sólido para isolamento de carga nas integrações de background.
* **Banco de Dados:** PostgreSQL relacional. A extensão **PGVector** será alavancada junto com extensões textuais.
* **IA/Embeddings e Advanced RAG:** Experiência mandatório em montar e avaliar pipelines modernas de Retrieval:
  - **Busca Híbrida (Sparse + Dense):** Mesclar *Embeddings Convencionais* (Semântica densa) com pesquisa via BM25/SPLADE (palavras-chave exatas como SKUs, jargões).
  - **ColBERT / Multi-Vector Retrieval:** Prática em dividir um chunk não em um único vetor médio de contexto raso, mas em representações finas em nível de *token* ou proposições, capturando altíssima precisão.
  - Uso sofisticado de Metadados: Acoplar o uso nativo das **DocTags** do *Docling* com *Metadata Filtering* nos bancos para estreitar a busca do RAG de forma aguçada sob demanda de IA.
* **Design de APIs e GenAI:** Especificação RESTful em conformidade com **OpenAPI/Swagger**.
* **Testes e Controle da Qualidade:** Prática com testes unitários modulares e *Supervisor* para alta disponibilidade de Daemons de fila.

## 🎨 Frontend
* **Core:** React (Ecossistemas e tooling JavaScript/TypeScript estrito).
* **Real-time e Notificações:** Uso de WebSockets para dar um feedback reativo e em tempo real sobre o pipeline assíncrono.
* **UI/UX ("Liquid Apple" style):** Adoção de visual clean e focado em microanimações. O sistema não precisa ser "travado" visualmente.

## ⚙️ DevOps & Infraestrutura
* **Conteinerização:** Docker para todo artefato executável local ou cloud.
* **Orquestração:** Domínio do Docker Compose aliado às automações mantidas por `Makefile`.
