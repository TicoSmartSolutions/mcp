---
name: FEAT-002 — Rastreio único por jornada e boleto no valor atualizado
overview: Ajuste e bug fix em 8 repositórios (biblioteca, gateway, APIs, mocks e skill de análise), com 11 TODOs.
status: done
todos:
  - id: T-01
    content: Trace de jornada na biblioteca comum
    agent: SoftwareEngineer
    repo: vehicle-debts-common
    depends_on: []
    status: done
  - id: T-02
    content: Valor atualizado no contrato do boleto
    agent: SoftwareEngineer
    repo: vehicle-debts-common
    depends_on: []
    status: done
  - id: T-03
    content: Jornada e log de entrada no api-gateway
    agent: SoftwareEngineer
    repo: api-gateway
    depends_on: [T-01]
    status: done
  - id: T-04
    content: Jornada na consulta (debts-search-api)
    agent: SoftwareEngineer
    repo: debts-search-api
    depends_on: [T-01]
    status: done
  - id: T-05
    content: Jornada nos pedidos e consumidores da payments-api
    agent: SoftwareEngineer
    repo: payments-api
    depends_on: [T-01]
    status: done
  - id: T-06
    content: Boleto pedido e conferido no valor atualizado
    agent: SoftwareEngineer
    repo: payments-api
    depends_on: [T-02]
    status: done
  - id: T-07
    content: Jornada no checkout, no webhook e na liquidação
    agent: SoftwareEngineer
    repo: payment-strategies
    depends_on: [T-01]
    status: done
  - id: T-08
    content: Fetchers enviam o valor atualizado
    agent: SoftwareEngineer
    repo: fetch-strategies
    depends_on: [T-01, T-02]
    status: done
  - id: T-09
    content: Mocks de boleto e de gateway de pagamento
    agent: SoftwareEngineer
    repo: infrastructure
    depends_on: []
    status: done
  - id: T-10
    content: Relatório da skill protocol-analysis
    agent: SoftwareEngineer
    repo: mcp
    depends_on: []
    status: done
  - id: T-11
    content: Documentação geral
    agent: SoftwareEngineer
    repo: mcp
    depends_on: [T-03, T-04, T-05, T-06, T-07, T-08, T-09, T-10]
    status: done
---

# Plano de Desenvolvimento — FEAT-002 Rastreio único por jornada e boleto no valor atualizado

## 1. Objetivo

Corrigir os 5 pontos vistos no relatório do protocolo `8e46416c-12fb-43e5-9e88-cf723cd3bda8`:

1. O `trace_id` muda a cada requisição. Passa a haver **um `trace_id` por jornada**, da consulta ao pagamento, para os desenvolvedores depurarem o fluxo. É um valor próprio, diferente do protocolo (identificador do usuário final), e os dois ficam ligados.
2. O `api-gateway` aparece depois do `debts-search-api` porque só grava o log ao terminar. Passa a gravar também na entrada.
3. A coluna "Relação com outros logs e com o serviço" vira "Explicação de negócio".
4. Números mal formatados no relatório: texto quebrado entre dois `R$` e formatos misturados.
5. Boletos emitidos sem juros (R\$ 1.800,50 em vez de R\$ 2.355,93). Passam a ser pedidos e conferidos no valor atualizado.

**Critérios de sucesso**

- Filtrar os logs pelo `trace_id` de um protocolo novo mostra consulta, simulação, pedido, webhook, boleto e liquidação.
- Com o `trace_id` se acha o protocolo, e com o protocolo se acha o `trace_id`: pelos logs (as linhas trazem os dois) e pelo banco (`search.protocols`).
- Nenhum boleto é liquidado com valor diferente do `updated_amount` do item.

## 2. Contexto

| Item | Valor |
| --- | --- |
| Tipo | ajuste (rastreio e relatório) e bug fix (boleto) |
| Público impactado | interno (depuração) e cliente final (valor pago ao órgão) |
| Repositórios | `vehicle-debts-common`, `api-gateway`, `debts-search-api`, `payments-api`, `payment-strategies`, `fetch-strategies`, `infrastructure`, `mcp` |
| Feature flag | não se aplica |

## 3. Escopo

### Dentro do escopo

- `trace_id` de jornada em HTTP, filas, webhook e logs.
- `protocol_id` nos logs dos serviços que hoje não o têm.
- Log de entrada no `api-gateway`.
- Valor atualizado no pedido, na emissão e na conferência do boleto.
- Skill `protocol-analysis`.

