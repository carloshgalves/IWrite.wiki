# Qualidade, testes e processo de revisão

## Objetivo

O processo de qualidade do IWrite precisa encontrar dois tipos de problema:

1. falhas diretamente observáveis por testes;
2. falhas semânticas difíceis de perceber, como vazamento entre tenants, retries incompatíveis, datas futuras após mudança de timezone, métricas inconsistentes, configuração insegura de provedores e transações abertas durante chamadas externas.

## Camadas de validação

### Testes focados

Executados durante a implementação para reduzir o ciclo de feedback.

Exemplos:

- service integration test da feature;
- migration test da versão nova;
- controller/MockMvc do contrato alterado;
- Spring context test para criação real de beans;
- teste de autorização cross-tenant/cross-book;
- teste de configuração de IA habilitada e desabilitada;
- frontend test do componente afetado.

### Suíte backend completa

No CMD do Windows:

```cmd
set "JAVA_HOME=C:\Program Files\Java\jdk-21"
set "PATH=%JAVA_HOME%\bin;%PATH%"
mvnw.cmd test
```

JDK 21 deve estar no `PATH`; definir apenas `JAVA_HOME` não é suficiente para o wrapper atual no Windows.

### Cobertura com JaCoCo

```cmd
mvnw.cmd clean test jacoco:report
```

Relatório:

```text
target/site/jacoco/index.html
```

Snapshot após a PR #102:

- line coverage: **90,3%**;
- branch coverage: **74,43%**;
- 359 testes backend;
- zero failures;
- zero errors.

### Suíte frontend

```cmd
cd web
npm.cmd run test
npm.cmd run build
cd ..
```

### Higiene do diff

```cmd
git diff --check
git status --short
git diff --stat
```

Warnings de LF → CRLF na working copy do Windows não equivalem a erro de whitespace.

## PostgreSQL real

Testes de:

- Flyway;
- constraints;
- locks;
- concorrência;
- SQL específico;
- rollback;
- backfill;

não devem depender apenas de banco em memória.

## Testes para integrações externas

Testes automatizados não devem depender de rede nem consumir créditos reais.

A estratégia adotada para IA foi:

- mock/fake do `WritingAssistant` nos testes de fluxo;
- captura das opções efetivas enviadas ao `ChatClient`;
- teste de contexto Spring com builder mockado;
- smoke test manual direto no provedor;
- smoke test manual do endpoint real;
- nenhuma chamada externa durante a suíte automatizada.

## Estratégia de review

### Antes do commit

Uma auditoria independente, findings-first, sem editar.

Ela deve procurar:

- bypass de autorização;
- migration incompleta;
- constraints ausentes;
- falha de concorrência;
- N+1 relevante;
- contrato HTTP incorreto;
- teste falso-verde;
- escopo acidental;
- exposição de segredo;
- default inseguro de provedor;
- transação envolvendo chamada de rede;
- incompatibilidade entre opções de modelo;
- logging de PII, manuscrito ou prompt.

### Correções

Todos os findings reais são agrupados e corrigidos em um único passe sempre que possível.

### Pull request

- um review geral;
- re-review focado quando uma correção altera lógica de produção;
- não pedir novo review completo após cada mudança pequena;
- documentar explicitamente o que ficou fora do escopo.

## Critérios de severidade

### Blocker

- corrupção de dados;
- acesso cross-tenant/cross-book;
- migration que pode falhar ou perder dados;
- segredo exposto;
- fluxo principal inutilizável;
- envio de chave ou conteúdo sensível para endpoint inesperado.

### High

- autorização contornável;
- lost update;
- retry que duplica evento;
- erro de timezone que altera métricas persistentes;
- constraint essencial apenas na aplicação;
- chamada externa mantendo conexão do banco ocupada;
- incompatibilidade de configuração que impede inicialização.

### Medium

- contrato inconsistente;
- caso relevante sem teste;
- performance problemática em uso normal;
- estado de UI incorreto ao navegar;
- teste dependente de variável externa do terminal;
- fallback ou erro 503 insuficientemente testado.

### Low

- melhoria concreta de baixo risco sem impacto de segurança ou integridade.

## Exemplos de findings reais já encontrados

### Editor, progresso e colaboração

- estado de contribuidor permanecia ativo ao trocar de livro;
- mudança de timezone poderia transformar registros antigos em datas futuras e inflar o melhor streak;
- atividade com saldo líquido zero desaparecia do detalhamento;
- autosave antigo poderia atuar sobre outra cena;
- retries exigiram fingerprint, não apenas chave idempotente;
- mutações de colaboradores precisavam de lock no livro;
- dashboards precisavam respeitar revogação de acesso.

### Integração de IA — PR #102

- default de base URL apontava para proxy acadêmico;
- chamada ao LLM estava dentro de transação read-only;
- path hardcoded quebrava `/v1/chat/completions`;
- `contentText` podia divergir do TipTap JSON;
- `temperature` e `maxTokens` eram incompatíveis com modelos de raciocínio;
- defaults do Spring AI precisavam ser neutralizados;
- dois construtores impediram criação do bean;
- teste de IA desabilitada herdava variáveis externas.

## Segurança de logs de IA

Atualmente são registrados:

- modelo;
- latência;
- outcome;
- categoria segura de falha.

Não são registrados:

- API key;
- corpo integral da cena;
- prompt;
- resposta;
- body bruto do erro do provedor.

Tokens, trace ID e custo estimado permanecem como evolução futura da Issue #59.

## Estado de lint

No snapshot documentado, `npm run lint` não era utilizável de forma não interativa porque o Next solicitava criação de configuração ESLint.

Isso é dívida de tooling, não motivo para alterar o escopo de uma feature de domínio.

## Registro de resultados

A descrição final da PR deve informar:

- número exato de testes backend;
- failures, errors e skipped;
- número de testes frontend quando aplicável;
- cobertura JaCoCo quando relevante;
- resultado do build;
- migration test executado;
- smoke test manual de integração externa quando aplicável;
- `git diff --check`;
- riscos conhecidos e itens fora de escopo;
- Issues fechadas, relacionadas ou parcialmente atendidas.
