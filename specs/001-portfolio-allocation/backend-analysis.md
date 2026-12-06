# Análise cruzada — INV-0006 backend C01

**Data:** 2026-12-04. **Escopo:** [spec](spec.md), [contrato C01](../../contracts/portfolio/v1/openapi.json), [plano backend](backend-plan.md), [tarefas backend](backend-tasks.md), [desenho do banco](../../docs/database-design.md) e constituição. Esta análise complementa a [análise do contrato](analysis.md); as tarefas de contrato em `tasks.md` já estão concluídas. A checagem de pré-requisitos Spec Kit localizou a feature 001 e os seus artefatos canônicos. A revisão das tarefas backend auxiliares foi feita separadamente, sem afirmar que o comando Spec Kit as executou.

## Resultado

| ID | Categoria | Severidade | Achado e resolução |
|---|---|---|---|
| I1 | Inconsistência | MÉDIA, resolvida | O rascunho apontava para `.github/workflows/test.yml`; o workflow real em backend `develop` é `.github/workflows/ci.yml`. T021 agora usa o caminho existente, ativa o teste e acrescenta PostgreSQL 17 descartável. |
| I2 | Critério de teste | MÉDIA, resolvida | A verificação final dizia apenas lint, typecheck e pytest. T002/T021 agora fixam Ruff e mypy, comandos reproduzíveis e execução obrigatória das suítes de API, contrato e PostgreSQL. |
| I3 | Segurança de dados de teste | MÉDIA, resolvida | Migration de downgrade/re-upgrade precisa de banco descartável. T004/T009 exigem URL de teste marcada e recusam banco não marcado. |

US1 (carteira vazia, originais e posições) está coberto por T005–T014; US2 (árvore e pesos) por T007–T009 e T015–T018. Revisões, concorrência e OpenAPI têm testes próprios em T019–T020. T001–T004 preparam o scaffold e T021–T022 fazem o gate de entrega. São 22 tarefas, todas vinculadas a esses requisitos ou à verificação; não há tarefa de valuation, provider, score ou otimizador. O contrato contém a interface de US3, mas sua implementação financeira continua bloqueada pelas features 002–004 e fora de INV-0006.

A constituição está preservada: especificação e card rastreáveis, valores originais e desconhecidos separados de zero, API/domínio/persistência no backend, PR para `develop` sem merge de agente. Nenhum conflito crítico foi identificado no recorte C01. O plano define critérios verificáveis; os resultados de runtime, migrations, testes e CI só poderão ser registrados depois da implementação real.

## Gate

INV-0006 pode entrar em READY para trabalho de Luna em worktree próprio criado de backend `develop`. REVIEW exige as 22 tarefas completas, testes reais e PR para aprovação do proprietário. Esta análise não aprova extensão de mercado, recomendação de compra ou promoção a `main`.
