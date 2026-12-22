---
name: test-planner
description: Plan the unit and integration tests (AAA pattern) for the code implemented in Python or JavaScript/TypeScript backends and libraries, producing a Markdown test plan with TODOs dispatched to the TestEngineer sub-agent. Use after an implementation or when the user asks for a test plan, test coverage or backend tests (e.g. "crie os testes da FEAT-001").
---

## Test Planning

Map every behavior of the implemented backend code to test cases written in the AAA pattern, group them into TODOs, dispatch them to `TestEngineer` and drive the result to 100% line + branch coverage of the changed code (or the project's target). Runs autonomously: ask the user only at the approval gates below.

- This file is in English; the **plan content is written in PT-BR**.
- Do not write tests yourself; the sub-agents do.

## Workflow

### 1. Define the scope

- Read the development plan (`.github/plans/<FEATURE-ID>_<slug>.plan.md`) and, if present, the review plan (`.review.plan.md`): requirements, decisions and changed files.
- In each affected repository, collect the changes with `git status`, `git diff` and `git diff <default-branch>...HEAD`. Without a plan, use the repositories and changes the user pointed to.
- Read fresh from disk: the changed routes, controllers, DTOs, services, jobs and models, the existing tests of those modules, the test setup (`conftest.py`, setup files, fixtures), the test and coverage commands and the repository instructions (`.github/instructions/`, `AGENTS.md`).

### 2. Build the test matrix

For every changed route, controller, service, job or helper, list the cases to cover:

- Happy path and each business rule (`RN-*`) and functional requirement (`RF-*`).
- Each validation error, each `if`/`else` branch and each exception path.
- Authorization: unauthenticated, another owner/tenant, wrong role, missing permission.
- External failures (payment, messaging, storage, queues, LLMs, third-party APIs): error, timeout, unexpected payload.
- Data integrity: transactions rolled back, idempotency/duplicates, constraints.
- Design patterns introduced or extended (see the *Design de código* of the development plan): each concrete strategy/adapter/chain handler/observer/decorator and each allowed and forbidden state transition, as unit cases through the abstraction.
- i18n messages in every supported locale; boundary values, empty and oversized inputs.
- Existing tests broken by the change (to fix).

Classify each case as **integration** (route + controller + real local database, only external services mocked) or **unit** (pure logic).

### 3. Write the cases in AAA

Each case (`TC-01`, `TC-02`, …) has:

- **Documentação**: one plain PT-BR sentence that a non-technical person understands, with context, action and result implicit (e.g. "O cliente está com a assinatura vencida, ao tentar publicar um anúncio ele é avisado de que precisa renovar a assinatura."). This sentence becomes the test docstring (or comment, in JavaScript/TypeScript).
- **Arrange** (technical): data to insert, authenticated user, mocks of external services.
- **Act** (technical): the call (method, route, payload) or function invoked.
- **Assert** (technical): status code, response body, DB state, external calls, i18n message.
- **Requisitos**: the `RN-*`/`RF-*`/`RNF-*` covered.

### 4. Group into TODOs

- One TODO (`TT-01`, …) per test file (following the project's test layout and naming), one repository, assigned to `TestEngineer`.
- Group by queue: every TODO that runs the **database** suites goes into the sequential **DB test queue** (one `TestEngineer` at a time; the next one is dispatched only after the previous result is read), so suites never overlap. TODOs with unit tests that do not use the database can run in parallel with the queue and with each other, each with its own coverage output.
- Every requirement and every changed branch must map to at least one case.

### 5. Write the test plan

Save it as `.github/plans/<FEATURE-ID>_<slug>.test.plan.md` (without a feature ID, use `test_<slug>`):

````markdown
---
name: <FEATURE-ID> — Plano de testes backend
overview: <repositórios, nº de casos e TODOs, meta 100% linha + branch>
status: in_progress
todos:
  - id: TT-01
    content: <arquivo de teste>
    agent: TestEngineer
    repo: <repo>
    status: pending
---

# Plano de Testes — <FEATURE-ID> <Título>

## 1. Escopo
<arquivos de produção cobertos, tipo de teste por arquivo>

## 2. Estratégia
<banco real, serviços externos mockados, fixtures reutilizadas, comandos de teste e cobertura do projeto>

## 3. TODOs
### TT-01 — `<caminho do arquivo de teste>`
- **Repositório**: ...
- **Código sob teste**: ...
- **Testes existentes a corrigir**: ...
- **Casos**:
  - **TC-01** — <frase de negócio>
    - Arrange: ...
    - Act: ...
    - Assert: ...
    - Requisitos: RF-1
- **Validação**: <comando de teste e cobertura do arquivo>

## 4. Rastreabilidade
| Requisito | Casos |
| --- | --- |
````

### 6. Dispatch sub-agents

- Show the user a short summary (cases, TODOs, plan path) and dispatch right away, without waiting for approval.
- Launch the `TestEngineer` TODOs with the `task` tool, `mode: "background"`, leaving `model`, `reasoning_effort` and `context_tier` unset. **Database TODOs** are dispatched one at a time in the DB queue: launch the next only after reading the previous result. Unit TODOs without database may be launched together in the same tool-call block. Each prompt carries the full TODO block, the plan path and the constraints: tests only, AAA with a plain-language docstring, test code following `.github/instructions/code.instructions.md` and `quality.instructions.md`, report an executive summary.
- Read each result once and update the TODO status in the plan.

### 7. Verify and handle bugs

- Run the full suite of each affected module with coverage, one suite at a time, and confirm 100% line + branch coverage of the changed code (or the project's target).
- For each production bug reported, dispatch a `SoftwareEngineer` fix TODO, then re-run the failing `TestEngineer` TODO. Stop after 2 cycles and ask the user.
- Mark the plan `status: done` and report a table: TODO, cases, status, coverage, bugs found/fixed.
- **Next step**: `e2e-test-planner` when frontend code changed (it can run while backend tests run), then `qa-planner`.

## Approval gates

Ask the user (with `ask_user`) only for: ambiguous expected behavior, destructive actions outside the local test database, and bugs still failing after 2 fix cycles. Everything else runs autonomously.