### Fora do escopo

- OpenTelemetry, Jaeger e métricas.
- Mudança de banco de dados ou correção de dados antigos.
- Frontend: sem mudança (a tela de erro já mostra o `trace_id` como código de suporte).
- Trace único em `GET /api/v1/pagamentos/gateway-cartao`, que não tem protocolo.

## 4. Regras de Negócio

| ID | Regra | Fonte |
| --- | --- | --- |
| RN-1 | Cada jornada tem um `trace_id` próprio, da consulta ao pagamento, usado por desenvolvedores. O protocolo continua sendo o identificador do usuário final. Um não é calculado a partir do outro. | pedido do usuário |
| RN-2 | O `trace_id` da jornada é o da requisição que criou o protocolo, gravado junto dele. Requisições e mensagens seguintes passam a usá-lo, inclusive na busca reaproveitada (protocolo antigo). | pedido; `search.protocols.trace_id` já existente |
| RN-3 | Requisição sem protocolo (gateway do cartão, rejeitada por rate limit ou validação, rota inexistente) mantém um `trace_id` próprio. | limitação técnica |
| RN-4 | Quando um serviço descobre o protocolo depois de começar, as linhas seguintes levam `request_trace_id` (o anterior). | pedido (ligar os dois) |
| RN-5 | O boleto é pedido no valor atualizado do item (com juros). | pedido; `payments-api/AGENTS.md` ("a base de cálculo é sempre o valor atualizado") |
| RN-6 | Boleto emitido com valor diferente do atualizado vai para `MANUAL` e não é liquidado. | decisão do usuário |
| RN-7 | O relatório explica cada linha em linguagem de negócio, sem termos técnicos, com a ligação com outros passos e serviços. | pedido |
| RN-8 | Consulta respondida pelo cache cria outra jornada; o log da resposta aponta o protocolo e o `trace_id` da busca original. | derivada de RN-1 |

## 5. Requisitos Funcionais

| ID | Requisito | Regras | Repositório |
| --- | --- | --- | --- |
| RF-1 | Biblioteca: função única para entrar na jornada (`trace_id` e protocolo); campo `request_trace_id` no log. | RN-2, RN-4 | vehicle-debts-common |
| RF-2 | Biblioteca: `protocol_id` propagado entre serviços (cabeçalho `X-Protocol-Id` no HTTP e header nas mensagens); a resposta interna devolve `X-Trace-Id` e `X-Protocol-Id`, lidos por quem chamou. | RN-1, RN-2 | vehicle-debts-common |
| RF-3 | Gateway entra na jornada pelo que a API chamada devolve e registra o protocolo do caminho ou do corpo do `POST /pedidos`. | RN-2, RN-3 | api-gateway |
| RF-4 | Gateway grava `request_received` na entrada (método e rota modelo, sem ids). | — | api-gateway |
| RF-5 | `debts-search-api` entra na jornada do protocolo em leitura, busca reaproveitada, resultado da busca, prazo vencido e notificação; no cache, registra a busca original. | RN-2, RN-8 | debts-search-api |
| RF-6 | `payments-api` entra na jornada em simulação, pedido, pagamento, consulta do pedido e em todos os consumidores. | RN-1, RN-4 | payments-api |
| RF-7 | Checkout e liquidação ficam na jornada; o webhook traz protocolo e `trace_id` em `external_reference`. | RN-1, RN-2 | payment-strategies, infrastructure |
| RF-8 | `bills.requested` e o pedido ao provedor levam o valor atualizado. | RN-5 | vehicle-debts-common, payments-api, fetch-strategies, infrastructure |
| RF-9 | `payments-api` compara o valor emitido com o atualizado; diferença leva a `MANUAL` com `bill_amount_changed` e log de aviso com os dois valores. | RN-6 | payments-api |
| RF-10 | Skill `protocol-analysis`: nova correlação por jornada, coluna "Explicação de negócio", regras de formatação de números e verificação do valor do boleto. | RN-7 | mcp |
| RF-11 | Documentação atualizada. | todas | todos |

## 6. Requisitos Não Funcionais

