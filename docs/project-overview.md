# VectorDoc: Visão Completa e Conceitos Arquiteturais

Este documento visa centralizar a explicação de negócio do **VectorDoc**, a metodologia de trabalho adotada pela equipe de engenharia em contato com IA (SDD) e as estratégias avançadas de **Embeddings** que garantem a eficiência corporativa do nosso modelo RAG (Retrieval-Augmented Generation).

---

## 1. O Projeto VectorDoc

O **VectorDoc** é uma Prova de Conceito (POC) de alta escalabilidade elaborada para resolver o gargalo em sistemas de IA Corporativa: **a Ingestão e Compreensão de documentos complexos**.

Muitos sistemas de QA (Perguntas e Respostas) com IA "quebram" quando os arquivos não são mero texto (como PDFs que possuem layouts em múltiplas colunas, planilhas aninhadas, ou relatórios preenchidos com tabelas e gráficos).

**O fluxo da nossa solução:**
1. A API recebe múltiplos formatos.
2. O sistema enfileira o processamento de forma assíncrona usando **RabbitMQ**.
3. O worker utiliza o pacote **Docling** para ler os arquivos. O Docling compreende nativamente as estruturas da página (tabelas, marcações, referências) repassando o resultado com exatidão num markup semântico.
4. Por fim, vetorizamos as sentenças nos variados modelos abordados na seção 3 e os injetamos num **PostgreSQL com PGVector**.

---

## 2. Metodologia: Spec-Driven Development (SDD) e Arquitetura Guiada por IA

No ecossistema atual de desenvolvimento — o que a Thoughtworks e outros líderes do setor apontam como **Engenharia Assistida por IA** —, o desenvolvimento não deve ser baseado no chamado "Vibe Coding" (jogar *prompts* aleatórios num Copilot e rezar para que as saídas e arquivos compilem em algo coeso). Isso gera lixo técnico.

Em vez disso, nós usamos o **Spec-Driven Development (SDD)**:

*   **A Spec é o Rei:** A Especificação Estruturada (os diagramas Markdown, o contrato *OpenAPI/Swagger* para nossa API, os testes unitários, o Schema JSON de uma fila RabbitMQ) atua como fonte rígida e inquestionável da nossa aplicação.
*   **O Agentic Workflow:**
    1. **Specify (Especificar):** Nós desenhamos exatamente como os endpoints irão se comunicar e que tipos exatos de payload enviarão para fila.
    2. **Plan (Planejar):** Roteamos em um documento (exatamente como estamos fazendo aqui).
    3. **Implement (Implementar):** A IA funciona como membro assistente e se ajusta para apenas preencher e validar os esqueletos e funções, sob obediência estrita aos Contratos criados na etapa 1 e 2.
    
**Exemplo Prático SDD:** Nossa API que faz *upload* do PDF não vai apenas "ser gerada". Primeiro nós documentamos explicitamente no *OpenAPI* o contrato que diz `A Rota deve se chamar /upload, receber multipart file, se errar retorna Code 422`. Depois, escrevemos o teste de borda Python `test_upload_rejeita_txt_vazio()`. Somente aí a implementação é concebida!

---

## 3. Avançado: Estratégias de Embeddings no VectorDoc

O uso de vetores básicos e solitários ficou no passado para soluções de escala. O **VectorDoc** planeja adotar um arcabouço robusto e multifacetado de recuperação inteligente da informação. Abaixo, elucidamos as camadas que operam em paralelo na nossa arquitetura **Advanced RAG**.

### 3.1. Busca por Vetores Densos (Dense Embeddings)
*   **Como funciona:** Sistemas comuns usando OpenAI Embeddings ou Sentence-Transformers "espremem" grandes parágrafos ou frases em um array de milhares de dimensões flutuantes (ex: `[-0.012, 0.450...]`).  Essa camada foca em "entender a ideia semântica" em vez da palavra restrita.
*   **Exemplo Prático:**
    *   *Documento no Banco:* "Em caso de delírios monetários não faturáveis, o contrato passa pra fase rescisória imediata."
    *   *Sua Pesquisa:* "Como eu cancelo a mensalidade?"
    *   *Ação:* Vetores densos vão cruzar a semântica de *fase rescisória* com *cancelar mensalidade* identificando a altíssima sintonia na ideia, e devolverão esse bloco (mesmo sem que as duas palavras exatas batam).

