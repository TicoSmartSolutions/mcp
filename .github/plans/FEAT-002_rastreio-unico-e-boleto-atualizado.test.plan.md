---
name: FEAT-002 — Plano de testes backend
overview: api-gateway, 3 casos em 1 TODO; meta de 100% de linha e desvio do código alterado
status: done
todos:
  - id: TT-01
    content: api-gateway/tests/test_journey.py
    agent: TestEngineer
    repo: api-gateway
    status: done
---

# Plano de Testes — FEAT-002 Rastreio único e boleto atualizado

## 1. Escopo

Cobertura medida em 6 repositórios, mais os mocks, depois da implementação e da
[revisão](FEAT-002_rastreio-unico-e-boleto-atualizado.review.plan.md). Todo o código alterado já
está coberto pelos testes escritos na implementação, com uma exceção:
`api-gateway/app/middlewares/journey.py` (linhas 57, 81, 82, 85).

## 2. Estratégia

Testes de unidade do middleware isolado (a validação barra esses corpos antes, na cadeia completa),
sem banco. Fixtures existentes de `tests/test_journey.py`.

## 3. TODOs

### TT-01 — `api-gateway/tests/test_journey.py`
- **Repositório**: api-gateway
- **Código sob teste**: `app/middlewares/journey.py`
- **Testes existentes a corrigir**: nenhum
- **Casos**:
  - **TC-01** — O corpo de um pedido chega quebrado; o pedido segue como veio e nenhum protocolo vai para o registro.
    - Arrange: `JourneyMiddleware` sobre uma aplicação falsa; `POST /api/v1/pedidos` com JSON inválido.
    - Act: chamar o middleware.
    - Assert: a aplicação recebe os mesmos bytes; nenhum protocolo ligado; sem erro.
    - Requisitos: RF-3, RNF-3
  - **TC-02** — O pedido traz um conteúdo que não é um formulário com campos, ou o protocolo não é um texto; segue sem protocolo.
    - Arrange: corpos `[]`, `"texto"` e `{"protocolo": 123}`.
    - Act: chamar o middleware.
    - Assert: igual ao TC-01.
    - Requisitos: RF-3, RNF-3
  - **TC-03** — O cliente desiste no meio do envio; o pedido não é levado adiante.
    - Arrange: `receive` que devolve `http.disconnect`.
    - Act: chamar o middleware em `POST /api/v1/pedidos`.
    - Assert: a aplicação não é chamada e nada é enviado como resposta.
    - Requisitos: RNF-3
- **Validação**: `.venv/bin/pytest --cov=app --cov-branch --cov-report=term-missing` no api-gateway.

## 4. Rastreabilidade

Os demais requisitos estão cobertos pelos testes da implementação.

| Requisito | Onde |
| --- | --- |
| RF-1, RF-2, RNF-4 | vehicle-debts-common/tests (`test_journey.py`, `test_http.py`) |
| RF-3, RF-4 | api-gateway/tests/test_journey.py (e TC-01 a TC-03) |
| RF-5 | debts-search-api/tests |
| RF-6, RF-9 | payments-api/tests |
| RF-7 | payment-strategies/tests, infrastructure/mocks/tests |
| RF-8 | vehicle-debts-common, payments-api, fetch-strategies, mocks |
