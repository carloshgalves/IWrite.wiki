# IWrite

O IWrite é uma aplicação web para planejamento, organização e escrita de livros. O projeto combina um backend Spring Boot com um frontend Next.js e evoluiu de um editor estruturado de manuscritos para uma plataforma com planejamento narrativo, histórico de cenas, notebook, metas, métricas pessoais de escrita, colaboração por livro e integração opcional com IA.

## Estado documentado

Este snapshot cobre o projeto até a PR #102, mergeada em 25 de junho de 2026.

Nesse ponto, o sistema já possuía:

- livros, seções, capítulos e cenas;
- editor TipTap com autosave e controle seguro de troca de cena;
- personagens, locais, itens e planejamento de cenas;
- outline, storyboard, kanban e seleção de cena por URL;
- exportação Markdown e DOCX;
- histórico de versões e restauração segura;
- notebook por livro;
- metas diárias e semanais;
- dashboard do livro e dashboard global do usuário;
- streaks e progresso de escrita por usuário;
- fundação multi-tenant e isolamento por tenant;
- ownership explícito de livros e colaboração por livro;
- ledger de contagem de palavras com idempotência, fingerprint, locking e rollback;
- deploy acadêmico com health check público;
- análise opcional de cenas por IA com saída estruturada e sem alteração automática do manuscrito.

## Stack principal

### Backend

- Java 21
- Spring Boot 3
- Spring Data JPA / Hibernate
- Spring AI
- PostgreSQL
- Flyway
- Maven Wrapper

### Frontend

- Next.js
- TypeScript
- Tailwind CSS
- TanStack Query
- TipTap
- Vitest
- Playwright

### Infraestrutura

- Docker Compose
- PostgreSQL em container
- GitHub Actions
- GitHub Container Registry
- deploy acadêmico automatizado
- API externa compatível com OpenAI, validada com Gemini

## Funcionalidade de IA

A primeira funcionalidade de IA em runtime foi entregue na PR #102.

Ela expõe:

```http
POST /api/scenes/{sceneId}/ai-analysis
```

A análise é opcional, somente leitura e retorna:

- resumo;
- tom;
- ritmo;
- pontos fortes;
- problemas encontrados;
- sugestões.

A IA fica isolada atrás da interface `WritingAssistant`, aceita provedores OpenAI-compatible por configuração, não persiste respostas e não altera a cena.

## Qualidade atual

- 359 testes backend aprovados;
- 90,3% de cobertura de linhas;
- 74,43% de cobertura de branches;
- build de produção aprovado;
- smoke test real com Gemini;
- smoke test real do endpoint de análise;
- revisão de segurança, transação, configuração de modelo e injeção de dependência.

## Princípios atuais

- O backend é a fonte de verdade para word count, progresso e autorização.
- Datas históricas de progresso são preservadas como registradas.
- Métricas produtivas não devem ser confundidas com alterações líquidas no manuscrito.
- Recursos de outro tenant devem ser indistinguíveis de recursos inexistentes.
- Ownership do livro e colaboração são validados no backend.
- Migrations antigas não são editadas; mudanças entram em novas versões Flyway.
- Chamadas externas não devem manter transações de banco abertas.
- Conteúdo do manuscrito, prompts, respostas e credenciais não são registrados em logs operacionais.
- Mudanças de alto risco são validadas por testes focados, suíte completa, auditoria e review de PR.

## Navegação

- [Roadmap e estado atual](Roadmap.md)
- [Diário de desenvolvimento](Development-Log.md)
- [Arquitetura](Architecture.md)
- [Decisões arquiteturais](Architectural-Decisions.md)
- [Migrations e evolução do banco](Database-Migrations.md)
- [Qualidade, testes e processo de revisão](Quality-and-Review.md)

## Próximos passos

Os próximos incrementos relacionados à IA são:

- interface frontend para disparar e exibir a análise;
- auditoria persistida de chamadas LLM com tokens, trace ID e política de retenção;
- rate limiting e controle de custo;
- análise de consistência do livro com contexto e RAG.
