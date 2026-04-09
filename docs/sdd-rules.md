# Spec-Driven Development (SDD) no VectorDoc

Nós somos rigorosos praticantes da metodologia **Spec-Driven Development** (SDD). Hoje, embasados nas abordagens mais recentes propostas pela comunidade técnica e por referências como a Thoughtworks, o **SDD no contexto de IA** não é apenas sobre planejar antes de codificar. 

Trata-se de uma **Engenharia Assistida por Inteligência Artificial**. A premissa central de nosso repositório é que as especificações comportamentais formalizadas (em Markdown, OpenAPI, Schemas) compõem nossa **fonte autoritativa de verdade**, e nós colaboramos com assistentes de IA que leem, inferem e impulsionam o projeto derivado unicamente deste guia. Relegando os dias imprevisíveis do mero "Vibe Coding" para o passado.

## A Dinâmica SDD com Componente de IA
Nossa equipe encara os IAs e Copilots como desenvolvedores delegados, seguindo nosso fluxo:

1. **Especificar (Specify):** Detalhamos funcionalmente os requisitos arquiteturais em documentos consistentes antes de encostar na base de código funcional.
2. **Planejar (Plan):** Traduzimos a intenção para estruturas precisas. Por ex: criamos definições Pydantic ou mocks focados em validação antes de processá-los com algoritmos visuais no Python.
3. **Tarefar (Task):** Quebramos a intenção em pequenos blocos testáveis e isolados.
4. **Implementar (Implement):** Usamos da nossa especificação enxuta e restrita para gerar rapidamente o boilerplate e refactor assistido via Agentes de IA/LLMs. A revisão humana é a barragem final contra alucinações (Human-in-the-Loop).

## Na Prática: Implementando SDD no Repositório

### 1. API Contract-First (Como a porta de entrada)
A documentação da OpenAPI/Swagger é vital porque provê um "Prompt-Perfeito" padronizado aos Agentes e também previne falhas graves de interoperabilidade entre nosso FrontEnd e as APIs do Backend no FastAPI. Toda rota começa na definição da interface de input.

### 2. Event Payload e Processamento Controlado
Mensagens numa fila (RabbitMQ) são as veias do processamento do Rabbit. 
- Todo Payload JSON assíncrono publicado para gerar PDFs via Docling passa sempre por validação formal do objeto no Python. Desenhar o Schema do Queueing Message antes da linha ser digitada é lei. A Inteligência Sistêmica reside fundamentalmente nesta infraestrutura combinada.

### 3. Database Schemalization
Tanto para Metadata quanto Vetores do `PGVector`, nada de escrever migratios "rápidas e perigosas". Defina no Modelo relacional em diagramas textuais, descreva a intenção e deixe que o banco se adapte à essa especificação validativa documentada nas *guidelines*.

### 4. Spec via Testes (Reforço Contínuo)
As especificações devem ser reforçáveis na C.I. (Integração Contínua) automaticamente. Usamos testes unitários de borda para provar que a Especificação de Requisito que montamos — de que o endpoint de RAG bloqueia um arquivo incorreto ou reestrutura corretamente dados Docling complexos — procede. Assim, as nossas "Specs" se mantêm coesas enquanto os agentes refinam a base de código contida em torno de seus testes.

**A Regra de Ouro:**
O fluxo no VectorDoc é **estrito**. Começamos pela fundação declarada na Documentação; passamos aos contratos da API ou Payload e blindamos via um Teste Inicial. Só então escrevemos código. Se você ignorar as Regras Declarativas e apenas construir do zero "esperando funcionar", estará violando os termos de coesão impulsionados pelo Spec-Driven Development e o Agentic Engineering.