### 3.2. Busca Esparsa / Por Palavra-Chave (Sparse Retrieval / BM25)
*   **Como funciona:** Modelos que contabilizam "ocorrência vs importância de palavras". Um score TF-IDF ou BM25 vai mapear a exata localização em texto cru sem se importar com sinônimos ou conceitos, aguçando palavras incomuns ou raras (ex: SKUs, chaves PIX).
*   **Exemplo Prático:**
    *   *Documento no Banco:* Contém a string exata "Código de Erro ZTR-992B".
    *   *Sua Pesquisa:* "Tive um log na tela indicando ZTR-992B, o que fazer?"
    *   *Ação:* Vetores Densos iriam se confundir focando superficialmente na semântica de "log na tela". A busca *Esparsa* fisga o termo exótico "ZTR-992B" instantaneamente e crava no documento exato.

### 3.3. Reciprocal Rank Fusion (A Busca Híbrida)
*   **Como funciona:** A junção estratégica matemática das buscas 3.1 e 3.2. O banco joga os retornos da busca Densa e da busca Esparsa na tela e calcula um consolidado final ranqueando a melhor resposta.
*   **Exemplo Prático:**
    *   *Sua Pesquisa:* "Por que falhou o faturamento na filial com erro ZTR-992B?"
    *   *Ação Híbrida:* A Busca Densa rastreia no banco tudo alinhado ao sentido de *erro e filial*, a Busca Esparsa acha o *ZTR-992B*. O RRF consolida identificando o trecho perfeito de matriz corporativa informando "Na queda da tabela 9, ocorre falha administrativa erro ZTR-992B", atingindo eficácia plena.

### 3.4. Filtragem Estrutural Mapeada em DocTags (Metadados)
*   **Como funciona:** O Docling consegue reter hierarquia visual num documento e salvá-los localmente como "Metadados de Borda" ou `DocTags` anexadas aos vetores. Ele etiqueta o chunk textal demarcando `isso_é_uma_tabela`, `isso_é_título_nível_1`, `esta_é_legenda_da_imagem`.
*   **Exemplo Prático:**
    *   *Documento Físico:* Tem 200 parágrafos sobre lucro e no final uma Tabela contendo *Lucros em 2023.*
    *   *Sua Pesquisa para a IA:* "Veja na **tabela de faturamento** qual o lucro total para a unidade A".
    *   *Ação:* Sem DocTags, o RAG procuraria alucinadamente o bloco contendo a palavra *tabela de faturamento* na malha inteira, e possivelmente entregaria um parágrafo introdutório que o citou. Utilizando MetaFiltro, mandamos um comando claro ao banco de dados: `SELECT WHERE doc_tag='Table' AND...` encurtando o cálculo apenas nas Tabelas. Ignoramos páginas inteiras de forma limpa.

### 3.5. Multi-Vetor e Contextual / Late-Interaction (ColBERT)
*   **Como funciona:** Modelos que condensam um grande trecho no RAG podem ter *"amnesia"*, diluindo nuances se houver assuntos variados num mesmo parágrafo. Estratégias multi-vetor quebram essa barreira sem gerar confusão. Na abordagem **ColBERT**, cada fragmento pequeno (ou token) gera um vetor em separado, sem perder o elo ao seu documento "Pai". A busca é avaliada palavra a palavra (token nível), de forma cirúrgicamente meticulosa ("Late Interaction").
*   **Exemplo Prático:**
    *   *Contexto Geral no Banco:* Uma cláusula penal ultra-densa em um estatuto imenso ("Se infrações passíveis... blábláblá ... aplicar sanção de R$ 1.500 sobre reuso irrestrito de imagem..."). O vetor médio diluiria a palavra de R$1.500 no meio das 400 dimensões jurídicas do parágrafo.
    *   *Pesquisa do Usuário:* "Qual multa para reuso de imagem desautorizado?"
    *   *Ação:* Ao invés de checar quão distante "a pergunta está da média de leitura de um bloco imenso", o ColBERT escoriza os vetores do usuário ("multa", "reuso", "imagem") diretamente contra cada fragmentozinho autônomo individual salvo do estatuto no banco usando a métrica `MaxSim`. Ele aponta pontualmente o alvo microscópico do *token* que diz "sanção ... reuso irrestrito ... imagem". A precisão é granular sem perder a referência da matriz do sumário.