| ID | Categoria | Requisito |
| --- | --- | --- |
| RNF-1 | Segurança | Na borda pública, `traceparent` e `X-Protocol-Id` recebidos continuam ignorados. Só são aceitos protocolo UUID v4 e `trace_id` de 32 caracteres hexadecimais válidos. `external_reference` só é lido depois de conferida a assinatura do webhook. |
| RNF-2 | Privacidade | Nenhum dado pessoal, de cartão, código de barras ou corpo entra nos logs. |
| RNF-3 | Resiliência | Entrar na jornada nunca gera erro: valor ausente ou inválido é ignorado. |
| RNF-4 | Manutenibilidade | A regra de entrar na jornada fica só na biblioteca; os serviços apenas chamam. |
| RNF-5 | Compatibilidade | Sem migração. Webhook sem `external_reference` continua aceito. Protocolos já criados têm `trace_id` gravado e também funcionam. |
| RNF-6 | Observabilidade | Toda linha de log ligada a um protocolo tem `trace_id` e `protocol_id`, para achar um pelo outro. |

## 7. Dependências e Pré-requisitos

- **Ordem entre repositórios**: biblioteca primeiro (T-01, T-02). Ela é instalada da pasta ao lado, sem publicar pacote.
- **Serviços externos e secrets**: nenhum.
- **Infraestrutura**: reconstruir os containers. O campo novo do boleto é obrigatório, então não deve haver mensagem de boleto em andamento na hora da troca.
- **Dados / migrações / backfill**: nenhum. Itens antigos já liquidados não mudam.
- **Decisões de negócio pendentes**: nenhuma que bloqueie.

## 8. Decisões e Ambiguidades

| # | Categoria | Questão | Resolução | Status |
| --- | --- | --- | --- | --- |
| 1 | Rastreio | Como ter um `trace_id` por jornada? | Valor próprio, independente do protocolo, gravado junto dele e recuperado nos passos seguintes. | confirmada |
| 2 | Boleto | Como corrigir o item 8? | Emitir no valor atualizado; diferença vai para `MANUAL`. | confirmada |
| 3 | Relatório | Qual o problema de números? | Texto quebrado entre dois `R$` e formatos misturados. | confirmada |
| 4 | Ordem dos logs | O gateway foi chamado depois? | Não. Ele grava o log ao terminar. | confirmada |
| 5 | Rastreio | Gateway do cartão não tem protocolo. | Fica com `trace_id` próprio. | confirmada |
| 6 | Rastreio | Como o webhook sabe a jornada? | A cobrança envia `external_reference` = `<protocolo>:<trace_id>` e o gateway de pagamento devolve (um campo livre, comum em gateways reais). | confirmada |
| 7 | Boleto | Criar um motivo novo para a diferença? | Não; usar `bill_amount_changed`, que já tem mensagem para o cliente. | confirmada |
| 8 | Boleto | Um provedor real calcula os juros sozinho. | O mock emite no valor pedido; a conferência do RF-9 protege contra diferença. | confirmada |
| 9 | Rastreio | Nos pedidos seguintes (acompanhamento, pedido, webhook), o gateway só conhece a jornada depois da resposta. | A linha de chegada fica com um `trace_id` provisório, ligado pelo `request_trace_id`. A alternativa (o gateway guardar protocolo e `trace_id` no Redis) cria estado novo. | confirmada |
| 10 | Rastreio | A tela de erro mostra o `trace_id` ao usuário final. | Manter como código de suporte para repassar ao time. | confirmada |

## 9. Arquitetura e Fluxo

```mermaid
sequenceDiagram
    participant S as Site
    participant G as api-gateway
    participant D as debts-search-api
    participant P as payments-api
    participant K as checkout
    participant M as Gateway de pagamento
    S->>G: POST /consultas (trace T, novo)
    G->>D: traceparent T
    D->>D: grava protocolo P com trace T
    D-->>G: X-Trace-Id T + X-Protocol-Id P
    S->>G: GET /consultas/{P} (trace provisório)
    G->>D: repassa
    D->>D: lê o trace T gravado e entra na jornada
    D-->>G: X-Trace-Id T + X-Protocol-Id P
    S->>G: POST /pedidos (protocolo no corpo)
    G->>P: repassa
    P->>D: lê a consulta
    D-->>P: X-Trace-Id T
    P->>K: traceparent T + X-Protocol-Id P
    K->>M: cobrança com external_reference P:T
    M->>G: webhook (trace provisório)
    G->>K: repassa
    K->>K: confere assinatura e entra na jornada (T)
    K-->>G: X-Trace-Id T + X-Protocol-Id P
    K->>P: payment.status_changed (T)
```

Rotas `/pedidos/{id}`: a `payments-api` carrega o pedido, entra na jornada com o `trace_id` gravado nele e devolve os dois cabeçalhos; o gateway entra também.

