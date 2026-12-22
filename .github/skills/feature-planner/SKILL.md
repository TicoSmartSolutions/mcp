---
name: feature-planner
description: Plan a new feature, enhancement, integration or refactor in any Python or JavaScript/TypeScript project (single or multi-repository) and produce a Markdown development plan with objective, scope, business rules, functional and non-functional requirements, dependencies and prerequisites, validation, Definition of Done and a list of TODOs, each assigned to a sub-agent. Use when the user asks to plan, design, scope or break down a feature (e.g. "planeje a FEAT-001", "crie o plano de desenvolvimento"), even if the word "plan" is not used.
---

## Feature Planning

Investigate the request and the affected repositories **read-only**, turn it into a self-contained development plan in Markdown, and break the work into small TODOs that can each be delegated to one sub-agent. The plan is the deliverable: do not write production code or tests while planning.

- This file is in English; the **plan content is written in PT-BR** (well-known technical terms may stay in English).
- Base everything on the request, the **current code on disk** and the project conventions. Never invent behavior: anything unclear goes to **Decisões e Ambiguidades** with a recommended resolution.

## Workflow

### 1. Understand the request

- Identify the feature ID (e.g. `FEAT-001`, when the project uses one) and title, the requirement type (new feature / new module / enhancement / bug fix / refactor / integration) and who is impacted (end users, administrators, API consumers, internal jobs).
- If a point blocks the plan (business rule, pricing, permission, external provider, scope), ask the user with the `ask_user` tool before going further. Non-blocking doubts are recorded in the plan with a suggested resolution.

### 2. Investigate the codebase (read-only)

- Read `AGENTS.md`, `README.md` and the workspace structure to decide **which repositories/packages** the feature touches and the cross-repo flows involved.
- In each affected repository, read its instructions (`.github/instructions/`, `AGENTS.md`/`README.md`) and the relevant product docs (`docs/`).
- Read the engineering standards in `.github/instructions/`: `code.instructions.md`, `quality.instructions.md` and `design-patterns.instructions.md` (especially section 3: signals → pattern, responsibilities and anti-patterns). The plan's design must follow them.
- Read the existing code that will be changed or reused (routes, controllers, DTOs, models, services, jobs, frontend pages/hooks, i18n, tests). Reuse existing modules, helpers, services, abstractions (strategies, adapters, factories, decorators, chains, observers), feature flags and patterns instead of proposing new ones.
- Only read-only commands are allowed (`git status`, `git log`, `git diff`, `git show`, searches). Do not run migrations, tests or the app.

### 3. Define the requirements

Write each item with a stable ID so it can be traced to TODOs:

- **Objetivo**: the problem, the expected outcome and measurable success criteria.
- **Escopo**: what is in scope and, explicitly, what is out of scope.
- **Regras de Negócio (`RN-*`)**: eligibility, limits, calculations, state transitions, permissions, pricing, deadlines, uniqueness, ordering.
- **Requisitos Funcionais (`RF-*`)**: what the system must do — endpoints/screens/jobs, inputs and outputs, status codes, side effects (DB, webhooks, e-mails, notifications, queues), error cases with user-facing messages. Reference the `RN-*` each one implements.
- **Requisitos Não Funcionais (`RNF-*`)**: authentication and authorization (ownership, roles, permissions), input validation, data integrity (transactions, idempotency, constraints), i18n (supported locales), performance (pagination, N+1, limits, timeouts), observability (structured logs without PII, audit, alerts), resilience (external failures, retries, fallbacks), security, maintainability (SOLID, design patterns, extension points), backwards compatibility and feature flags.
- **Dependências e Pré-requisitos**: required repositories and their order (e.g. shared library model + migration and package release before consumer changes), external services and credentials/secrets (names only, never values), infra changes (infrastructure as code), feature flags, data backfills, and blocking decisions from the business.

### 4. Design the code architecture

Decide how the code will be organized **before** breaking it into TODOs, following `design-patterns.instructions.md` (section 3) and the SOLID principles of `quality.instructions.md`:

- Split the solution into components with a single responsibility each (DTOs, routes, controllers, services, shared library abstractions, jobs, frontend components/hooks) and place each one in the right layer and repository.
- Look for the signals of section 3.2 in the requirements (variation per provider/type/plan, external integrations, cross-cutting concerns, chained rules, status transitions, several reactions to an event, complex object creation) and choose the pattern that solves each one. Prefer **extending an existing abstraction** over creating a new one.
- Define the contracts (`ABC`/`Protocol`, DTOs, enums) and the extension points, so that a future variant (new provider, type or plan) is added with a new class instead of changing existing ones (open/closed).
- Avoid over-engineering: with a single implementation and no expected variation, plan a simple function/class and record why no pattern was needed.
- Record the result in section **9. Arquitetura e Fluxo** (table *Design de código*) and in the **Design** field of each TODO.

### 5. Break the work into TODOs

Create small, verifiable TODOs (`T-01`, `T-02`, …). Each TODO must be executable by one sub-agent **without re-investigating** the feature, so it must carry all the context it needs.

Assign each TODO to exactly one agent:

