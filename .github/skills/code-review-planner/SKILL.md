---
name: code-review-planner
description: Review the code of Python and JavaScript/TypeScript repositories (quality and security), build a Markdown review plan with improvement and vulnerability-fix TODOs and dispatch them to the SoftwareEngineer sub-agent. Use after a feature-planner implementation or when the user asks for a code review, review of changes, quality review, improvement plan, security audit, security review or vulnerability scan (e.g. "revise o código da FEAT-001", "faça uma auditoria de segurança no projeto").
---

## Code Review Planning

Review the code in two main stages — **security** and **quality** — record only confirmed and meaningful findings as TODOs, dispatch them to sub-agents and hand off to the next step of the pipeline. Runs autonomously: ask the user only at the approval gates below.

- This file is in English; the **plan content is written in PT-BR**.
- Do not edit code while reviewing; fixes are done by the sub-agents.

## Workflow

### 1. Define the scope

Pick the mode:

- Feature review (default, after `feature-planner` or when the user points to changes): read the development plan (`.github/plans/<FEATURE-ID>_<slug>.plan.md`) if it exists — requirements (`RN-*`, `RF-*`, `RNF-*`), decisions, TODOs and affected repositories. In each affected repository collect the changes with `git status`, `git diff` and `git diff <default-branch>...HEAD`.
- **Full audit** (the user asks for a security audit, vulnerability scan or a review of a whole repository): review all first-party code of the requested repositories (all of them if none is named), skipping `node_modules`, build output, env files and `.github/` skills/agents.

Read every file in scope in full, plus the callers, models and tests it touches, fresh from disk. Read the repository instructions (`.github/instructions/`, `AGENTS.md`) and the engineering standards in `.github/instructions/` (`code.instructions.md`, `quality.instructions.md`, `design-patterns.instructions.md`), which are the reference for the quality review. When they conflict with the repository `AGENTS.md`, `AGENTS.md` wins.

### 2. Security review

A main stage, never skipped. Check at least:

- **Authentication and authorization**: every endpoint authenticated, ownership checks (a user never reaches another user's/tenant's data), roles and permissions, JWT/session and refresh handling.
- **Input validation and injection**: DTO validation, SQL/command/template injection, path traversal, unsafe deserialization, file uploads (type, size, storage).
- **Sensitive data**: secrets in code, config or logs; PII in logs, errors or responses; passwords and tokens stored and transmitted safely.
- **Webhooks and integrations**: signature/token verification (payment gateways and other providers), replay and idempotency, timeouts on external calls.
- **SSRF and open redirect**: user-controlled URLs fetched by the server or used in redirects.
- **Frontend**: XSS (`dangerouslySetInnerHTML`, unescaped HTML), tokens in storage, secrets in public environment variables (`VITE_*`, `NEXT_PUBLIC_*` etc.), CSRF on state-changing operations.
- **Configuration**: CORS, security headers (CSP, X-Content-Type-Options, X-Frame-Options), debug flags, rate limits on sensitive endpoints, IAM/secrets in infrastructure as code.
- **Dependencies**: third-party libraries with known vulnerabilities or unpinned versions.
- **Error handling**: errors that leak stack traces, queries or internal details.

For each suspected vulnerability, confirm how it can be exploited by reading the surrounding code; discard false positives.

### 3. Quality review

Check at least:

- **Requirements** (feature review): every `RN-*`/`RF-*`/`RNF-*` implemented as specified; no behavior beyond the scope; the *Design de código* of the development plan followed (or the deviation justified).
- **Architecture and conventions**: layer separation (e.g. routes → controllers/services → DTOs → models), the project's file organization, naming, reuse of existing helpers/services/models/abstractions instead of duplication.
- **Design patterns** (`design-patterns.instructions.md`, section 3): problems with a known signal left unsolved (growing `if/elif` per provider/type/plan → Strategy/Factory; external SDK called from a controller/route → Adapter; duplicated tracing/retry/logging → Decorator; copy-pasted flows with small variations → Template Method; scattered status checks → State/transition matrix; chained `if` rules → Chain of Responsibility; side effects hardcoded in the use case → Observer); new abstractions created in parallel to existing ones; and **over-engineering** (patterns without a real variation, pass-through layers).
- **SOLID and coupling** (`quality.instructions.md`): god classes/functions with several responsibilities, high coupling (concrete dependencies instead of abstractions, no injection point for tests), Liskov violations in subclasses, fat interfaces.
- **Correctness**: edge cases, null/empty values, state transitions, timezones, money calculations, race conditions.
- **Data integrity**: transactions, idempotency, constraints, reversible migrations, backfills.
- **Performance**: N+1, missing pagination/limits/indexes, unnecessary re-renders and requests in the frontend.
- **Errors, i18n and observability**: user-facing messages translated, consistent status codes, structured logs, traces/metrics when the project has them.
- **Frontend**: loading/empty/error states, accessibility, test attributes on interactive elements, i18n keys, responsiveness.
- **Maintainability** (`code.instructions.md` and `quality.instructions.md`): dead code, leftover debug, deep nesting instead of guard clauses, long non-atomic functions, unclear names, magic numbers/strings instead of constants or enums, missing type hints, mutable default arguments, unchecked return values or `None`, unreleased resources, generic `except`, missing docstrings on public code, comments that narrate *what* instead of *why*.