Como achar um pelo outro: nos logs, filtrar por `trace_id` ou por `protocol_id` (as linhas trazem os dois); no banco, `search.protocols` tem `id` e `trace_id`.

### Design de código

| Componente | Camada / Repositório | Responsabilidade | Padrão / Princípio | Justificativa | Referência existente |
| --- | --- | --- | --- | --- | --- |
| `join_journey` e `join_from_response` | biblioteca comum | Trocar o trace atual pelo da jornada | função simples | uma única regra, sem variação | `tracing.py` |
| `TraceMiddleware` e consumidores | biblioteca comum | Propagar `protocol_id` | Decorator (já existente) | preocupação transversal | `tracing.py`, `messaging/` |
| Protocolo da requisição | `api-gateway` middleware | Registrar o protocolo nos logs | Chain of Responsibility (já existente), rotas como dados | entra na cadeia atual | `middlewares/`, `endpoints.py` |
| `external_reference` | adapters de webhook | Ler protocolo e `trace_id` devolvidos | Adapter (já existente) | contrato externo | `gateways/webhooks/adapters.py` |
| Conferência do boleto | `payments-api` service | Comparar valores | sem padrão | uma comparação | `bill_results.py` |

Extensão: um serviço novo herda o rastreio pelo middleware e pelo consumidor da biblioteca; só chama `join_journey` quando lê do próprio banco o `trace_id` de um protocolo.

## 10. Riscos

| Risco | Impacto | Mitigação |
| --- | --- | --- |
| Entrar na jornada dentro de um bloco `log_context` e o `trace_id` antigo voltar na saída | logs errados | teste obrigatório no T-01 |
| Quem conhece um protocolo grava logs sob a jornada dele ao consultá-lo | ruído nos logs | o protocolo já dá acesso à consulta; cada requisição é separada pelo `request_trace_id` |
| Mensagem de boleto antiga sem o campo novo | vai para DLQ | reconstruir o ambiente sem mensagens pendentes |
| Muitas requisições no mesmo trace (acompanhamentos) | difícil separar uma da outra | horário e rota de cada linha |

## 11. TODOs

| ID | Título | Agente | Repositório | Depende de | Onda | Requisitos |
| --- | --- | --- | --- | --- | --- | --- |
| T-01 | Trace de jornada | SoftwareEngineer | vehicle-debts-common | — | 1 | RF-1, RF-2 |
| T-02 | Contrato do boleto | SoftwareEngineer | vehicle-debts-common | — | 1 | RF-8 |
| T-09 | Mocks | SoftwareEngineer | infrastructure | — | 1 | RF-7, RF-8 |
| T-10 | Skill de análise | SoftwareEngineer | mcp | — | 1 | RF-10 |
| T-03 | Gateway | SoftwareEngineer | api-gateway | T-01 | 2 | RF-3, RF-4 |
| T-04 | Consulta | SoftwareEngineer | debts-search-api | T-01 | 2 | RF-5 |
| T-05 | Pedidos (rastreio) | SoftwareEngineer | payments-api | T-01 | 2 | RF-6 |
| T-06 | Pedidos (boleto) | SoftwareEngineer | payments-api | T-02 | 2 | RF-8, RF-9 |
| T-07 | Checkout e liquidação | SoftwareEngineer | payment-strategies | T-01 | 2 | RF-7 |
| T-08 | Fetchers | SoftwareEngineer | fetch-strategies | T-01, T-02 | 2 | RF-2, RF-8 |
| T-11 | Documentação geral | SoftwareEngineer | mcp | T-03 a T-10 | 3 | RF-11 |

### T-01 — Trace de jornada na biblioteca comum
- **Agente**: SoftwareEngineer
- **Repositório**: vehicle-debts-common
- **Depende de**: —
- **Requisitos cobertos**: RN-1, RN-2, RN-4, RF-1, RF-2, RNF-1, RNF-3, RNF-4, RNF-6
- **Arquivos**: modificar `src/vehicle_debts_common/{tracing.py, logging.py}`, `messaging/` (RabbitMQ e memória), `AGENTS.md`/`README.md` e testes
- **Descrição**:
  - `join_journey(trace_id: str | None, protocol_id: str | UUID | None)`: vale até o fim da requisição ou mensagem atual. Vincula `protocol_id`, troca o `trace_id` do contexto e, se o id mudou, vincula `request_trace_id` (novo campo de `LOG_CONTEXT_FIELDS`). O `X-Trace-Id` da resposta passa a refletir a jornada. Idempotente. A geração do `trace_id` não muda.
  - `join_from_response(headers)`: lê `X-Trace-Id` e `X-Protocol-Id` da resposta de uma API interna e chama `join_journey`.
  - `outgoing_headers()` envia `X-Protocol-Id` (HTTP) e o header equivalente (mensagem) quando houver `protocol_id` no contexto. `TraceMiddleware` com `accept_incoming=True` e os consumidores vinculam o valor recebido, se válido. Com `accept_incoming=False`, ignora e não devolve `X-Protocol-Id`.
  - `TraceMiddleware` com `accept_incoming=True` devolve `X-Protocol-Id` quando houver.
  - Não mudar a tabela outbox.