| Agent | Use for |
| --- | --- |
| `SoftwareEngineer` | Implementation: models, migrations, DTOs, controllers, routes, services, jobs, frontend, configs, docs, including security hardening (authz, secrets, webhook signature, SSRF, etc.). |
| `TranslationEngineer` | i18n of new or changed strings in the project's catalogs (only when the project has i18n). |

Code review, backend tests, E2E tests and QA are **not** planned here: they are planned after the implementation by the next skills of the pipeline (step 9), which read the real code.

Rules for TODOs:

- One TODO = one agent, one repository, one cohesive change. Split anything bigger.
- Record **dependencies** (`depends_on`) for every real prerequisite only; independent TODOs stay independent so they can run in parallel.
- Group TODOs into **execution waves**: a wave only contains TODOs whose dependencies are all in previous waves. TODOs in the same wave must not edit the same files.
- TODOs whose validation runs a **database** test suite go into the sequential **DB test queue** (one suite at a time, so they never share the test database), even when they are in the same wave. Unit tests without database and E2E tests that stub the backend do not need the queue.
- Every `RN-*`, `RF-*` and `RNF-*` must map to at least one TODO (traceability table).
- Every `SoftwareEngineer` TODO carries a **Design** field from step 4: responsibilities, abstractions to reuse or extend, pattern to apply with its justification (or "sem padrão" and why) and the reference implementation to follow.
- Always finish with a TODO to update cross-repo docs when applicable (`AGENTS.md`, product docs in `docs/`).

### 6. Write the plan file

Fill **every** section of the template below and save it as `.github/plans/<FEATURE-ID>_<slug>.plan.md` (create the folder if needed; without a feature ID, use `<slug>` alone in this and the following plans), unless the user asked for another location. In a multi-repository workspace, keep all plans in the `.github/plans/` of the repository that holds these agents and skills, regardless of where the code changes happen. If the session `todos`/`todo_deps` tables are available, mirror the TODOs and their dependencies there as well.

````markdown
---
name: <FEATURE-ID> — <Título>
overview: <uma frase: tipo, repositórios afetados, nº de TODOs>
status: draft
todos:
  - id: T-01
    content: <título curto>
    agent: SoftwareEngineer
    repo: <repo>
    depends_on: []
    status: pending
---

# Plano de Desenvolvimento — <FEATURE-ID> <Título>

## 1. Objetivo
<problema, resultado esperado e critérios de sucesso mensuráveis>

## 2. Contexto
| Item | Valor |
| --- | --- |
| Tipo | <nova feature / ajuste / bug fix / refactor / integração> |
| Público impactado | <usuário final / administrador / consumidor da API / interno> |
| Repositórios | <lista> |
| Feature flag | <nome ou "não se aplica"> |

## 3. Escopo
### Dentro do escopo
- ...
### Fora do escopo
- ...

## 4. Regras de Negócio
| ID | Regra | Fonte |
| --- | --- | --- |
| RN-1 | ... | <pedido do usuário / doc / código existente> |

## 5. Requisitos Funcionais
| ID | Requisito | Regras | Repositório |
| --- | --- | --- | --- |
| RF-1 | ... | RN-1 | ... |

## 6. Requisitos Não Funcionais
| ID | Categoria | Requisito |
| --- | --- | --- |
| RNF-1 | Segurança | ... |
| RNF-2 | Manutenibilidade | <padrões/pontos de extensão exigidos, ex.: novo provedor sem alterar os existentes> |

## 7. Dependências e Pré-requisitos
- **Ordem entre repositórios**: ...
- **Serviços externos e secrets**: ...
- **Infraestrutura**: ...
- **Dados / migrações / backfill**: ...
- **Decisões de negócio pendentes**: ...

## 8. Decisões e Ambiguidades
| # | Categoria | Questão | Resolução recomendada | Status |
| --- | --- | --- | --- | --- |
| 1 | ... | ... | ... | <aberta / confirmada> |

## 9. Arquitetura e Fluxo
<diagramas Mermaid (sequência e/ou ER) e descrição do fluxo entre repositórios>

### Design de código
| Componente | Camada / Repositório | Responsabilidade | Padrão / Princípio | Justificativa | Referência existente |
| --- | --- | --- | --- | --- | --- |
| <classe/módulo> | <service / controller / biblioteca compartilhada> | <uma responsabilidade> | <Strategy / Adapter / ... / sem padrão> | <sinal da seção 3.2 de `design-patterns.instructions.md` ou por que não precisa> | <arquivo/classe a seguir ou estender> |

<pontos de extensão: como adicionar uma nova variante sem alterar o código existente>

## 10. Riscos
| Risco | Impacto | Mitigação |
| --- | --- | --- |

## 11. TODOs
| ID | Título | Agente | Repositório | Depende de | Onda | Requisitos |
| --- | --- | --- | --- | --- | --- | --- |
| T-01 | ... | SoftwareEngineer | ... | — | 1 | RF-1, RN-1 |

