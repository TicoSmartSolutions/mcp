---
name: FEAT-002 — Revisão de código
overview: Revisão da feature em 7 repositórios; 1 achado de segurança (Medium) e 1 de qualidade (Low)
status: done
todos:
  - id: R-01
    content: Enviar X-Protocol-Id só para as APIs internas
    agent: SoftwareEngineer
    repo: vehicle-debts-common, api-gateway, payments-api, fetch-strategies
    category: Segurança
    severity: Medium
    depends_on: []
    status: done
  - id: R-02
    content: Não gerar request_trace_id fantasma nos jobs do debts-search-api
    agent: SoftwareEngineer
    repo: debts-search-api
    category: Qualidade
    severity: Low
    depends_on: []
    status: done
---

# Revisão de Código — FEAT-002 Rastreio único e boleto atualizado

## 1. Escopo revisado
Modo feature. Alterações não commitadas (branch `main`) de `vehicle-debts-common`, `api-gateway`,
`debts-search-api`, `payments-api`, `payment-strategies`, `fetch-strategies` e
`infrastructure/mocks`. Referência: [FEAT-002](FEAT-002_rastreio-unico-e-boleto-atualizado.plan.md).

Conferido sem achados: assinatura do webhook antes de ler `external_reference`; borda pública
ignora `X-Protocol-Id` e `traceparent`; impressão digital de idempotência conferida antes de entrar
na jornada; `routing_key` da outbox é sempre o protocolo; comparação do valor do boleto com
`Decimal`, sem gravar o código de barras de um boleto rejeitado.

## 2. Resumo
| Categoria | Critical | High | Medium | Low |
| --- | --- | --- | --- | --- |
| Segurança | 0 | 0 | 1 | 0 |
| Qualidade | 0 | 0 | 0 | 1 |

## 3. TODOs
### R-01 — Enviar X-Protocol-Id só para as APIs internas
- **Agente** / **Repositório** / **Categoria** / **Severidade**: SoftwareEngineer / vehicle-debts-common, api-gateway, payments-api, fetch-strategies / Segurança / Medium
- **Local**: `vehicle-debts-common/src/vehicle_debts_common/http.py` (`inject_traceparent`, `build_http_client`)
- **Problema e impacto**: o hook acrescenta `X-Protocol-Id` em toda chamada de qualquer cliente de
  `build_http_client`, inclusive os de parceiros externos (`providers_http` do fetch-strategies e os
  clientes de `partners_url` do payment-strategies). **Cenário de exploração**: não há login, e o
  protocolo dá acesso à placa e aos débitos em `GET /api/v1/consultas/{protocolo}`; um parceiro (ou
  o log dele) passa a ter essa chave. RF-2 pede a propagação só entre os nossos serviços. O
  `external_reference` enviado ao gateway de pagamento é decisão aprovada e continua como está.
- **Correção sugerida**: propagação explícita, desligada por padrão: parâmetro
  `propagate_protocol: bool = False` em `build_http_client` (hook só envia o protocolo quando
  ligado), ligado apenas nos clientes de API interna (`api-gateway`, `DebtsSearchClient` e
  `CheckoutClient` do payments-api, cliente do orquestrador no fetch-strategies). O `traceparent`
  continua indo em todas.
- **Critérios de aceite**:
  - [ ] Cliente sem a opção não envia `X-Protocol-Id`, mesmo com protocolo no contexto.
  - [ ] Os quatro clientes internos continuam enviando.
  - [ ] Teste de regressão prova que a chamada ao parceiro sai sem `X-Protocol-Id`.
  - [ ] `AGENTS.md`/`README.md` e docstrings que descrevem a propagação atualizados.
- **Validação**: `pytest` em vehicle-debts-common, api-gateway, fetch-strategies, payment-strategies
  e payments-api (banco); `ruff check` e `ruff format --check`.

### R-02 — Não gerar request_trace_id fantasma nos jobs do debts-search-api
- **Agente** / **Repositório** / **Categoria** / **Severidade**: SoftwareEngineer / debts-search-api / Qualidade / Low
- **Local**: `debts-search-api/app/services/journey.py` (`journey_scope`)
- **Problema e impacto**: sem trace em curso (varredura do notificador), o bloco abre um trace
  aleatório e logo troca pelo da jornada. As linhas saem com um `request_trace_id` que não existe em
  nenhuma outra linha, o que confunde a investigação. A biblioteca evita isso de propósito
  (`_open_detached_scope`).
- **Correção sugerida**: sem trace em curso e com `journey.trace_id`, abrir o escopo já no trace da
  jornada. Com trace em curso, manter o comportamento atual.
- **Critérios de aceite**:
  - [ ] Linhas de log do job de fundo trazem o `trace_id` da jornada e não trazem `request_trace_id`.
  - [ ] Teste de regressão do caso acima.
- **Validação**: `pytest` em debts-search-api; `ruff check` e `ruff format --check`.

## 4. Plano de execução
| Onda | TODOs | Observação |
| --- | --- | --- |
| 1 | R-01, R-02 | Arquivos diferentes, em paralelo. Só R-01 usa banco de teste. |

## 5. Ações manuais
Reconstruir os contêineres para levar a biblioteca nova, sem mensagens de boleto em andamento
(`bills.requested` passou a exigir `updated_amount`).
