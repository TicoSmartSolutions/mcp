---
name: e2e-test-planner
description: Plan the E2E tests (AAA pattern, Cypress by default) for the code implemented in JavaScript/TypeScript frontends, producing a Markdown E2E test plan with TODOs dispatched to the E2ETestEngineer sub-agent. Use after a frontend implementation or when the user asks for E2E tests, Cypress tests or frontend test coverage (e.g. "crie os testes E2E da FEAT-001").
---

## E2E Test Planning

Map every user flow of the implemented frontend code to E2E cases written in the AAA pattern, group them into spec TODOs and dispatch them to `E2ETestEngineer`. Runs autonomously: ask the user only at the approval gates below.

Use the E2E framework the project already has; without one, use Cypress. The paths, attributes and commands below are the Cypress ones; with another framework (e.g. Playwright) use its equivalents.

- This file is in English; the **plan content is written in PT-BR**.
- Do not write specs yourself; the sub-agents do.

## Workflow

### 1. Define the scope

- Read the development plan (`.github/plans/<FEATURE-ID>_<slug>.plan.md`) and, if present, the review plan: requirements, decisions and changed screens.
- In each affected **frontend** repository, collect the changes with `git status`, `git diff` and `git diff <default-branch>...HEAD`. Without a plan, use the repositories and changes the user pointed to.
- Read fresh from disk: changed pages, components, routes, hooks, services (the API calls to stub), i18n keys, the existing specs in `cypress/e2e/`, `cypress/support` and `cypress/fixtures`, and the repository instructions.

### 2. Build the flow matrix

For each changed screen or flow, list the cases from the user's point of view:

- Happy path of each functional requirement (`RF-*`) and business rule (`RN-*`).
- Form validations and disabled states.
- API errors (4xx/5xx, timeout) and the message the user sees.
- Permissions (e.g. member vs owner, access denied, limit reached).
- Loading, empty and success states; navigation and redirects.
- i18n in every supported locale; mobile viewport for responsive screens.
- Existing specs broken by the change (to fix).

### 3. Write the cases in AAA

Each case (`E2E-01`, `E2E-02`, …) has:

- **Documentação**: one plain PT-BR sentence that a non-technical person understands, with context, action and result implicit (e.g. "O usuário está logado e sem créditos, ao tentar gerar um relatório ele vê o aviso de créditos insuficientes e o botão para comprar mais."). This sentence becomes the JSDoc of the `it`.
- **Arrange** (technical): route, logged user, `cy.intercept` stubs and fixtures (existing or to create).
- **Act** (technical): the user interactions.
- **Assert** (technical): visible elements/texts, request payloads sent, navigation.
- **`data-cy` necessários**: selectors that must exist (flag the missing ones).
- **Requisitos**: the `RN-*`/`RF-*`/`RNF-*` covered.

### 4. Group into TODOs

- One TODO (`TE-01`, …) per spec file (`cypress/e2e/<feature>.cy.js`), one repository, assigned to `E2ETestEngineer`.
- TODOs can run in parallel (specs stub the backend and do not touch the database), as long as they do not edit the same spec, fixture or component.
- Every frontend requirement must map to at least one case.

### 5. Write the E2E plan

Save it as `.github/plans/<FEATURE-ID>_<slug>.e2e.plan.md` (without a feature ID, use `e2e_<slug>`):

````markdown
---
name: <FEATURE-ID> — Plano de testes E2E
overview: <repositórios, nº de casos e specs>
status: in_progress
todos:
  - id: TE-01
    content: <spec>
    agent: E2ETestEngineer
    repo: <repo>
    status: pending
---

# Plano de Testes E2E — <FEATURE-ID> <Título>

## 1. Escopo
<telas e fluxos cobertos por repositório>

## 2. Estratégia
<stubs com cy.intercept, fixtures, viewports, idiomas, comando de execução>

## 3. TODOs
### TE-01 — `cypress/e2e/<feature>.cy.js`
- **Repositório**: ...
- **Telas / componentes**: ...
- **Fixtures a criar**: ...
- **`data-cy` a adicionar**: ...
- **Casos**:
  - **E2E-01** — <frase de negócio>
    - Arrange: ...
    - Act: ...
    - Assert: ...
    - Requisitos: RF-1
- **Validação**: <comando do projeto para rodar o spec, ex.: `npx cypress run --spec <spec>`>

## 4. Rastreabilidade
| Requisito | Casos |
| --- | --- |
````

### 6. Dispatch sub-agents

- Show the user a short summary (cases, specs, plan path) and dispatch right away, without waiting for approval.
- Launch one `E2ETestEngineer` per TODO with the `task` tool, all in the **same tool-call block**, `mode: "background"`, leaving `model`, `reasoning_effort` and `context_tier` unset. Each prompt carries the full TODO block, the plan path and the constraints: specs only (plus missing `data-cy`), AAA with a plain-language JSDoc, report an executive summary.
- Read each result once and update the TODO status in the plan.

### 7. Verify and handle bugs

- Run every affected spec once more to confirm they pass without flakiness.
- For each production bug reported, dispatch a `SoftwareEngineer` fix TODO, then re-run the failing `E2ETestEngineer` TODO. Stop after 2 cycles and ask the user.
- Mark the plan `status: done` and report a table: TODO, cases, status, bugs found/fixed.
- **Next step**: `qa-planner` (after backend tests from `test-planner` also finish).

## Approval gates

Ask the user (with `ask_user`) only for: ambiguous expected behavior or copy, and bugs still failing after 2 fix cycles. Everything else runs autonomously.
