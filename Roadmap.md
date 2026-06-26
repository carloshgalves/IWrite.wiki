# Roadmap e estado atual

## Estado consolidado até a PR #102

### Concluído

- **MVP estrutural:** livros, seções, capítulos e cenas.
- **Experiência de escrita:** workspace, outline, editor TipTap, autosave, focus mode e seleção de cena por URL.
- **Planejamento narrativo:** personagens, locais, itens, planejamento de cenas, storyboard e kanban.
- **Organização:** notebook por livro e categorias/notas.
- **Exportação:** Markdown e DOCX.
- **Histórico:** snapshots de cena, restauração, revisão de conteúdo e proteção contra sobrescrita concorrente.
- **Metas e progresso:** metas diárias e semanais, streak, dashboard do livro e dashboard global do usuário.
- **Qualidade:** testes backend/frontend, E2E, CI e cobertura JaCoCo.
- **Multi-tenancy:** tenant pessoal, usuário, timezone e isolamento progressivo dos principais domínios.
- **B7a:** ownership de progresso e schedules por usuário.
- **B7b:** data efetiva de escrita derivada do timezone do usuário.
- **B7c:** idempotência, fingerprint, locking e integridade do ledger.
- **B7d-a:** dashboard pessoal, contribuições registradas e separação entre métricas pessoais e compartilhadas.
- **C1:** ownership explícito de livro, colaboradores e autorização book-scoped.
- **Deploy acadêmico:** endpoint `/ping`, workflow preservado e migration head V26.
- **IA backend v1:** análise opcional de cena, somente leitura, estruturada e integrada a provedor OpenAI-compatible.

## IA — estado atual

A PR #102 entregou o backend da Issue #60:

- endpoint de análise;
- adapter de provedor;
- saída estruturada;
- autorização;
- limites de entrada;
- fallback;
- tratamento seguro de erros;
- logs operacionais;
- testes e smoke real.

Ainda não foram concluídos:

- interface frontend;
- auditoria persistida com tokens e trace ID;
- rate limiting;
- medição de custo;
- histórico de análises;
- RAG sobre o livro.

## Próximas fases prioritárias

1. **Frontend da análise de cenas**
   - campo de foco opcional;
   - loading e erro seguro;
   - painel com as seis seções;
   - reset ao trocar de cena;
   - sem persistência ou edição automática.

2. **Issue #59 — auditoria LLM**
   - trace/correlation ID;
   - tokens de entrada e saída;
   - modelo e latência persistidos;
   - custo estimado;
   - política de retenção;
   - versão/hash do prompt;
   - métricas agregadas.

3. **C2 — convites e Resend**
   - token seguro;
   - hash persistido;
   - expiração;
   - uso único;
   - revogação;
   - reenvio;
   - aceite transacional.

4. **Segurança e produto para IA**
   - rate limiting;
   - quotas e planos;
   - circuit breaker;
   - política de dados e provedor.

5. **Consistência de livro com RAG**
   - contexto de personagens, locais, itens, notas e cenas;
   - recuperação de trechos relevantes;
   - findings com fontes internas;
   - evals de precisão e falsos positivos.

## Adiado

- **B7d-b — atividade geral de projeto e activity streaks.**

Foi adiada porque não bloqueia colaboração, entrega acadêmica nem a primeira funcionalidade de IA e exigiria instrumentação transversal em muitos módulos.

## Critério de prioridade

1. segurança e isolamento;
2. entregas obrigatórias da disciplina;
3. integridade de dados;
4. experiência de uso;
5. custo e observabilidade;
6. refinamentos e métricas secundárias.

## Definição de concluído por fase

Uma fase só é considerada concluída quando:

- migrations aplicam em PostgreSQL real quando houver mudança de schema;
- testes focados passam;
- suíte backend completa passa;
- suíte frontend e build passam quando houver alteração de contrato/UI;
- cobertura mínima exigida é verificada;
- `git diff --check` passa;
- findings de auditoria são classificados e corrigidos em lote;
- review da PR não deixa blocker ou high finding sem resolução;
- integrações externas recebem smoke test controlado;
- documentação é atualizada após o merge.
