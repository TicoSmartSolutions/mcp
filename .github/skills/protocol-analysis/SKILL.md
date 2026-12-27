---
name: protocol-analysis
description: Investigate everything that happened with one vehicle-debts protocol (consulta, pagamento, boletos, liquidação) using the local Docker Compose logs and the PostgreSQL database (read-only), and report it in PT-BR with a timeline and a diagnosis. Use when the user gives a protocol id and asks to analyze, trace, debug or explain it (e.g. "analise o protocolo <uuid>", "o que aconteceu com o protocolo <uuid>?", "por que esse pedido travou?").
---

# Protocol Analysis

Given a protocol id (`protocol_id`), rebuild its whole story from the logs and the database and explain it. This file is in English; the report is written **in PT-BR**, in plain language.

## Rules

- **Read-only.** Only `SELECT`, `docker compose logs` and `rabbitmqctl list_queues`. Never change data, republish or consume messages, or restart containers. If a fix is needed, propose it under "Próximos passos".
- **Privacy.** Mask the plate as the logs do (`ABC***4`). Never print `pix_code`, `barcode`, `idempotency_key`, `request_fingerprint` or raw provider bodies.
- **Evidence only.** Every statement comes from a log line, a database row or the code. Label anything else as a hypothesis. A missing log does not prove that something did not happen.
- Run every command from the root of the `infrastructure` repository. Each shell call may be a new process, so keep files in the temp folder below instead of shell variables.

## Workflow

### 1. Validate the input

