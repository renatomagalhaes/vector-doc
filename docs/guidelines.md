# Diretrizes de Projeto (Guidelines)

Estas diretrizes asseguram que a base do sistema **VectorDoc** seja modular e projetada em conformidade com o MVP Corporativo de RAG orientado a IA moderna.

## 1. Arquitetura Orientada a Eventos (EDA)
A estabilidade no recebimento de arquivos grandes é crucial:
- **NUNCA** bloquear o processo principal do backend/API no momento do upload.
- Todo upload deve ser repassado diretamente como um evento de Job para uma fila como RabbitMQ. A fila dita o rastreio da aplicação.

## 2. API Aberta para IAs
O núcleo de entrada do sistema é primariamente feito pra interface de Agentes de IA:
- Documentar exaustivamente endpoints via **OpenAPI/Swagger** orientando descrições e schemas consumíveis por LMs e Code-Gens.
- Boas práticas do design RESTful com verbos corretos.

## 3. Gestão de Dados e Schemas Vetoriais (Advanced RAG Database)
A integração PostgreSQL + PGVector é a base do conhecimento armazenado. Contudo, as estratégias modernas demandam modelagem mais complexa do que uma tabela única simples:
- **Integridade Hierárquica:** Armazene os Metadados vinculados intimamente à estrutura hierárquica baseada nas **DocTags** geradas ao longo da conversão do *Docling* (Ex: Título > Seção 2 > Tabela A).
- **Esquemas de Busca Híbrida (Sparse+Dense):** O Banco deve ser planejado para armazenar simultaneamente indexação semântica densa (Vetores) e indexação tokenizada tradicional de *Full-Text-Search* (como **BM25/SPLADE**).
- **RRF (Reciprocal Rank Fusion):** Tabelas ou Views focadas na consolidação matemática de *scores* dos dois tipos de busca.

## 4. Pipeline de Extração Inteligente com Docling e Multi-Vetor
As técnicas primitivas de RAG que "picotam parágrafos" sem contexto não são adequadas para um produto corporativo:
- **Formatos Semânticos e DocTags:** O design converte origens de PDF/Imagens retendo a infraestrutura de dados intacta perante o modelo. *DocTags* atuam perfeitamente na hora de particionar para RAG, sinalizando "o que é uma legenda de foto" vs "o que é um corpo de e-mail" na query vetorial local.
- **Multidimensional Retrieval / ColBERT:** Iremos aplicar táticas de particionamento e vetorização densa refinada (Late Interaction / representações em nívell de multi-tokens), evadindo a diluição do cenário em fragmentos de embeddings genéricos amplos.
- No decorrer dos Sprints, é mandatário realizar métricas baseadas na fusão híbrida contra buscas single-vector clássicas para observar eficácia na extração técnica pontual e profunda.

## 5. Front-end como Interface Analítica Reativa
- Websockets evitam *polling* no acompanhamento da ingestão e conversão de PDFs robustos pelo background.
- O padrão estético "Liquid Apple" assegura interface limpa e animações reativas para dar peso premium corporativo ao design da prova de conceito.

## 6. Simplificando o Ciclo de Desenvolvimento Local (DevEx)
- Todo o ciclo opera sob *Container Orchestration* viabilizado pelos artefatos puros de **Docker/Compose/Makefile**.
