---
name: learn
description: Teach how code runs by asking which repository and which flow (endpoint or queue consumer) to study, then walking that flow line by line, in execution order, as a debugpy session would, covering the happy path and the alternative ones in PT-BR tables for a lay reader, always saved as a Markdown file in the `docs/` folder of the studied repository. Use when the user runs /learn, or asks to learn, study, walk through or understand the execution flow of a repository, endpoint or consumer (e.g. "/learn", "/learn orders-api", "/learn orders-api POST /orders").
argument-hint: "[repositório] [fluxo]"
---

# Learn

Walk one flow of a codebase as if the user were stepping through it with debugpy, explain each stop and save the result as a document in the studied repository. It works with any repository and language. This file is in English; questions, answers and documents are written **in PT-BR**.

## Rules

- **Read-only, except the documentation.** "debugpy" is the style of the explanation. The only files you write are the flow document and the index in the studied repository's `docs/` (step 4). Do not edit code, start services, attach a debugger, query the database or commit.
- **Evidence only.** Every row comes from code read now. Line numbers come from numbered output (`grep -n` or `nl -ba`), never from memory. If the code and an `AGENTS.md` disagree, the code wins: say so.
- **Privacy.** Use made-up example values. Never print secrets or `.env` values.

## 1. Ask for the repository

List the repositories of the workspace (every folder you have access to) and ask with `ask_user`, one option per repository with a few words about it. Skip the question when the user already named one.

## 2. Ask for the flow

Find the entry points in the code of the chosen repository (route registrations with their prefixes, queue subscriptions), using its `README.md` and `AGENTS.md` only as a map. Then ask with `ask_user`, one option per flow, such as `GET /path` or `queue consumer <queue>`, each with a few words about it.

- Only when there is neither endpoint nor consumer, offer its other entry points (worker, scheduled task, command, public function of a library, user action on a screen).
- When the repository has no code, say so and ask for another one.
- Skip the question when the user already named the flow. When it matches nothing, show the list; never guess.

Ask one question per step, because the second depends on the first.

## 3. Step through the flow

Choose one concrete example input and follow what the code does with it.

- Start at the line that registers the flow (router, queue subscription), then the arrival of the request or message.
- **One row per executed statement**, in execution order. Skip imports, docstrings, blank lines and type declarations. A statement that spans several lines is one row, at its first line.
- **Step into** the functions of the project and of the shared libraries in the workspace. **Step over** third-party libraries with a single row.
- **Hidden steps** (middleware, dependency injection, input validation, decorators, error handlers) get a row at the line that declares them, in the order they run.
- Another service is one row: what is sent and what comes back. A published message is followed until it is published, saying who consumes it.
- Start a row with `↘ Entra em <função>:` when going into a function and with `↩ Volta para <função>:` when returning.
- On each condition, say the result for the example. When a line creates or changes an important value, show it.
- Within the same flow (the happy path or one alternative), a function already walked becomes one row that points to where it was explained. This never applies across flows: each alternative walks its functions again.
- The flow ends when the caller receives the response (endpoint) or the message is confirmed, retried or discarded (consumer).

**Happy path** first, as one continuous sequence. Then **every alternative path**: each condition, exception or failure that changes the outcome gets its own table, which **always starts again at the line that registers the flow** and goes to its end.

- Repeat every row before the divergence, even when identical to the happy path or to another alternative. Never replace rows with "same as above", a link or a summary.
- Each alternative must be readable on its own: give its example input, and make the values and condition results in every row match that case.

## 4. Save the document

Always save the result as a Markdown file in the `docs/` folder of the studied repository, creating the folder when needed.

- **Name:** `fluxo-<method>-<path>.md`, without the `/api/v<n>` prefix and the braces (`POST /api/v1/consultas` → `fluxo-post-consultas.md`, `GET /api/v1/consultas/{protocolo}` → `fluxo-get-consultas-protocolo.md`). A consumer is `fluxo-consumer-<queue>.md`, and any other entry point `fluxo-<name>.md`. Use only lowercase letters, numbers and `-`.
- When the file of this flow already exists, update it. Never create a second one.
- List the document in `docs/README.md`, creating this index when needed.
- Write it with the `create` or `edit` tools, following the format below:

```markdown
# Fluxo de `GET /pedidos/{id}`

## Resumo

Busca um pedido pelo número e devolve os seus dados. Exemplo usado: pedido `42`.

## Fluxo feliz

| Pasta | Arquivo:linha | Explicação |
|---|---|---|
| orders-api/app/routes | [orders.py:12](../app/routes/orders.py#L12) | ↘ Entra em `get_order`: recebe o número `42`. |
| orders-api/app/services | [find_order.py:20](../app/services/find_order.py#L20) | Procura o pedido no banco. Padrão **Repository** (um "arquivista" que guarda e busca os dados). |

## Fluxos alternativos

### O pedido não existe

Exemplo usado: pedido `99`.

| Pasta | Arquivo:linha | Explicação |
|---|---|---|
| orders-api/app/routes | [orders.py:12](../app/routes/orders.py#L12) | ↘ Entra em `get_order`: recebe o número `99`. |
| orders-api/app/services | [find_order.py:20](../app/services/find_order.py#L20) | Procura o pedido no banco. Padrão **Repository**. |
| orders-api/app/services | [find_order.py:22](../app/services/find_order.py#L22) | Não encontra o pedido e responde **404**. |

## A validar

Nenhum ponto em aberto no momento.

## Relacionados

- [Índice da documentação](README.md)
```

A consumer is titled ``# Fluxo de `queue consumer <fila>` ``.

- **Pasta** is the folder of the file, starting with the repository name.
- **Arquivo:linha** is a clickable link: `file.py:line` as text; as target, the path **relative to the document** with `#L<line>` (another repository: `../../shared-lib/src/db.py#L164`). Never use an absolute path or end the target with `:line`, which do not open in Markdown files. No line ranges.
- **Explicação** is one short sentence, in everyday words, about what that code does. When it applies a design pattern or a technique worth knowing (cache, transaction, retry), name it with a few words on what it means; after the first time, only the name. Name only what the code really uses.
- **A validar** holds the doubts and the points where the code and an `AGENTS.md` disagree.
- Add nothing beyond the flow (no maintenance guide or suggestions) unless asked.
- **Never drop or merge lines to fit.** If the walk is too long to write at once, save it up to the end of a table, list the paths left under **A validar** and ask the user to reply `continue`; then add them to the same file.

## 5. Check

Before answering, check the saved document:

- Print every cited line (for example `sed -n '42p' <file>`) and fix any row whose line does not match its explanation.
- Confirm that every link target exists, resolved from the document's folder.
- Confirm that every alternative table starts at the same first row as the happy path and reaches its end with no skipped step.

## 6. Answer

Do not repeat the tables in the chat. Answer in a few lines: a link to the document, the example used, the paths covered and anything left under **A validar**.