The protocol must be a UUID; ask for it if it is missing or malformed. Never put unvalidated text in a shell command or SQL. Check that the environment is up with `docker compose -f local/docker-compose.yml ps`. If it is down, say so and stop (starting it is the user's decision).

### 2. Read the database

Pass SQL through stdin so that `:'protocol'` and quotes work. Replace `<protocol_id>`:

```bash
docker compose -f local/docker-compose.yml exec -T postgres sh -c 'PGOPTIONS="-c default_transaction_read_only=on" psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -v ON_ERROR_STOP=1' <<'SQL'
\set protocol '<protocol_id>'

\echo === protocol and search
SELECT p.id AS protocol_id, p.created_at, p.trace_id, p.search_id, p.plate, s.status,
       s.created_at AS search_created_at, s.provider_responded_at, s.completed_at, s.delivered_at, s.notified_at
FROM search.protocols p JOIN search.searches s ON s.id = p.search_id WHERE p.id = :'protocol';

\echo === protocols sharing the same search (the first one started it)
SELECT sp.id, sp.created_at, sp.trace_id FROM search.protocols p
JOIN search.protocols sp ON sp.search_id = p.search_id WHERE p.id = :'protocol' ORDER BY sp.created_at LIMIT 10;

\echo === debts (original amounts)
SELECT d.type, d.original_amount, d.due_date, d.fetcher, d.family FROM search.debts d
JOIN search.protocols p ON p.search_id = d.search_id WHERE p.id = :'protocol' ORDER BY d.due_date;

\echo === provider responses
SELECT r.fetcher, r.attempt, r.received_at, r.payload->>'status_code' AS status_code FROM search.raw_responses r
JOIN search.protocols p ON p.search_id = r.search_id WHERE p.id = :'protocol' ORDER BY r.received_at;

\echo === orders
SELECT id, option, status, status_reason, base_amount, total_amount, provider_responded_at, created_at,
       expires_at, paid_at, chargeback_at, updated_at, trace_id
FROM payments.orders WHERE protocol_id = :'protocol' ORDER BY created_at;

\echo === payment attempts
SELECT a.id, a.order_id, a.sequence, a.method, a.installments, a.gateway, a.next_gateway, a.amount, a.status,
       a.status_reason, a.gateway_payment_id, a.pix_expires_at, a.created_at, a.updated_at, a.trace_id
FROM payments.payment_attempts a JOIN payments.orders o ON o.id = a.order_id
WHERE o.protocol_id = :'protocol' ORDER BY a.created_at;

\echo === order items (bills and settlement)
SELECT i.id, i.order_id, i.position, i.debt_type, i.due_date, i.original_amount, i.updated_amount, i.bill_amount,
       i.status, i.status_reason, i.holds_debt, i.fetcher, i.bill_fetcher, i.bill_attempts, i.settlement_attempts,
       i.bank, i.receipt IS NOT NULL AS has_receipt, i.retry_step, i.retry_at, i.updated_at
FROM payments.order_items i JOIN payments.orders o ON o.id = i.order_id
WHERE o.protocol_id = :'protocol' ORDER BY o.created_at, i.position;

\echo === bill provider responses
SELECT b.item_id, b.fetcher, b.attempt, b.received_at, b.response->>'status_code' AS status_code
FROM payments.bill_raw_responses b JOIN payments.order_items i ON i.id = b.item_id
JOIN payments.orders o ON o.id = i.order_id WHERE o.protocol_id = :'protocol' ORDER BY b.received_at;

\echo === published events (outbox)
SELECT source, type, created_at, deliver_at, published_at, attempts, last_error FROM (
  SELECT 'debts-search-api' AS source, envelope->>'type' AS type, created_at, deliver_at, published_at, attempts, last_error, routing_key
  FROM search.outbox_events
  UNION ALL
  SELECT 'payments-api', envelope->>'type', created_at, deliver_at, published_at, attempts, last_error, routing_key
  FROM payments.outbox_events) e
WHERE routing_key = :'protocol' ORDER BY created_at;

\echo === current fetcher health and settings (current values, not historical)
SELECT category, fetcher, state, consecutive_failures, opened_at, weight_factor, updated_at
FROM orchestrator.breaker_state ORDER BY category, fetcher;
SELECT key, value FROM search.app_config UNION ALL SELECT key, value FROM payments.app_config ORDER BY key;
SQL
```

For an extra one-off query without quoted literals, this form also works: `docker compose -f local/docker-compose.yml exec postgres sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "SELECT ..."'`. Check column names with `\d <schema>.<table>` when a query fails.

If the protocol is not in `search.protocols`, still search the logs, then report that it was not found (wrong id, another environment, or a database recreated with `down -v`).

### 3. Collect the logs

Start with the lines that name the protocol:

```bash
docker compose -f local/docker-compose.yml logs api-gateway debts-search-api fetcher-orchestrator-api fetch-strategies payments-api checkout settlement-worker | grep -F '<protocol_id>'
```

That is **not** enough: `api-gateway`, `fetcher-orchestrator-api` and some `checkout` lines (for example the webhook) carry only a `trace_id`. Always expand the search with the related ids:

```bash
P='<protocol_id>'; D="${TMPDIR:-/tmp}/protocol-analysis-$P"; mkdir -p "$D"
docker compose -f local/docker-compose.yml logs api-gateway debts-search-api fetcher-orchestrator-api fetch-strategies payments-api checkout settlement-worker > "$D/all.log" 2>&1
docker compose -f local/docker-compose.yml exec -T postgres sh -c 'PGOPTIONS="-c default_transaction_read_only=on" psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -At -v ON_ERROR_STOP=1' <<SQL | grep -v '^$' > "$D/ids.txt"
\set protocol '$P'
WITH p AS (SELECT * FROM search.protocols WHERE id = :'protocol'),
origin AS (SELECT sp.* FROM search.protocols sp JOIN p ON p.search_id = sp.search_id ORDER BY sp.created_at LIMIT 1),
o AS (SELECT * FROM payments.orders WHERE protocol_id = :'protocol'),
i AS (SELECT i.* FROM payments.order_items i JOIN o ON o.id = i.order_id),
a AS (SELECT a.* FROM payments.payment_attempts a JOIN o ON o.id = a.order_id)
SELECT search_id::text FROM p
UNION SELECT trace_id::text FROM p UNION SELECT trace_id::text FROM origin
UNION SELECT id::text FROM o UNION SELECT trace_id::text FROM o
UNION SELECT id::text FROM i
UNION SELECT id::text FROM a UNION SELECT trace_id::text FROM a
UNION SELECT split_part(traceparent, '-', 2) FROM search.outbox_events WHERE routing_key = :'protocol'
UNION SELECT split_part(traceparent, '-', 2) FROM payments.outbox_events WHERE routing_key = :'protocol';
SQL
echo "$P" >> "$D/ids.txt"
grep -F -f "$D/ids.txt" "$D/all.log" | grep -oE '"trace_id": "[0-9a-f]{32}"' | grep -oE '[0-9a-f]{32}' | sort -u > "$D/traces.txt"
grep -F -f "$D/ids.txt" -f "$D/traces.txt" "$D/all.log" | awk -F'"timestamp": "' '{print $2 "\t" $0}' | sort | cut -f2- > "$D/protocol.log"
wc -l "$D/protocol.log"
```

Never leave an empty line in `ids.txt` or `traces.txt`: `grep -f` would match every log line.

Read all of `$D/protocol.log`, in chunks if it is large. Then look for failures that carry no id (broker, outbox, database, circuit breaker, restarts) inside the protocol time window:

```bash
docker compose -f local/docker-compose.yml logs --since '<first_timestamp>' --until '<last_timestamp>' api-gateway debts-search-api fetcher-orchestrator-api fetch-strategies payments-api checkout settlement-worker 2>&1 | grep -E '"level": "(WARNING|ERROR|CRITICAL)"|Traceback'
docker compose -f local/docker-compose.yml exec rabbitmq rabbitmqctl list_queues name messages consumers
```

Count a failure without id only if it plausibly affected this protocol, and say that the link is by time. Messages in a `*.dlq` queue are a warning sign. The expiry and reconcile queues normally hold scheduled messages.

Two known gaps:

- **Lost logs.** Recreating a container erases its logs. If they are empty or start late, compare the protocol `created_at` with `docker compose -f local/docker-compose.yml ps --format '{{.Service}} {{.CreatedAt}}'`. Then build the timeline from the database timestamps and say that the logs are gone.
- **Order polls.** `GET /api/v1/pedidos/{pedido_id}` leaves no id in the `payments-api`, so those `api-gateway` lines cannot be linked. Search the time window for `/api/v1/pedidos/{pedido_id}` and, if reported, mark them as probable (linked only by time).

Delete `$D` when the analysis is finished.

### 4. Correlate

Expected path of a protocol. Compare it with the evidence to find where it stopped:

| Stage | Logs | Database |
|---|---|---|
| Consulta received | `api-gateway` `request_completed`; `search_answered` with origin `NEW_SEARCH`, `CACHE` or `REUSED_SEARCH` | `protocols`, `searches` |
| Provider search | `debts.search.requested` → `debt search requested` → `fetcher selected` → `external call` `fetcher.debt-search` (failure asks for the next fetcher) → `debt search completed` | outbox, `raw_responses` |
| Result | `status_changed` of `SEARCH`, `search_notification`; `FOLLOW_UP` polls; orchestrator weight or breaker change | `searches.status`, `debts` |
| Simulation | `gateway.consulta.payment_options`, `payment_simulation_unavailable` | — |
| Order and charge | `order_created`, `attempt_created`, `antifraud evaluated`, `checkout finished`, `status_changed` | `orders`, `payment_attempts` |
| PIX confirmation | `webhook published` (new trace) → `status_changed` to `APROVADA` | `paid_at` |
| Bills | `bill requested` → `fetcher.bills` → `bill completed` | `order_items`, `bill_raw_responses` |
| Settlement | `settlement evaluated`, one item at a time, then `status_changed` of item and order | `order_items.status`, `orders.status` |

How to read the ids:

- Each HTTP request creates a `trace_id`, so every poll has its own. Events keep the `trace_id` of the request that started them. A webhook starts a new one.
- With `CACHE` or `REUSED_SEARCH`, the provider search happened under the trace of the first protocol of that `search_id`. Say so, and do not mix in payments of other protocols.
- With `REUSED_SEARCH` the app may receive the older protocol instead of a new one.
- Timestamps are UTC. State the local offset (`date +%z`) once.

Common diagnoses, to confirm in the logs and in the code of the owning service:

| Symptom | Likely meaning |
|---|---|
| Search `ERRO` (HTTP 502 `PROVEDORES_INDISPONIVEIS`) | Every fetcher failed, or none was available before the deadline |
| Search `PENDENTE` beyond `search.deadline_seconds` | Request or result event lost: unpublished outbox row, consumer down or DLQ |
| Order refused or not created | Consulta older than `consultation.validity_seconds`, or debt already held by another order |
| Attempt `PENDENTE` | Charge outcome unknown; reconciliation is scheduled, the customer may have been charged |
| Order `AGUARDANDO_PAGAMENTO` after `expires_at` | Expiry postponed by a `PENDENTE` attempt, or expiry message not delivered |
| Item `AGENDADO` | Retry scheduled at `retry_at` (normal until then); it blocks the next items |
| Item `GERANDO_BOLETO` or `LIQUIDANDO` for a long time | Bill or settlement answer never arrived |
| Item `MANUAL`, order `PENDENCIA_MANUAL` | A person must act; read `status_reason` |
| Database and logs disagree | Containers recreated (logs lost), message still in flight, or a real bug: investigate |

When the cause is not clear from the evidence, read the code of the owning service before concluding. See the `AGENTS.md` of `mcp` and of each repository for the business rules.

### 5. Report

Answer in the chat with the template below; write a file only if the user asks. Keep every section. When one does not apply, write one line saying why (for example "Nenhum pedido criado"). Merge repeated lines (polls, identical retries) into one row with count, interval and first and last time, but never merge errors or state changes with different content.

````markdown
# Análise do protocolo `<protocol_id>`

## 1. Resumo

**Situação:** ✅ concluído | ⏳ em andamento (esperado) | ⚠️ concluído com ressalvas | ❌ falhou | 🧊 travado

<3 a 5 frases: o que o cliente pediu, o que aconteceu, como terminou e se há algo a fazer.>

| | |
|---|---|
| Placa | ABC***4 |
| Consulta | <status> — <n> débitos — origem <nova, cache ou reaproveitada> |
| Pagamento | <status do pedido> — <opção> — <forma> — R$ <total> |
| Liquidação | <x de y itens liquidados> |
| Início, fim e duração | <hora UTC> → <hora UTC> (<duração>); horário local = UTC<offset> |
| Dinheiro do cliente | <não cobrado, cobrado, incerto ou estornado> |

## 2. Identificadores

| Tipo | Valor | Para que serve |
|---|---|---|
| protocol_id / search_id / order_id / attempt_id / item_id | … | … |
| trace_id | … | <requisição ou fluxo que ele representa> |

## 3. Linha do tempo

| # | Horário (UTC) | Serviço | O que aconteceu | Relação com outros logs e com o serviço |
|---|---|---|---|---|
| 1 | 00:00:00.000 | <serviço> | `<mensagem do log>`: <explicação simples, com os dados relevantes> | <papel do serviço neste passo; qual linha causou esta e qual ela provoca; o que as liga (trace_id, evento, id)> |

Passos sem log, conhecidos só pelo banco, entram marcados como "(banco)".

## 4. Consulta de débitos

| Fetcher | Tentativa | Resultado | Duração | Motivo ou erro |
|---|---|---|---|---|

| Tipo | Vencimento | Valor original | Fetcher |
|---|---|---|---|

<Cache, fallback, circuit breaker e data de referência dos juros, quando relevante.>

## 5. Pagamento

<Pedido: opção, base, total, criação, validade e pagamento.>

| # | Forma e parcelas | Gateway | Valor | Status | Motivo |
|---|---|---|---|---|---|

<Antifraude, troca de gateway, PIX e webhook, reconciliação, expiração, chargeback.>

## 6. Boletos e liquidação

| Item | Débito | Original → atualizado → boleto | Status | Boleto (fetcher, tentativas) | Liquidação (banco, tentativas) | Próxima tentativa ou motivo |
|---|---|---|---|---|---|---|

## 7. Mensagens e eventos

| Evento | Publicado por | Criado | Publicado (atraso) | Consumido por | Observação |
|---|---|---|---|---|---|

<Filas com mensagens paradas e DLQs.>

## 8. Problemas e anomalias

| Gravidade | O que houve | Evidência | Causa (confirmada ou hipótese) | Impacto para o cliente |
|---|---|---|---|---|

## 9. Tempos

| Etapa | Duração | Limite ou prazo | Observação |
|---|---|---|---|

## 10. Conferência e lacunas

- **Logs × banco:** <batem ou onde divergem>.
- **Não foi possível verificar:** <logs perdidos, serviços sem registro, filtros por tempo>.

## 11. Próximos passos

<Ações concretas, ou "Nenhuma ação necessária".>
````