- **Design**: função simples e extensão do middleware e dos consumidores atuais (Decorator já existente). Sem classe nova por serviço.
- **Critérios de aceite**:
  - [ ] Entrar na jornada dentro de um bloco `log_context` não faz o `trace_id` antigo voltar ao sair do bloco.
  - [ ] Valor inválido não muda nada e não gera erro.
  - [ ] Borda pública ignora `X-Protocol-Id` e `traceparent` recebidos.
  - [ ] Código segue `code.instructions.md`, `quality.instructions.md` e o design definido.
- **Validação**: `pytest` e `ruff check . && ruff format --check .`

### T-02 — Valor atualizado no contrato do boleto
- **Agente**: SoftwareEngineer
- **Repositório**: vehicle-debts-common
- **Depende de**: —
- **Requisitos cobertos**: RN-5, RF-8
- **Arquivos**: modificar `src/vehicle_debts_common/contracts/events.py` e testes dos contratos
- **Descrição**: `BillDebt` ganha `updated_amount: PositiveMoney`, obrigatório. `original_amount` continua.
- **Design**: sem padrão; um campo de contrato.
- **Critérios de aceite**:
  - [ ] `bills.requested` sem `updated_amount` é rejeitado.
  - [ ] Dinheiro continua como texto, sem `float`.
  - [ ] Código segue os padrões do projeto.
- **Validação**: `pytest` e `ruff check . && ruff format --check .`

### T-03 — Jornada e log de entrada no api-gateway
- **Agente**: SoftwareEngineer
- **Repositório**: api-gateway
- **Depende de**: T-01
- **Requisitos cobertos**: RN-2, RN-3, RN-4, RF-3, RF-4, RNF-1, RNF-2, RNF-6
- **Arquivos**: modificar `app/middlewares/`, `app/proxy.py`, `app/aggregator.py`, `AGENTS.md`, `README.md` e testes
- **Descrição**:
  - Vincular `protocol_id` aos logs com o `{protocolo}` do caminho e, no `POST /api/v1/pedidos`, com o `protocolo` do corpo, depois da validação (sem trocar o `trace_id`).
  - Depois de cada resposta da API dona (proxy e junção), `join_from_response`. Na junção, antes de chamar a simulação. Não repassar `X-Protocol-Id` ao cliente.
  - Log `request_received` (método e rota modelo) na entrada; `/health` em `DEBUG`.
- **Design**: passo na cadeia de middlewares atual; o que é lido de cada rota fica como dado no catálogo, sem `if` por rota.
- **Critérios de aceite**:
  - [ ] `request_received` aparece antes dos logs das APIs.
  - [ ] Acompanhamento, pedido e webhook respondem com o `X-Trace-Id` da consulta.
  - [ ] Com a API dona fora do ar, os logs ainda trazem o `protocol_id`.
  - [ ] Protocolo inválido continua dando 400, com trace próprio.
  - [ ] Nenhum id é logado dentro da rota.
  - [ ] Código segue os padrões do projeto.
- **Validação**: `pytest` e `ruff check . && ruff format --check .`

### T-04 — Jornada na consulta
- **Agente**: SoftwareEngineer
- **Repositório**: debts-search-api
- **Depende de**: T-01
- **Requisitos cobertos**: RN-2, RN-8, RF-5, RNF-3, RNF-6
- **Arquivos**: modificar `app/services/start_search.py`, `app/services/search_view.py`, `app/repository.py`, `app/observers.py`, `app/consumer.py`, `app/services/notify_undelivered.py`, `AGENTS.md` e testes
- **Descrição**:
  - A criação do protocolo não muda (`uuid4()`, grava o `trace_id` da requisição).
  - `join_journey` com o `trace_id` e o id gravados no protocolo: busca reaproveitada, leitura por protocolo (pública e interna), resultado da busca (primeiro protocolo da busca), prazo vencido e notificação de cada protocolo.
  - Consulta vinda do cache: `search_answered` leva também `origin_protocol_id` e `origin_trace_id` (primeiro protocolo daquela busca).
  - A mensagem da outbox é gravada já dentro da jornada.
