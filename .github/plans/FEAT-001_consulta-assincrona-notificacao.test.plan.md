---
name: FEAT-001 — Plano de testes backend
overview: Sem TODOs novos; os casos foram escritos na implementação e na revisão. 100% de linha e ramo nos 3 serviços alterados.
status: done
todos: []
---

# Plano de Testes — FEAT-001 Consulta assíncrona com notificação

## 1. Escopo
`debts-search-api`, `fetcher-orchestrator-api` e `fetch-strategies`. No `api-gateway` só mudaram
documentação e docstring.

## 2. Estratégia
Suítes existentes, com SQLite temporário, relógio, broker e canal de notificação falsos:
`.venv/bin/pytest --cov=app --cov-branch --cov-report=term-missing`
(`fetch-strategies`: `--cov=core --cov=providers --cov=worker`).

## 3. TODOs
Nenhum. A conferência da matriz não achou requisito nem ramo sem teste, e criar casos repetidos não
acrescentaria proteção.

| Serviço | Testes | Cobertura (linha e ramo) |
| --- | --- | --- |
| debts-search-api | 270 | 100% |
| fetcher-orchestrator-api | 173 | 100% |
| fetch-strategies | 355 | 100% |

## 4. Rastreabilidade
| Requisito | Onde está testado |
| --- | --- |
| RF-1, RN-1, RN-8, RN-9 | `test_start_search.py`, `test_routes_consultas.py` |
| RF-2, RN-3 | `test_follow_search.py`, `test_routes_consultas.py`, `test_expiry.py` |
| RF-5, RN-4 | `test_start_search.py` (cache), `test_cache.py` |
| RF-6, RN-2 | `test_fetch_workflow.py`, `test_stack.py`, `test_worker.py` e os testes de configuração e circuit breaker do orquestrador |
| RF-7, RF-8, RN-5, RN-6, RN-7, RNF-3 | `test_notify_undelivered.py`, `test_delivery.py`, `test_follow_search.py` |
| RNF-1, RNF-4, RNF-5 | `test_notify_undelivered.py` (lote e réplicas), `test_start_search.py` (simultâneas) |
| RNF-7 | configuração do `docker-compose.yml` (`RABBITMQ_PREFETCH_COUNT=50`), a validar no QA |

O fluxo completo entre serviços fica para o plano de QA.
