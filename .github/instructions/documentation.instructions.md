---
description: Rules for creating and updating the project documentation in docs (and reunioes), in plain language suited to the readers of each file.
applyTo: "docs/**,reunioes/**"
---

# Project documentation (`docs/`)

The documentation lives in `docs/` and meeting minutes live in `reunioes/`. The index is `docs/README.md`.

## When to update

- **Always** update the corresponding doc **in the same delivery** when a change (in any repository of the project) changes a rule, a price, a plan, a flow, a job, a table, a flag or the status of a roadmap card.
- Before creating a new file, look for a doc that already covers the subject. If there is one, update it. Do not create similar files.
- If you create, rename, move or delete a file, update `docs/README.md` and the links that point to it.
- If a doc contradicts the code, **the code is the source of truth**. Fix the doc. If you cannot tell which one is right, add an `**A validar:**` line explaining the doubt. Do not make things up.

## How to write (applies to every file)

- Write the docs in **Brazilian Portuguese**, with short sentences and everyday words.
- Picture a **non-technical** person reading. They must understand it without help from a developer.
- Start with what matters: what it is, who it is for and what changes for the user or for the business.
- Use **business language**: talk about users, customers, plans, prices, revenue, costs, risks and deadlines. Do not talk about classes, endpoints, migrations or frameworks unless the audience is technical (see below).
- Explain acronyms and terms the first time they appear (e.g. "SLA (prazo máximo combinado para atender um pedido)"). Avoid jargon and anglicisms when a simple Portuguese word exists.
- Prefer lists, short tables and examples with real numbers over long paragraphs.
- Give context to numbers and dates: amount, currency, period and when it was checked.
- Always separate what **exists today** from what is a **plan or proposal**. Mark proposals and outdated content with a notice at the top (e.g. "Legado" or "Proposta").
- Do not copy code snippets into business docs. If you need to point to the source, mention only the name of the file or area.
- Do not leave secrets, keys, passwords, real personal data or private internal links in the docs.

## Adapt the language to the reader

Choose the tone according to the audience of the folder. When in doubt, use the simplest tone. The folders below are a reference; create only the ones the project needs.

| Folder | Who reads it | How to write |
|---|---|---|
| `negocio/` | Partners, investors, business partners, sales team | Pure business language. Focus on market, value proposition, revenue and risks. No technical terms. |
| `produto/` (includes `roadmap/`) | Product, design, the team in general | Describe behavior from the user's point of view: what they see, do and get. Roadmap cards with a clear objective, business rule and status. No implementation details. |
| `pagamentos/` | Finance, accountant, support, product | Step by step, with examples using real amounts. Explain the money flow and who does what. Mention the payment provider name only when necessary. |
| `operacao/` | Support, operations, customer service | Checklists and everyday situations. Say what to check, what to do and when to call someone. |
| `administrativo/` | Marketing, accounting, legal, management | The language of the area, but explained for outsiders. No code. |
| `jobs/` | Product and operations, with technical support | Start with one plain-language sentence about what the job does and when it runs. Technical details (schedule, queue, flag) go in a separate section at the end. |
| `engenharia/` | Technical people | May mention tables, routes, flags and files. Even so, open with a 2 to 3 line summary that a non-technical person understands, and explain each technical term. |
| `reunioes/` | Everyone | Minutes are history. Do not rewrite what was said. Only add new minutes, with date, participants, decisions and next steps. |

## Structure of a doc

1. A clear **title**.
2. **`## Resumo`** (summary) in a few lines: what it is and why it matters.
3. **Content** in short sections, with headings that describe the subject.
4. **`## A validar`** (open questions, if any): open doubts for the product owner.
5. **`## Relacionados`** (related docs): links to neighboring docs.

## Before finishing

- Check numbers, names, prices and statuses against the code or the current source.
- Reread it as if you did not know the project. Does each sentence make sense on its own?
- Validate the relative links between files (none of them may be broken).
- Update `docs/README.md` if the structure changed.
- Do not commit unless asked.
