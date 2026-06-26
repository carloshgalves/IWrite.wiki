# Arquitetura

## Visão geral

O IWrite usa uma arquitetura web separada em backend e frontend.

```text
Next.js / TypeScript
        ↓ REST
Spring Boot / Java 21
        ├── JPA → PostgreSQL / Flyway
        └── Spring AI → provedor OpenAI-compatible
```

## Backend

### Organização por domínio

Os pacotes são separados por áreas funcionais, entre elas:

- `book`;
- `section`;
- `chapter`;
- `scene`;
- `sceneversion`;
- `character`;
- `location`;
- `item`;
- `notebook`;
- `outline`;
- `dashboard`;
- `writingprogress`;
- `tenant`;
- `user`;
- `export`;
- `health`.

Cada domínio normalmente possui:

- controller;
- DTOs;
- entity;
- repository;
- service;
- testes unitários ou de integração conforme o risco.

### Hierarquia principal do manuscrito

```text
Tenant
└── Book
    ├── Owner
    ├── BookCollaborator
    ├── BookSection
    │   └── Chapter
    │       └── Scene
    │           └── SceneVersion
    ├── Character
    ├── Location
    ├── Item
    ├── NotebookCategory
    │   └── NotebookNote
    ├── BookWritingSchedule
    ├── DailyWritingProgress
    └── BookWordCountEvent
```

O acesso a recursos aninhados é resolvido pela relação com o livro. O backend distingue owner e collaborator e restringe operações exclusivas do proprietário.

## Ownership e colaboração

A PR #98 introduziu:

- `owner_user_id` em `books`;
- entidade `BookCollaborator`;
- listagem apenas de livros acessíveis;
- gerenciamento de colaboradores restrito ao owner;
- exclusão do livro restrita ao owner;
- edição de manuscrito e planejamento disponível para owner e collaborator;
- autorização book-scoped aplicada a recursos aninhados;
- `accessLevel` exposto ao frontend;
- lock pessimista do livro em mutações de colaboradores.

## Editor e conteúdo

A cena possui conteúdo estruturado e texto normalizado para cálculo de palavras.

O frontend usa TipTap, mas o backend continua responsável por:

- validar revisões;
- calcular word count;
- manter ledger;
- atualizar daily progress;
- preservar histórico;
- impedir retries incompatíveis;
- produzir o texto canônico enviado à análise de IA.

Para a análise de cena, o backend tenta renderizar primeiro `contentJson` com o renderizador TipTap compartilhado e usa `contentText` como fallback.

### Concorrência

`contentRevision` protege contra sobrescrita de conteúdo mais novo.

Operações sensíveis usam:

- optimistic concurrency para revisão de conteúdo;
- pessimistic locking para o agregado de palavras do livro;
- `operationId` para idempotência;
- fingerprint para garantir que a mesma chave não seja reutilizada com outra requisição.

## Ledger e progresso

O sistema diferencia três conceitos:

1. **Estado atual do manuscrito** — total de palavras existentes.
2. **Palavras produtivas** — crescimento considerado escrita produtiva.
3. **Ajustes do manuscrito** — alterações líquidas que não devem inflar produtividade.

O ledger registra mutações imutáveis. O daily progress agrega por:

```text
user + book + progress_date
```

Datas de escrita são derivadas de um instante UTC e do timezone efetivo do usuário.

## Dashboards

### Dashboard do livro

Separa:

- métricas compartilhadas do manuscrito;
- `myWriting.progress` pessoal;
- `myWriting.schedule` pessoal;
- planejamento e distribuição das cenas;
- contribuições registradas.

### Dashboard global

`GET /api/dashboard/me` agrega atividade pessoal entre livros acessíveis no tenant atual, respeitando:

- palavras produtivas;
- ajustes;
- dias positivos distintos;
- timezone efetivo;
- datas históricas persistidas;
- exclusão de datas futuras relativas ao novo timezone;
- revogação de acesso a livros.

## Integração com IA

A PR #102 adicionou a primeira funcionalidade de IA em runtime.

### Fluxo

```text
SceneController
    ↓
SceneAnalysisService
    ├── resolve tenant, usuário e cena autorizada
    ├── renderiza o texto canônico
    ├── limita tamanho da cena e foco
    └── encerra a transação
            ↓
WritingAssistant
    ├── OpenAiWritingAssistant
    └── DisabledWritingAssistant
            ↓
Spring AI ChatClient
            ↓
API OpenAI-compatible
```

### Contrato

```http
POST /api/scenes/{sceneId}/ai-analysis
```

Resposta estruturada:

```json
{
  "summary": "...",
  "tone": "...",
  "pacing": "...",
  "strengths": [],
  "issues": [],
  "suggestions": []
}
```

### Propriedades arquiteturais

- `WritingAssistant` isola o restante do sistema do provedor;
- `OpenAiWritingAssistant` usa Spring AI;
- `DisabledWritingAssistant` mantém a aplicação operacional sem IA;
- a chamada externa ocorre fora da transação de banco;
- a cena é tratada como dado não confiável, não como instrução;
- a saída é desserializada para um DTO estruturado;
- falhas do provedor viram `503 Service Unavailable`;
- modelo, opções e endpoint são configuráveis por ambiente;
- logs registram metadados seguros, sem conteúdo do manuscrito.

## Frontend

O frontend utiliza:

- App Router do Next.js;
- TypeScript;
- TanStack Query para dados remotos;
- TipTap no editor;
- componentes específicos para workspace, outline, dashboards, planejamento e notebook.

Estados de salvamento incluem:

- salvo;
- alterações não salvas;
- salvando;
- erro ao salvar.

A troca de cena cancela ou invalida callbacks antigos para impedir gravação cruzada.

A interface da análise de IA ainda não fazia parte do snapshot da PR #102; o backend já expunha o contrato necessário.

## Banco e migrations

Flyway é a única forma aceita para evolução de schema.

Regras:

- migrations antigas não são alteradas;
- mudanças incompatíveis seguem o padrão nullable → backfill → constraint;
- migrations críticas recebem teste explícito de versão anterior para versão nova;
- PostgreSQL real é usado para validar locks, constraints, índices e SQL específico.

## Deploy acadêmico

A PR #101 adicionou:

- endpoint público `GET /ping`;
- resposta com `status`, `service` e timestamp UTC;
- preservação do workflow acadêmico;
- correção do backfill de colaboradores em V26;
- compatibilidade com o deploy do GitHub Classroom.

## Isolamento e segurança

- todo livro pertence a um tenant;
- todo livro possui owner;
- colaboradores possuem acesso explícito por livro;
- recursos aninhados são resolvidos pela cadeia até o livro;
- UUID conhecido não concede acesso;
- recurso estrangeiro e recurso inexistente usam resposta pública equivalente;
- progresso pessoal é limitado pelo usuário atual;
- análise de IA usa a mesma autorização book-scoped;
- chaves externas ficam em variáveis de ambiente;
- prompts, respostas e manuscritos não são logados.