- **Design**: sem padrão; reutiliza `join_journey` e o repositório atual.
- **Critérios de aceite**:
  - [ ] Ler um protocolo responde com o `trace_id` gravado na criação.
  - [ ] Busca reaproveitada responde com o `trace_id` do protocolo antigo.
  - [ ] Resposta do cache permite achar o `trace_id` da busca original.
  - [ ] `search_notification` sai com `trace_id` e `protocol_id`.
  - [ ] Código segue os padrões do projeto.
- **Validação**: `pytest` (fila de banco) e `ruff check . && ruff format --check .`

### T-05 — Jornada nos pedidos e consumidores
- **Agente**: SoftwareEngineer
- **Repositório**: payments-api
- **Depende de**: T-01
- **Requisitos cobertos**: RN-1, RN-2, RN-4, RF-6, RNF-6
- **Arquivos**: modificar `app/clients/debts_search.py`, `app/services/` (`create_order.py`, `pay_order.py`, consulta do pedido, `payment_processor.py`, `attempt_reconciliation.py`, expiração), `app/consumers/` e testes. Não editar `generate_bill.py`, `bill_results.py` nem `AGENTS.md` (são do T-06)
- **Descrição**:
  - `DebtsSearchClient` chama `join_from_response` ao ler a consulta (cobre simulação e criação do pedido), antes de gravar pedido, tentativa ou outbox.
  - Ao carregar um pedido já criado, `join_journey(order.trace_id, order.protocol_id)` antes de qualquer log, tentativa ou outbox.
- **Design**: sem padrão; o fluxo comum de `item_consumer.py` é o ponto único dos consumidores de item.
- **Critérios de aceite**:
  - [ ] `orders.trace_id` e `payment_attempts.trace_id` são iguais ao `search.protocols.trace_id` do protocolo.
  - [ ] Os eventos publicados depois do webhook usam o trace da jornada.
  - [ ] `GET /pedidos/{id}` devolve `X-Trace-Id` da jornada e `X-Protocol-Id`.
  - [ ] Código segue os padrões do projeto.
- **Validação**: `pytest` com `PAYMENTS_TEST_DATABASE_URL` (fila de banco) e `ruff check . && ruff format --check .`

### T-06 — Boleto no valor atualizado
- **Agente**: SoftwareEngineer
- **Repositório**: payments-api
- **Depende de**: T-02
- **Requisitos cobertos**: RN-5, RN-6, RF-8, RF-9, RNF-2
- **Arquivos**: modificar `app/commands/generate_bill.py`, `app/services/bill_results.py`, `AGENTS.md` e testes
- **Descrição**:
  - `GenerateBillCommand` envia `updated_amount=item.updated_amount`.
  - Em `ISSUED`, se `data.amount != item.updated_amount`: log `bill_amount_mismatch` (WARNING, valor esperado e recebido, sem código de barras), item `MANUAL` com `bill_amount_changed`, sem liquidar, e a fila do pedido segue.
  - No `AGENTS.md`, registrar a regra do boleto e o `trace_id` de jornada.
- **Design**: sem padrão; reaproveitar `_send_to_manual` e a máquina de estados.
- **Critérios de aceite**:
  - [ ] Valor igual segue para a liquidação.
  - [ ] Um centavo de diferença, para mais ou menos, vai para `MANUAL` e não publica `settlement.requested`.
  - [ ] Código segue os padrões do projeto.
- **Validação**: `pytest` com `PAYMENTS_TEST_DATABASE_URL` (fila de banco) e `ruff check . && ruff format --check .`

### T-07 — Jornada no checkout, webhook e liquidação
- **Agente**: SoftwareEngineer
- **Repositório**: payment-strategies
- **Depende de**: T-01
- **Requisitos cobertos**: RN-1, RN-2, RN-4, RF-7, RNF-1, RNF-5, RNF-6
- **Arquivos**: modificar `gateways/facade.py`, `gateways/charge_builder.py`, `gateways/providers/{pix.py, card.py}`, `gateways/webhooks/{adapters.py, receiver.py}`, `apps/settlement_worker/worker.py`, `AGENTS.md` e testes
- **Descrição**:
  - A cobrança PIX e de cartão envia `external_reference` = `<protocol_id>:<trace_id atual>`.
  - O Adapter lê e separa `external_reference` (opcional). O receptor chama `join_journey` depois da assinatura conferida e antes de publicar.
  - Cobrança, consulta da cobrança e liquidação já recebem a jornada pela biblioteca; conferir que os logs trazem os dois campos.
