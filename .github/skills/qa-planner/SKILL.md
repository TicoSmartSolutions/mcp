---
name: qa-planner
description: Plan the functional validation of an implemented feature in the local environment, producing a Markdown QA plan with user scenarios mapped to every requirement and TODOs dispatched to the QAEngineer sub-agent, which simulates a real user with Playwright and checks the local database. Use as the last step of a feature or when the user asks for QA, acceptance testing, functional validation or "valide a FEAT-001".
---

## QA Planning

Turn every requirement of the feature into real-user scenarios, have `QAEngineer` run them in the local environment, loop fixes until everything passes and close the feature. Runs autonomously: ask the user only at the approval gates below.

- This file is in English; the **plan content is written in PT-BR**.
- Only the **local** environment is used (localhost apps and local database). Never staging or production; external services only in sandbox.

## Workflow

### 1. Define the scope

- Read the development plan (`.github/plans/<FEATURE-ID>_<slug>.plan.md`): `RN-*`, `RF-*`, `RNF-*`, acceptance criteria, feature flags and Definition of Done. Read the review, test and E2E plans when present to know what was fixed and what is already covered.
- Read the changed screens and endpoints just enough to know routes, personas, required data and DB tables involved.

### 2. Check the local environment

- Find the apps, their ports, start commands and database in the repository `README`, `AGENTS.md`, `Makefile`, `package.json`, Docker Compose and env example files.
- Confirm with `curl` that the needed apps respond and that the local database is reachable (PostgreSQL: through the `postgres` MCP); check that migrations are applied and that the feature flags are enabled locally.
- If an app is down, start it in background following the repository `README`/`Makefile`/`package.json`. If something needs a secret or a decision, it is an approval gate.

### 3. Write the scenarios

Each scenario (`QA-01`, `QA-02`, …) has:

- **Cenário**: one plain PT-BR sentence with context, action and expected result (e.g. "O dono da conta convida um membro, o membro aceita o convite e passa a ver os projetos da equipe.").
- **Persona e acesso**: which app and which user/role.
- **Pré-condições**: data needed and how to create it (preferably through the UI/API; local DB inserts only when there is no UI path).
- **Passos**: what the user does, step by step.
- **Resultado esperado (UI)**: what the user must see.
- **Verificação no banco**: read-only SQL that confirms the persisted state.
- **Requisitos**: the `RN-*`/`RF-*`/`RNF-*` covered.

Cover every requirement: happy paths, errors seen by the user, permissions, i18n (every supported locale), mobile viewport and cross-application flows (e.g. an action in the admin panel reflected in the user app).

### 4. Group into TODOs

- One TODO (`TQ-01`, …) per persona or flow, assigned to `QAEngineer`.
- Run TODOs in parallel only when they use different accounts and do not touch the same records; otherwise put them in sequential waves.

### 5. Write the QA plan

Save it as `.github/plans/<FEATURE-ID>_<slug>.qa.plan.md`:

````markdown
---
name: <FEATURE-ID> — Plano de QA
overview: <apps, nº de cenários e TODOs>
status: in_progress
todos:
  - id: TQ-01
    content: <persona / fluxo>
    agent: QAEngineer
    status: pending
---

# Plano de QA — <FEATURE-ID> <Título>

## 1. Ambiente
<apps e portas, banco local, feature flags, contas de teste, serviços externos em sandbox>

## 2. TODOs
### TQ-01 — <persona / fluxo>
- **Cenários**:
  - **QA-01** — <frase de negócio>
    - Persona e acesso: ...
    - Pré-condições: ...
    - Passos: ...
    - Resultado esperado: ...
    - Verificação no banco: `SELECT ...`
    - Requisitos: RF-1

## 3. Plano de execução
| Onda | TODOs | Observação |
| --- | --- | --- |

## 4. Matriz de aceite
| Requisito | Cenários | Resultado |
| --- | --- | --- |
````

### 6. Dispatch sub-agents

- Show the user a short summary (scenarios, TODOs, plan path) and dispatch right away, without waiting for approval.
- For each wave, launch one `QAEngineer` per TODO with the `task` tool in the **same tool-call block**, `mode: "background"`, leaving `model`, `reasoning_effort` and `context_tier` unset. Each prompt carries the full TODO block, the environment section and the plan path.
- Read each result once and fill the acceptance matrix (✅ / ❌ with evidence).

### 7. Fix loop

For each failed scenario:

1. Dispatch a `SoftwareEngineer` fix TODO with the bug report (steps, expected, actual, evidence, suspected location).
2. Dispatch a `TestEngineer` or `E2ETestEngineer` TODO for a regression test of the bug.
3. Re-run only the failed `QAEngineer` TODO.

Stop after 2 cycles for the same scenario and ask the user.

### 8. Close the feature

- Mark the QA plan `status: done`, tick the Definition of Done in the development plan and set its `status: done`.
- Report to the user: acceptance matrix (requirement → ✅/❌), bugs found and fixed, plans generated, and the manual actions still needed (secrets, feature flags in other environments, shared package release, commits/PR, deploy).

## Approval gates

Ask the user (with `ask_user`) only for: missing secrets or credentials, ambiguous expected behavior, destructive actions on data that was not created for the test, and scenarios still failing after 2 fix cycles. Everything else runs autonomously.