### T-01 — <título>
- **Agente**: <agente>
- **Repositório**: <repo>
- **Depende de**: <IDs ou —>
- **Requisitos cobertos**: <RN/RF/RNF>
- **Arquivos**: criar `<path>` · modificar `<path>`
- **Descrição**: <o que fazer, contratos (DTOs, enums, endpoints, payloads), padrões a reutilizar>
- **Design**: <responsabilidades, abstrações a reutilizar/estender, padrão de projeto e justificativa (ou "sem padrão" e por quê), referência existente>
- **Critérios de aceite**:
  - [ ] ...
  - [ ] Código segue `code.instructions.md`, `quality.instructions.md` e o design definido (`design-patterns.instructions.md`).
- **Validação**: <comando(s) exatos do repositório, ex.: testes com cobertura, lint e build>

## 12. Plano de Execução
| Onda | TODOs | Paralelizável | Observação |
| --- | --- | --- | --- |
| 1 | T-01, T-02 | sim | suites de teste sempre em sequência |

## 13. Validação
- **Lint / build**: ...
- **Revisão de código**: `<FEATURE-ID>_<slug>.review.plan.md` (skill `code-review-planner`).
- **Testes backend**: `<FEATURE-ID>_<slug>.test.plan.md` (skill `test-planner`), suítes com banco em fila (uma por vez).
- **Testes E2E**: `<FEATURE-ID>_<slug>.e2e.plan.md` (skill `e2e-test-planner`), quando houver frontend.
- **QA local**: `<FEATURE-ID>_<slug>.qa.plan.md` (skill `qa-planner`), cenários de usuário real para cada requisito.
- **Pós-deploy**: logs, alertas, métricas e feature flag.

## 14. Definition of Done
- [ ] Todos os TODOs concluídos.
- [ ] Planos de revisão, testes, E2E e QA concluídos, sem pendências.
- [ ] Todos os RN/RF/RNF atendidos (rastreabilidade completa).
- [ ] Testes novos e existentes passando, sem regressões; lint sem erros.
- [ ] Código segue as boas práticas (`code.instructions.md`), a programação defensiva e SOLID (`quality.instructions.md`) e o design da seção 9 (`design-patterns.instructions.md`), sem anti-padrões.
- [ ] Strings i18n em todos os idiomas suportados (quando o projeto tiver i18n).
- [ ] Migrações aplicáveis e reversíveis; secrets e infra configurados.
- [ ] Documentação atualizada (`AGENTS.md`, `docs/`, README quando aplicável).
- [ ] <critérios específicos da feature>

## 15. Rastreabilidade
| Requisito | TODOs |
| --- | --- |
| RN-1 | T-01 |
````

### 7. Present the plan and wait for approval

Show the user a short summary: objective, affected repositories, main design decisions (patterns and extension points), number of TODOs per agent, execution waves, open ambiguities and the path of the plan file. **Stop and wait for explicit approval** before dispatching any sub-agent; apply requested changes to the plan first.

### 8. Dispatch sub-agents (only after approval)

Execute the plan wave by wave:

- For each wave, launch one sub-agent per TODO with the `task` tool, using the agent assigned in the plan. Issue the `task` calls of the wave **in the same tool-call block** with `mode: "background"`, leaving `model`, `reasoning_effort` and `context_tier` unset, except the TODOs that run database test suites: put them in the **DB test queue** and dispatch each one only after the previous one has finished and its result has been read. Unit tests without database and E2E TODOs stay in the parallel block.
- Give each agent a self-contained prompt: the TODO block (description, **design**, files, acceptance criteria, validation), the related `RN-*`/`RF-*`/`RNF-*` text, the relevant decisions and the *Design de código* rows of the TODO, the path to the plan file and these constraints: implement only this TODO, follow the repository instructions (`.github/instructions/` and `AGENTS.md`) and the engineering standards in `.github/instructions/` (`code`, `quality`, `design-patterns`), make surgical edits when other TODOs touch nearby files, and report back an executive summary (changes, design applied, files, validation commands and results, follow-ups).
- Wait for the wave to finish, read each result once, update the TODO status in the plan (`done` / `blocked` with the reason) and only then start the next wave. If a TODO is blocked, stop and report to the user instead of improvising.

### 9. Continue the pipeline

After the last wave, run lint/build of the affected repositories and set the plan `status: implemented`. Then, without asking for approval, run the next skills in order, each reading this plan:

1. `code-review-planner` (security + quality review) → fixes by `SoftwareEngineer` / `TranslationEngineer`.
2. `test-planner` (backend changed) → `TestEngineer`; and `e2e-test-planner` (frontend changed) → `E2ETestEngineer`. Both can run at the same time.
3. `qa-planner` → `QAEngineer` validates every requirement locally and closes the plan (`status: done`).

Finish with a concise report: plans generated, TODOs per agent and status (done / blocked / needs manual action), files changed, and anything that requires manual action (e.g. creating secrets, enabling a feature flag, publishing a shared package release, running a backfill, commits/PR, deploy).

## Approval gates

The pipeline is autonomous. Ask the user (with `ask_user`) only for: approval of this development plan (step 7), blocking business decisions or ambiguous requirements, destructive or irreversible actions (dropping data, non-local databases, secrets, commits/push, deploy, package release), and TODOs still blocked or failing after 2 fix cycles.