- **Design**: estender o Adapter de webhook e o Builder de cobrança atuais.
- **Critérios de aceite**:
  - [ ] Webhook com assinatura inválida não muda o trace.
  - [ ] Webhook sem `external_reference`, ou com valor mal formado, continua sendo publicado.
  - [ ] `webhook published` sai com o `trace_id` da jornada e `request_trace_id`.
  - [ ] Logs do checkout e da liquidação têm `trace_id` e `protocol_id`.
  - [ ] Código segue os padrões do projeto.
- **Validação**: `pytest` (suítes do repositório) e `ruff check . && ruff format --check .`

### T-08 — Fetchers
- **Agente**: SoftwareEngineer
- **Repositório**: fetch-strategies
- **Depende de**: T-01, T-02
- **Requisitos cobertos**: RN-1, RN-5, RF-2, RF-8, RNF-6
- **Arquivos**: modificar `providers/provider_a/payloads.py`, `providers/provider_b/payloads.py`, `worker.py` (se preciso para o log), `AGENTS.md` e testes
- **Descrição**:
  - O pedido de boleto leva `updated_amount`: campo `debt.updated_amount` no JSON do Provedor A e elemento `<updated_value>` dentro da dívida no XML do Provedor B (`original_amount`/`<value>` continuam).
  - O rastreio vem da biblioteca (mensagem e chamadas ao orquestrador); só conferir os logs.
- **Design**: Adapter já existente; só muda o payload.
- **Critérios de aceite**:
  - [ ] Os dois provedores enviam o valor atualizado, como texto.
  - [ ] Os logs da busca, do boleto e do orquestrador têm `trace_id` da jornada e `protocol_id`.
  - [ ] Código segue os padrões do projeto.
- **Validação**: `pytest` e `ruff check . && ruff format --check .`

### T-09 — Mocks
- **Agente**: SoftwareEngineer
- **Repositório**: infrastructure
- **Depende de**: —
- **Requisitos cobertos**: RF-7, RF-8, RNF-5
- **Arquivos**: modificar `mocks/app/{bills.py, provider_a.py, provider_b.py, pix_gateway.py, card_gateway.py, webhooks.py}`, `mocks/README.md`, `README.md` (seção "Rastrear um fluxo"), `AGENTS.md` e testes
- **Descrição**:
  - Boleto: receber `updated_amount` (JSON) e `<updated_value>` (XML), obrigatório. `ISSUED` e `ALREADY_PAID` devolvem esse valor; `AMOUNT_CHANGED` devolve esse valor × 1,10. O código de barras usa o valor atualizado.
  - Gateways: aceitar `external_reference` opcional na cobrança, guardar e devolver no webhook.
- **Design**: sem padrão; seguir `bills.py` e `webhooks.py`.
- **Critérios de aceite**:
  - [ ] IPVA com original 1500.00 e atualizado 1800.00 gera boleto de 1800.00.
  - [ ] Webhook traz `external_reference` quando a cobrança o enviou.
  - [ ] Código segue os padrões do projeto.
- **Validação**: `pytest` em `mocks/` e `ruff check . && ruff format --check .`