Confirm each finding in the code; discard pure style issues already covered by linters. Design findings must point to a concrete maintenance or evolution cost (e.g. "a new provider requires editing 4 controllers"); never suggest a pattern just because it could fit.

### 4. Turn findings into TODOs

Create one TODO per finding (`R-01`, `R-02`, …) with: category (**Segurança** or **Qualidade**), severity (Critical / High / Medium / Low), repository, location (file and lines), problem and impact, suggested fix, acceptance criteria and validation command. Security TODOs also carry the **exploit scenario** and a **regression test** acceptance criterion proving the vulnerability is closed. Assign the agent:

| Agent | Use for |
| --- | --- |
| `SoftwareEngineer` | Default: security fixes, correctness, architecture, performance, maintainability and frontend improvements. |
| `TranslationEngineer` | Missing or wrong translations in catalogs. |

Findings that touch the same file go into the same TODO or into sequential waves, never into parallel TODOs. Order waves by severity: Critical/High security findings first.

### 5. Write the review plan

Save it as `.github/plans/<FEATURE-ID>_<slug>.review.plan.md` (full audit or no feature ID: `review_<repo-or-slug>`):

````markdown
---
name: <FEATURE-ID> — Revisão de código
overview: <modo, repositórios revisados, nº de achados por categoria e severidade>
status: in_progress
todos:
  - id: R-01
    content: <título curto>
    agent: SoftwareEngineer
    repo: <repo>
    category: Segurança
    severity: High
    depends_on: []
    status: pending
---

# Revisão de Código — <FEATURE-ID> <Título>

## 1. Escopo revisado
<modo (feature / auditoria completa), repositórios, branches, arquivos e plano de referência>

## 2. Resumo
| Categoria | Critical | High | Medium | Low |
| --- | --- | --- | --- | --- |
| Segurança | | | | |
| Qualidade | | | | |

## 3. TODOs
### R-01 — <título>
- **Agente** / **Repositório** / **Categoria** / **Severidade**: ...
- **Local**: `<arquivo>:<linhas>`
- **Problema e impacto**: ... (segurança: **cenário de exploração**)
- **Correção sugerida**: ... (design: padrão/princípio a aplicar e a referência existente a seguir)
- **Critérios de aceite**: - [ ] ... (segurança: - [ ] teste de regressão prova que a falha foi fechada)
- **Validação**: <comando>

## 4. Plano de execução
| Onda | TODOs | Observação |
| --- | --- | --- |

## 5. Ações manuais
<ex.: rotacionar segredo exposto, revisar IAM em produção>
````

If there are no findings, record that in the plan, skip to step 7 and continue the pipeline.

### 6. Dispatch sub-agents

- Show the user a short summary (findings by category and severity, plan path) and dispatch right away, without waiting for approval, unless a finding needs a business decision or a destructive action (approval gate). An exposed secret is always an approval gate: it needs manual rotation.
- For each wave, launch one sub-agent per TODO with the `task` tool, all in the **same tool-call block**, `mode: "background"`, leaving `model`, `reasoning_effort` and `context_tier` unset. TODOs whose validation runs a **database** test suite go into the sequential DB test queue (one at a time, next one only after the previous result is read).
- Each prompt is self-contained: the TODO block, the related requirements, the plan path and these constraints: fix only this TODO at its root cause, follow `.github/instructions/`, `AGENTS.md` and the engineering standards in `.github/instructions/` (`code`, `quality`, `design-patterns`), surgical edits, for security TODOs also fix tightly related occurrences of the same flaw and delegate the regression test, report an executive summary.
- Read each result once, update the TODO status in the plan and start the next wave.

### 7. Verify and hand off

- Run lint and the affected test suites, one suite at a time. Confirm each security finding is closed. If tests break or a security fix lacks its regression test, create a `TestEngineer`/`E2ETestEngineer` TODO and dispatch it.
- Mark the plan `status: done` and report a table: TODO, category, severity, status (fixed / not fixed / needs manual action), files changed. Call out manual actions (e.g. rotating a leaked secret).
- **Next step**: run the `test-planner` skill when backend code changed and the `e2e-test-planner` skill when frontend code changed, then `qa-planner`. In a standalone full audit, run only the test planners scoped to the changed files.

## Approval gates

Ask the user (with `ask_user`) only for: business decisions or ambiguous requirements, destructive or irreversible actions (dropping data, non-local databases, secrets, commits/push, deploy, package release), exposed secrets that must be rotated, and issues still failing after 2 fix cycles. Everything else runs autonomously.