### T-10 — Skill protocol-analysis
- **Agente**: SoftwareEngineer
- **Repositório**: mcp
- **Depende de**: —
- **Requisitos cobertos**: RN-7, RF-10, RNF-2
- **Arquivos**: modificar `.github/skills/protocol-analysis/SKILL.md`
- **Descrição** (a skill continua em inglês; o relatório, em PT-BR):
  - Correlação: partir do protocolo ou do `trace_id` (um leva ao outro por `search.protocols`); incluir as linhas dos `request_trace_id` e `origin_trace_id` encontrados; manter a busca antiga para protocolos anteriores à FEAT-002. Atualizar "How to read the ids" e a tabela de estágios (`request_received`).
  - Linha do tempo: colunas `# | Horário (UTC) | Serviço | O que aconteceu | Explicação de negócio`. A última usa 1 ou 2 frases simples, sem termos como trace, evento, fila, outbox, consumidor ou código HTTP. Diz o que o passo significa para o cliente, qual passo o causou, qual vem depois e qual parte do sistema age (em palavras comuns).
  - Números: dinheiro como `R\$ 1.234,56` (com `\` antes do `$`, fora de código); horário sempre `HH:MM:SS.mmm`; duração com vírgula e unidade (`0,8 s`, `1 min 30 s`); sem intervalos abreviados nem `~`; ids sempre em código.
  - Seção 8: item com `bill_amount` diferente de `updated_amount` é anomalia; incluir na tabela de diagnósticos.
- **Design**: sem padrão; documento.
- **Critérios de aceite**:
  - [ ] Template e regras cobrem os 4 pontos acima.
  - [ ] A skill continua somente leitura e sem expor dados sensíveis.
- **Validação**: revisão do texto; não há teste.

### T-11 — Documentação geral
- **Agente**: SoftwareEngineer
- **Repositório**: mcp
- **Depende de**: T-03 a T-10
- **Requisitos cobertos**: RF-11
- **Arquivos**: modificar `AGENTS.md` e `README.md`
- **Descrição**: atualizar `trace_id` de ponta a ponta (papel do `trace_id` para desenvolvedores e do protocolo para o usuário, como achar um pelo outro, `X-Protocol-Id`, `request_trace_id`), contrato de `bills.requested`, `external_reference` e a regra do boleto.
- **Design**: sem padrão; documento.
- **Critérios de aceite**:
  - [ ] Os textos batem com o código implementado.
  - [ ] Segue `documentation.instructions.md` quando aplicável.
- **Validação**: revisão do texto.

## 12. Plano de Execução

| Onda | TODOs | Paralelizável | Observação |
| --- | --- | --- | --- |
| 1 | T-01, T-02, T-09, T-10 | sim | T-01 e T-02 editam arquivos diferentes |
| 2 | T-03, T-04, T-05, T-06, T-07, T-08 | sim | fila de banco: T-04, depois T-05, depois T-06 |
| 3 | T-11 | — | |

## 13. Validação

- **Lint / build**: `ruff check .` e `ruff format --check .` em cada repositório alterado.
- **Revisão de código**: `FEAT-002_rastreio-unico-e-boleto-atualizado.review.plan.md` (skill `code-review-planner`).
- **Testes backend**: `FEAT-002_rastreio-unico-e-boleto-atualizado.test.plan.md` (skill `test-planner`), suítes com banco em fila.
- **Testes E2E**: não se aplica (frontend sem mudança).
- **QA local**: `FEAT-002_rastreio-unico-e-boleto-atualizado.qa.plan.md` (skill `qa-planner`): jornada PIX completa, cartão, cache, busca reaproveitada e boleto com valor diferente.
- **Pós-deploy**: procurar `bill_amount_mismatch` e mensagens em DLQ.

## 14. Definition of Done

- [x] Todos os TODOs concluídos.
- [x] Planos de revisão, testes e QA concluídos, sem pendências.
- [x] Todos os RN/RF/RNF atendidos.
- [x] Testes novos e existentes passando; lint sem erros.
- [x] Código segue as boas práticas e o design da seção 9.
- [x] Documentação atualizada.
- [x] Num protocolo novo, o `trace_id` mostra a jornada inteira, e com ele se chega ao protocolo (e o contrário).
- [x] Boletos liquidados somam o total atualizado.

## 15. Rastreabilidade

| Requisito | TODOs |
| --- | --- |
| RN-1 | T-01, T-05, T-07, T-08 |
| RN-2 | T-01, T-03, T-04, T-05, T-07 |
| RN-3 | T-03 |
| RN-4 | T-01, T-03, T-05, T-07 |
| RN-5 | T-02, T-06, T-08, T-09 |
| RN-6 | T-06 |
| RN-7 | T-10 |
| RN-8 | T-04 |
| RF-1 | T-01 |
| RF-2 | T-01, T-08 |
| RF-3, RF-4 | T-03 |
| RF-5 | T-04 |
| RF-6 | T-05 |
| RF-7 | T-07, T-09 |
| RF-8 | T-02, T-06, T-08, T-09 |
| RF-9 | T-06 |
| RF-10 | T-10 |
| RF-11 | T-03 a T-09, T-11 |
| RNF-1 | T-01, T-03, T-07 |
| RNF-2 | T-03, T-06, T-10 |
| RNF-3 | T-01, T-04 |
| RNF-4 | T-01 |
| RNF-5 | T-07, T-09 |
| RNF-6 | T-01, T-03, T-04, T-05, T-07, T-08 |
