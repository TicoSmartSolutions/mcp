---
name: FEAT-004 — Banco liquidante definido pelo fetcher da consulta
overview: Ajuste em vehicle-debts-common, fetch-strategies, debts-search-api, payments-api, payment-strategies, infrastructure e mcp para o fetcher que consultou decidir como o débito é liquidado (direto, sem boleto, ou boleto pago por um banco de preferência), com 7 TODOs.
status: draft
todos:
  - id: T-01
    content: Contratos do banco liquidante direto
    agent: SoftwareEngineer
    repo: vehicle-debts-common
    depends_on: []
    status: pending
  - id: T-02
    content: Mock de liquidação direta do Provedor A e cenários de teste
    agent: SoftwareEngineer
    repo: infrastructure
    depends_on: []
    status: pending
  - id: T-03
    content: Capacidade de liquidação direta no fetcher
    agent: SoftwareEngineer
    repo: fetch-strategies
    depends_on: [T-01]
    status: pending
  - id: T-04
    content: Guardar e entregar o banco liquidante da consulta
    agent: SoftwareEngineer
    repo: debts-search-api
    depends_on: [T-01]
    status: pending
  - id: T-05
    content: Item direto pula o boleto e vai para a liquidação
    agent: SoftwareEngineer
    repo: payments-api
    depends_on: [T-01]
    status: pending
  - id: T-06
    content: Roteamento pelo fetcher e Adapter do banco direto
    agent: SoftwareEngineer
    repo: payment-strategies
    depends_on: [T-01]
    status: pending
  - id: T-07
    content: Documentação geral e skill de análise
    agent: SoftwareEngineer
    repo: mcp
    depends_on: [T-02, T-03, T-04, T-05, T-06]
    status: pending
---

# Plano de Desenvolvimento — FEAT-004 Banco liquidante definido pelo fetcher da consulta

## 1. Objetivo

Hoje o banco liquidante é escolhido só pelo tipo do débito (`config/banks.yaml`) e todo débito passa por boleto. Na prática, quem decide é o fetcher que fez a consulta:

- Se o fetcher **consulta e liquida** (normalmente um banco: Banco do Brasil, Bradesco, Rendimento), ele é o banco liquidante e paga direto, **sem boleto**.
- Se o fetcher **só devolve boleto**, o sistema gera o boleto na mesma família e paga com um banco da nossa preferência.

Critérios de sucesso:

- Débito consultado no Provedor A fica `LIQUIDADO` com `bank = provider_a`, sem nenhum `bills.requested`.
- Débito consultado no Provedor B segue o fluxo atual (boleto e depois `bank-a`/`bank-b`).
- Com o Provedor A fechado, desligado ou sem saldo, o item fica `AGENDADO` e nunca é pago por boleto nem por outro banco.
- Nenhum item é pago duas vezes.

## 2. Contexto

| Item | Valor |
| --- | --- |
| Tipo | Ajuste de regra de negócio (liquidação) |
| Público impactado | Usuário final (status do item) e operação interna |
| Repositórios | vehicle-debts-common, infrastructure, fetch-strategies, debts-search-api, payments-api, payment-strategies, mcp |
| Feature flag | Não se aplica. O comportamento vem da capacidade declarada pelo fetcher |

## 3. Escopo

### Dentro do escopo

- Capacidade de liquidação direta declarada pela família do fetcher.
- Levar o banco liquidante direto da consulta até a liquidação (contratos, banco da consulta, cache, item do pedido).
- Item direto sem boleto na `payments-api`.
- Roteamento e Adapter do banco direto (Provedor A simulado) no `payment-strategies`.
- Rotas de liquidação direta no mock, variáveis e documentação.

### Fora do escopo

- Integrações reais com bancos (BB, Bradesco, Rendimento).
- Cair para o boleto quando o banco do fetcher não pode pagar (decisão do usuário).
- Mudar o `fetcher-orchestrator-api`, a ordem dos fetchers ou o `api-gateway`.
- Mudar telas: o item direto usa os status que o `frontend-web` já mostra.
- Liquidação por RENAVAM ou código de barras que já vem na consulta.

## 4. Regras de Negócio

| ID | Regra | Fonte |
| --- | --- | --- |
| RN-1 | Se o fetcher que fez a consulta também liquida, ele é o banco liquidante do débito e paga direto, sem boleto. | Pedido do usuário |
| RN-2 | Se o fetcher não liquida, o sistema gera o boleto na mesma família e paga com um banco de preferência: as rotas por tipo de débito do `config/banks.yaml`, com plano B. | Pedido do usuário e código existente |
| RN-3 | Item de liquidação direta **nunca** usa boleto nem outro banco. Se o banco do fetcher não pode pagar agora (fechado, sem saldo, desligado ou fora), reagenda e espera o mesmo banco. Esgotadas as tentativas, vai para `MANUAL`. | Usuário (resposta `wait_only`) |
| RN-4 | No ambiente simulado, o Provedor A consulta e liquida direto; o Provedor B devolve boleto. Vale para IPVA e MULTA. | Usuário (resposta `provider_a`) |
| RN-5 | O valor pago é sempre o valor atualizado do item (`updated_amount`). | Decisão 20 do `mcp/AGENTS.md` |
| RN-6 | O banco liquidante direto é fixado na consulta, junto de `fetcher` e `family`, e não muda nas tentativas seguintes. | Derivada de RN-1 e RN-3 |
| RN-7 | Item direto cujo banco não está configurado no `payment-strategies` vai para `MANUAL` (`settlement_bank_unknown`), nunca para o boleto. | Derivada de RN-3 |

## 5. Requisitos Funcionais

| ID | Requisito | Regras | Repositório |
| --- | --- | --- | --- |
| RF-1 | `FoundDebt` e `InternalDebt` ganham `settlement_bank` opcional. `SettlementRequestedData` leva **ou** `barcode` **ou** `direct_debt`. | RN-1, RN-2, RN-6 | vehicle-debts-common |
| RF-2 | A consulta marca cada débito com o `settlement_bank` da família, quando ela liquida. | RN-1, RN-4, RN-6 | fetch-strategies |
| RF-3 | `settlement_bank` é gravado, guardado no cache e entregue na rota interna. Não aparece na API pública. | RN-6 | debts-search-api |
| RF-4 | O item do pedido guarda `settlement_bank`. | RN-6 | payments-api |
| RF-5 | Item com `settlement_bank` vai de `PENDENTE` direto para `LIQUIDANDO` e publica `settlement.requested` com `direct_debt`, sem `bills.requested`. O reagendamento volta de `AGENDADO` para `LIQUIDANDO`. | RN-1, RN-3, RN-5 | payments-api |
| RF-6 | Item sem `settlement_bank` mantém o fluxo de boleto atual. | RN-2 | payments-api, payment-strategies |
| RF-7 | Pedido com `direct_debt` é roteado só para o banco direto, pelo Adapter do Provedor A, com a mesma cadeia de verificações e a chave `item_id`. | RN-1, RN-3, RN-7 | payment-strategies |
| RF-8 | O mock oferece status, pagamento e consulta por chave da liquidação direta do Provedor A, com falhas configuráveis. | RN-4 | infrastructure |
| RF-9 | Documentação e skill de análise descrevem os dois caminhos. | RN-1 a RN-7 | mcp e cada repositório |

## 6. Requisitos Não Funcionais

| ID | Categoria | Requisito |
| --- | --- | --- |
| RNF-1 | Integridade | Nunca pagar duas vezes: chave `item_id`, consulta por chave antes de pagar, `POST` enviado uma única vez, resultado incerto reagenda. Um item só tem um caminho (direto ou boleto). |
| RNF-2 | Segurança / LGPD | Placa mascarada em logs; corpo de pedido e de resposta do parceiro fora dos logs; `settlement_bank` não é exposto na API pública. |
| RNF-3 | Compatibilidade | Campos novos são opcionais. Consultas em cache, itens antigos e mensagens sem os campos seguem o fluxo de boleto. |
| RNF-4 | Manutenibilidade | Um novo fetcher que liquida exige só: capacidade na família, Adapter e registro no `payment-strategies` e uma linha no `banks.yaml`. Sem mudar `payments-api`, a cadeia ou o pagador. |
| RNF-5 | Resiliência | O banco direto tem seu próprio circuit breaker e timeout; o pagamento não tem retry. |
| RNF-6 | Observabilidade | Logs de liquidação com `trace_id`, `protocol_id` e `bank=provider_a`, como nos outros bancos. |

## 7. Dependências e Pré-requisitos

- **Ordem entre repositórios**: `vehicle-debts-common` primeiro. Em um deploy real, `payment-strategies` precisa subir antes da `payments-api` começar a publicar `direct_debt` (a versão antiga exige `barcode` e rejeitaria a mensagem). No ambiente local, tudo é reconstruído junto.
- **Serviços externos e secrets**: nenhum novo. O banco direto é o mock.
- **Infraestrutura**: variáveis `MOCK_PROVIDER_A_SETTLEMENT_RESULT` e `MOCK_PROVIDER_A_SETTLEMENT_REOPEN_SECONDS`.
- **Dados / migrações**: colunas novas em `debts` (`debts-search-api`) e `order_items` (`payments-api`). Não há migrations (`create_all` não altera tabela): é preciso recriar o banco local com `docker compose -f local/docker-compose.yml down -v`, o que **apaga os dados locais**. Pedir confirmação antes de rodar.
- **Outros planos**: o FEAT-003 (taxa de serviço, em `draft`) também altera `create_order.py`, o modelo da `payments-api` e a documentação. Implementar um de cada vez.
- **Decisões de negócio pendentes**: nenhuma bloqueante.

## 8. Decisões e Ambiguidades

| # | Categoria | Questão | Resolução recomendada | Status |
| --- | --- | --- | --- | --- |
| 1 | Negócio | O que fazer quando o banco do fetcher não pode pagar? | Reagendar e esperar o mesmo banco; `MANUAL` ao esgotar. Nunca boleto. | confirmada |
| 2 | Negócio | Qual provedor simulado liquida direto? | Provedor A. O B devolve boleto. | confirmada |
| 3 | Negócio | Quais são os "bancos de preferência" do boleto? | As rotas atuais do `banks.yaml` (IPVA: A e depois B; MULTA: o contrário). | aberta |
| 4 | Negócio | O Provedor A liquida IPVA e MULTA? | Sim, os dois. | aberta |
| 5 | Negócio | Por quanto tempo esperar o banco direto? | Reusar a política atual: 5 tentativas. Banco fechado espera até reabrir; desligado ou sem saldo tenta a cada 5 min (cerca de 20 min) e vai para `MANUAL`. | aberta |
| 6 | Desenho | Onde fica a capacidade? | Na família do fetcher (código), não em configuração. É uma característica do provedor. | aberta |
| 7 | Desenho | Como o fetcher aponta o banco? | Pelo identificador do Adapter; na primeira versão igual ao nome da família (`provider_a`). | aberta |
| 8 | Desenho | E o boleto do Provedor A? | A capacidade continua, para os itens criados antes desta mudança. | aberta |
| 9 | Demonstração | O Provedor A é o primeiro da fila | Por padrão, tudo passa a ser liquidado direto. O fluxo de boleto só aparece quando o A falha na consulta (`MOCK_PROVIDER_A_FAILURE=unavailable`). | aberta |
| 10 | Custos | O FEAT-003 estima custo de boleto para todo débito | Manter a estimativa; débito direto custa um pouco menos que o previsto. | aberta |
| 11 | Negócio | Valor diferente ou débito já pago na liquidação direta | O banco recusa em definitivo (422) e o item vai para `MANUAL`. O mock simula com `definitive_error`. | aberta |

## 9. Arquitetura e Fluxo

```mermaid
sequenceDiagram
    participant F as fetch-strategies
    participant D as debts-search-api
    participant P as payments-api
    participant L as payment-strategies
    participant A as Provedor A
    participant B as bank-a / bank-b

    F->>D: débitos (fetcher, family, settlement_bank?)
    D->>P: consulta interna com settlement_bank
    Note over P: pedido pago; um item por vez
    alt item com settlement_bank (liquidação direta)
        P->>L: settlement.requested (direct_debt)
        L->>A: status, consulta por chave, pagamento
        A-->>L: pago / fechado / recusado
    else item sem settlement_bank (boleto)
        P->>F: bills.requested
        F-->>P: bills.completed (código de barras)
        P->>L: settlement.requested (barcode)
        L->>B: banco da rota do tipo, com plano B
    end
    L-->>P: settlement.completed (liquidado, reagendar ou manual)
```

Estados do item:

```mermaid
stateDiagram-v2
    [*] --> PENDENTE
    PENDENTE --> GERANDO_BOLETO: boleto
    PENDENTE --> LIQUIDANDO: direto (novo)
    GERANDO_BOLETO --> PRONTO
    PRONTO --> LIQUIDANDO
    LIQUIDANDO --> LIQUIDADO
    LIQUIDANDO --> AGENDADO
    AGENDADO --> LIQUIDANDO: direto (novo)
    AGENDADO --> PRONTO: boleto
    LIQUIDANDO --> MANUAL
```

### Design de código

| Componente | Camada / Repositório | Responsabilidade | Padrão / Princípio | Justificativa | Referência existente |
| --- | --- | --- | --- | --- | --- |
| `DirectDebt` e `settlement_bank` | contratos / vehicle-debts-common | Levar o banco direto e os dados do débito | DTO | Campos opcionais mantêm a compatibilidade | `BillDebt`, `SettlementRequestedData` |
| `DirectSettlement` (Protocol) | porta / fetch-strategies | Declarar que a família liquida | Segregação de interfaces (capacidade) | Só quem liquida implementa; sem `if` por nome de provedor | `DebtQuery`, `BillIssuer` |
| `GenerateBillCommand` e `SettleItemCommand` | command / payments-api | Cada um diz se pode começar o item | Command | `OrderProgress` escolhe o primeiro comando executável, sem conhecer o caminho | `commands/base.py` (`ItemCommand`) |
| `ItemStateMachine` | domínio / payments-api | Permitir as transições do item direto | Matriz de transições | Regra muda conforme o status | `domain/item_state.py` |
| `FetcherBankRoutingStrategy` | routing / payment-strategies | Banco direto do pedido, senão rota por tipo | Strategy compondo a existente | O algoritmo de escolha varia; a rota configurada não muda | `ConfiguredRoutingStrategy` |
| `ProviderABank` | banks / payment-strategies | Traduzir o contrato do Provedor A | Adapter + Template Method + registro | Contrato externo diferente (rotas e corpo); reaproveita status, consulta e erros | `HttpSettlementBank`, `banks/registry.py` |
| Cadeia e `PlanBPayer` | settlement / payment-strategies | Verificar e pagar | **Sem mudança** | Com um único banco no plano, já reagendam sem plano B (RN-3) | `checks/links.py`, `routing/plan_b.py` |

**Ponto de extensão** (ex.: Banco do Brasil): a família `bb` implementa `DirectSettlement`; cria-se `BancoDoBrasilBank(HttpSettlementBank)` (ou outro `SettlementBank`), registra-se no `registry.py` e inclui-se `bb` em `direct_banks`.

## 10. Riscos

| Risco | Impacto | Mitigação |
| --- | --- | --- |
| Item pago nos dois caminhos | Pagamento em dobro | Caminho fixado no item (RN-6); `GenerateBillCommand` recusa item direto; rota direta nunca inclui outro banco |
| `payment-strategies` antigo recebe `direct_debt` | Mensagem vai para DLQ | Ordem de deploy da seção 7 |
| Um item esperando o banco direto segura a fila do pedido | Outros débitos atrasam | Comportamento já existente (decisão 15), aceito em RN-3 |
| Banco local antigo sem as colunas | Serviços falham | `down -v` com confirmação; documentado |
| Cenários de boleto deixam de acontecer por padrão | Demonstração confusa | Atualizar a seção 9 do README do `infrastructure` (T-02) |

## 11. TODOs

| ID | Título | Agente | Repositório | Depende de | Onda | Requisitos |
| --- | --- | --- | --- | --- | --- | --- |
| T-01 | Contratos do banco liquidante direto | SoftwareEngineer | vehicle-debts-common | — | 1 | RF-1, RNF-3 |
| T-02 | Mock de liquidação direta e cenários | SoftwareEngineer | infrastructure | — | 1 | RF-8, RN-4 |
| T-03 | Capacidade de liquidação direta no fetcher | SoftwareEngineer | fetch-strategies | T-01 | 2 | RF-2, RN-1, RN-4, RN-6 |
| T-04 | Guardar e entregar o banco da consulta | SoftwareEngineer | debts-search-api | T-01 | 2 | RF-3, RN-6, RNF-2, RNF-3 |
| T-05 | Item direto sem boleto | SoftwareEngineer | payments-api | T-01 | 2 | RF-4, RF-5, RF-6, RN-1, RN-3, RN-5, RNF-1 |
| T-06 | Roteamento pelo fetcher e Adapter direto | SoftwareEngineer | payment-strategies | T-01 | 2 | RF-6, RF-7, RN-2, RN-3, RN-7, RNF-1, RNF-4, RNF-5, RNF-6 |
| T-07 | Documentação geral e skill de análise | SoftwareEngineer | mcp | T-02 a T-06 | 3 | RF-9 |

### T-01 — Contratos do banco liquidante direto

- **Agente**: SoftwareEngineer
- **Repositório**: `vehicle-debts-common`
- **Depende de**: —
- **Requisitos cobertos**: RF-1, RN-1, RN-2, RN-6, RNF-3
- **Arquivos**: modificar `src/vehicle_debts_common/contracts/events.py`, `src/vehicle_debts_common/contracts/debts.py`, `README.md`
- **Descrição**:
  - `FoundDebt` e `InternalDebt`: `settlement_bank: Identifier | None = None` (banco que liquida direto; `None` significa boleto). Não incluir em schema público.
  - Novo `DirectDebt(ContractModel)`: `bank: Identifier`, `plate: Plate`, `original_amount: PositiveMoney`, `due_date: date`.
  - `SettlementRequestedData`: `barcode: Identifier | None = None` e `direct_debt: DirectDebt | None = None`. Um `model_validator` exige exatamente um dos dois. O `amount` continua sendo o valor a pagar e o tipo continua em `debt_type`.
- **Design**: só DTOs; sem padrão. Seguir `BillDebt` e os validadores existentes.
- **Critérios de aceite**:
  - [ ] Mensagens antigas (só `barcode`) e débitos sem `settlement_bank` continuam válidos.
  - [ ] Mensagem com os dois campos, ou sem nenhum, é rejeitada.
  - [ ] Código segue `code.instructions.md`, `quality.instructions.md` e o design definido (`design-patterns.instructions.md`).
- **Validação**: `.venv/bin/ruff check . && .venv/bin/ruff format --check . && .venv/bin/pytest`

### T-02 — Mock de liquidação direta do Provedor A e cenários

- **Agente**: SoftwareEngineer
- **Repositório**: `infrastructure`
- **Depende de**: —
- **Requisitos cobertos**: RF-8, RN-3, RN-4
- **Arquivos**: modificar `mocks/app/banks.py`, `mocks/app/main.py`, `local/docker-compose.yml`, `local/.env.example`, `mocks/README.md`, `README.md`, `AGENTS.md`; criar `mocks/app/provider_a_settlement.py`
- **Descrição**:
  - Rotas (prefixo `/provider-a/settlement`):
    - `GET /status` → `{open, next_open_at, active, has_balance}`.
    - `POST /payments`, com `Idempotency-Key` e corpo `{"plate", "debt": {"type", "original_amount", "due_date"}, "amount"}` → `{payment_id, status: "PAID", receipt, amount, paid_at}`.
    - `GET /payments/{chave}` → o mesmo corpo, ou `404 payment_not_found`.
  - Erros iguais aos dos bancos: `409 bank_closed | bank_disabled | insufficient_balance` e `422 payment_rejected`.
  - Variáveis `MOCK_PROVIDER_A_SETTLEMENT_RESULT` (`pay`, `out_of_hours`, `no_balance`, `disabled`, `definitive_error`; padrão `pay`) e `MOCK_PROVIDER_A_SETTLEMENT_REOPEN_SECONDS` (padrão 60), validadas na subida. `MOCK_PROVIDER_A_FAILURE` continua valendo só para consulta e boleto.
  - README, seção 9: explicar os dois caminhos e reescrever os cenários. Padrão: liquidação direta no Provedor A (incluir cenários de banco fechado, desligado, sem saldo e recusa). Boleto: exige `MOCK_PROVIDER_A_FAILURE=unavailable` antes da consulta, com placa sem cache; aí valem os cenários de `bank-a`/`bank-b` e de `MOCK_PROVIDER_B_BILL_RESULT`.
  - O `README.md` já tem uma alteração local não commitada do usuário: **preservar**.
- **Design**: reaproveitar o comportamento de banco de `banks.py` (estado, recusa e janela de fechamento), recebendo o prefixo das variáveis como parâmetro, sem copiar a lógica. Sem classe nova por falha.
- **Critérios de aceite**:
  - [ ] Mesma chave devolve o primeiro pagamento; recusa não é gravada.
  - [ ] `bank-a` e `bank-b` continuam iguais.
  - [ ] Variável inválida impede a subida.
  - [ ] Código segue `code.instructions.md`, `quality.instructions.md` e o design definido (`design-patterns.instructions.md`).
- **Validação**: em `mocks/`, `python3 -m venv .venv && .venv/bin/pip install -e '.[dev]'` e depois `.venv/bin/ruff check . && .venv/bin/ruff format --check . && .venv/bin/pytest`; na raiz do repositório, `docker compose -f local/docker-compose.yml config -q`

### T-03 — Capacidade de liquidação direta no fetcher

- **Agente**: SoftwareEngineer
- **Repositório**: `fetch-strategies`
- **Depende de**: T-01
- **Requisitos cobertos**: RF-2, RN-1, RN-4, RN-6
- **Arquivos**: modificar `core/contracts/providers.py`, `core/domain/outcome.py`, `core/domain/debt.py`, `core/workflow/fetch_workflow.py`, `worker.py`, `providers/provider_a/family.py`, `README.md`, `AGENTS.md`
- **Descrição**:
  - Novo `Protocol` `@runtime_checkable` `DirectSettlement` com a propriedade `settlement_bank: str`.
  - `ProviderAFamily` implementa e devolve `provider_a`. `ProviderBFamily` não muda.
  - `FetchOutcome` ganha `settlement_bank: str | None = None`, preenchido em `FetchWorkflow._succeeded` quando a família que respondeu implementa a capacidade.
  - `to_found_debt` recebe o `settlement_bank` e o coloca no `FoundDebt`; `worker.py` (`_to_completed`) repassa `outcome.settlement_bank`, como já faz com fetcher e família.
- **Design**: capacidade opcional (segregação de interfaces), no mesmo estilo de `DebtQuery` e `BillIssuer`; nada de `if` pelo nome do provedor. `Debt` e os adapters não mudam.
- **Critérios de aceite**:
  - [ ] Débitos do A saem com `settlement_bank="provider_a"`; do B, sem.
  - [ ] Fluxo de boleto do A e do B continua igual.
  - [ ] Código segue `code.instructions.md`, `quality.instructions.md` e o design definido (`design-patterns.instructions.md`).
- **Validação**: `.venv/bin/ruff check . && .venv/bin/ruff format --check . && .venv/bin/pytest`

### T-04 — Guardar e entregar o banco liquidante da consulta

- **Agente**: SoftwareEngineer
- **Repositório**: `debts-search-api`
- **Depende de**: T-01
- **Requisitos cobertos**: RF-3, RN-6, RNF-2, RNF-3
- **Arquivos**: modificar `app/domain/interest.py`, `app/models.py`, `app/repository.py`, `app/cache.py`, `app/services/complete_search.py`, `app/services/presenter.py`, `README.md`, `AGENTS.md`
- **Descrição**:
  - `Debt.settlement_bank: str | None = None` (último campo, com padrão).
  - Coluna `debts.settlement_bank` (nullable); gravar no `repository.py` e ler em `DebtRecord.to_domain`.
  - Copiar em `_to_debts`, em `CachedSearch.from_domain` e `to_domain_debts`, e em `_to_internal_debt`.
  - A resposta pública não muda. Documentar que o banco local precisa ser recriado.
- **Design**: sem padrão; é repassar um dado junto de `fetcher` e `family`.
- **Critérios de aceite**:
  - [ ] O campo chega à rota interna em consulta nova, em cache e no acompanhamento.
  - [ ] Entrada de cache antiga, sem o campo, continua válida.
  - [ ] Campo ausente da API pública.
  - [ ] Código segue `code.instructions.md`, `quality.instructions.md` e o design definido (`design-patterns.instructions.md`).
- **Validação**: `.venv/bin/ruff check . && .venv/bin/ruff format --check . && .venv/bin/pytest`

### T-05 — Item direto pula o boleto e vai para a liquidação

- **Agente**: SoftwareEngineer
- **Repositório**: `payments-api`
- **Depende de**: T-01
- **Requisitos cobertos**: RF-4, RF-5, RF-6, RN-1, RN-3, RN-5, RN-6, RNF-1, RNF-3
- **Arquivos**: modificar `app/models.py`, `app/services/create_order.py`, `app/services/order_progress.py`, `app/commands/generate_bill.py`, `app/commands/settle_item.py`, `app/domain/item_state.py`, `app/domain/reasons.py`, `app/wiring.py`, `tests/support/` (só ajuste da montagem), `README.md`, `AGENTS.md`
- **Descrição**:
  - `OrderItem.settlement_bank` (nullable); `_build_item` copia de `InternalDebt`. Não confundir com `bank` (quem pagou).
  - `GenerateBillCommand.is_runnable`: `False` quando há `settlement_bank`.
  - `SettleItemCommand`: item direto é executável em `PENDENTE` ou `AGENDADO` (etapa `SETTLEMENT`); publica `direct_debt` (banco, placa, valor original, vencimento) com `amount=updated_amount`, sem `barcode`; transição direta para `LIQUIDANDO`, sem passar por `PRONTO`. Item com boleto não muda.
  - Matriz: acrescentar `PENDENTE → LIQUIDANDO` e `AGENDADO → LIQUIDANDO`.
  - `OrderProgress` recebe os comandos de início (boleto e liquidação) e executa o primeiro em que `is_runnable` for verdadeiro; nenhum executável é erro explícito.
  - `reasons.py`: mensagem para o motivo `settlement_bank_unknown`.
  - `ItemRetries` e `SettlementResults` não mudam.
- **Design**: Command; cada comando responde se pode começar o item, sem `if` por provedor no `OrderProgress`. Reutilizar `ItemCommand`, o outbox e a matriz de transições.
- **Critérios de aceite**:
  - [ ] Item direto nunca publica `bills.requested`.
  - [ ] Tentativas reagendadas usam o mesmo `settlement_id` e o mesmo banco.
  - [ ] Fluxo de boleto e a fila de um item por vez continuam iguais, inclusive em pedido com itens dos dois tipos.
  - [ ] Código segue `code.instructions.md`, `quality.instructions.md` e o design definido (`design-patterns.instructions.md`).
- **Validação**: `.venv/bin/ruff check . && .venv/bin/ruff format --check . && .venv/bin/python -c "import app.main"`; `.venv/bin/pytest -q` (com `PAYMENTS_TEST_DATABASE_URL`, na fila de testes de banco)

### T-06 — Roteamento pelo fetcher e Adapter do banco direto

- **Agente**: SoftwareEngineer
- **Repositório**: `payment-strategies`
- **Depende de**: T-01
- **Requisitos cobertos**: RF-6, RF-7, RN-2, RN-3, RN-7, RNF-1, RNF-2, RNF-4, RNF-5, RNF-6
- **Arquivos**: modificar `settlement/routing/strategy.py`, `settlement/facade.py`, `settlement/config.py`, `settlement/contracts.py`, `settlement/banks/http_bank.py`, `settlement/banks/registry.py`, `config/banks.yaml`, `README.md`, `AGENTS.md`, `tests/settlement/` (só ajuste da assinatura); criar `settlement/banks/provider_a.py`
- **Descrição**:
  - `BankRoutingStrategy.plan(request)` recebe o pedido. `ConfiguredRoutingStrategy` usa `request.debt_type`. Nova `FetcherBankRoutingStrategy`: com `direct_debt`, plano só com o banco direto (vazio se desconhecido); senão delega à configurada.
  - Plano vazio → a facade responde `MANUAL` com `SettlementReason.UNKNOWN_BANK = "settlement_bank_unknown"` **antes** da cadeia (hoje a cadeia reagendaria como `bank_unavailable`).
  - `SettlementConfig.direct_banks: tuple[str, ...] = ()`, sem repetição e sem interseção com `banks`; rotas continuam só com `banks`. `banks.yaml`: `direct_banks: [provider_a]`. A facade cria um cliente (e circuit breaker) para cada banco das duas listas.
  - `HttpSettlementBank`: caminhos e corpo do pagamento viram pontos de extensão. `ProviderABank` (`bank_id="provider_a"`) usa as rotas e o corpo do T-02: `{"plate", "debt": {"type", "original_amount", "due_date"}, "amount"}`, dinheiro como texto.
  - Cadeia de verificações e `PlanBPayer` não mudam.
- **Design**: Strategy composta + Adapter com Template Method (herda status, consulta por chave e tradução de erros) + registro existente.
- **Critérios de aceite**:
  - [ ] Pedido direto nunca chama `bank-a`/`bank-b`; pedido com boleto nunca chama `provider_a`.
  - [ ] Fechado, desligado, sem saldo ou fora → `RESCHEDULE`; 422 → `MANUAL`; resultado incerto → `payment_outcome_uncertain`.
  - [ ] Nenhuma placa ou corpo em logs.
  - [ ] Código segue `code.instructions.md`, `quality.instructions.md` e o design definido (`design-patterns.instructions.md`).
- **Validação**: `.venv/bin/ruff check . && .venv/bin/ruff format --check . && .venv/bin/pytest tests/settlement`

### T-07 — Documentação geral e skill de análise

- **Agente**: SoftwareEngineer
- **Repositório**: `mcp`
- **Depende de**: T-02 a T-06
- **Requisitos cobertos**: RF-9
- **Arquivos**: modificar `AGENTS.md`, `README.md`, `.github/skills/protocol-analysis/SKILL.md`
- **Descrição**:
  - `AGENTS.md`: diagrama do fluxo de pagamento e liquidação, parágrafo "Liquidação de um item", linha de `settlement.requested` em filas e eventos, contratos, estados do item e uma decisão nova sobre o banco liquidante.
  - `README.md`: o item "Liquidação com plano B" passa a valer só para boleto; incluir a liquidação direta e ajustar "Exceções de liquidação" em melhorias futuras.
  - Skill: item direto não tem `bills.requested`, código de barras nem `bill_amount`; `settlement_bank` entra na consulta dos itens e o relatório mostra o caminho (direto ou boleto). Não marcar item direto como boleto perdido.
- **Design**: sem padrão; documentação em linguagem simples, conforme `documentation.instructions.md`.
- **Critérios de aceite**:
  - [ ] Os dois caminhos descritos do mesmo jeito em todos os documentos.
  - [ ] A consulta SQL da skill roda no banco novo.
- **Validação**: revisão dos links e do Mermaid

## 12. Plano de Execução

| Onda | TODOs | Paralelizável | Observação |
| --- | --- | --- | --- |
| 1 | T-01, T-02 | sim | T-02 não depende da biblioteca |
| 2 | T-03, T-04, T-05, T-06 | sim | Só o T-05 usa banco de testes (PostgreSQL) |
| 3 | T-07 | — | Documenta o que foi implementado |

## 13. Validação

- **Lint / build**: comandos de cada TODO; `docker compose -f local/docker-compose.yml build`.
- **Revisão de código**: `FEAT-004_liquidacao-pelo-fetcher.review.plan.md` (skill `code-review-planner`).
- **Testes backend**: `FEAT-004_liquidacao-pelo-fetcher.test.plan.md` (skill `test-planner`), suítes com banco em fila.
- **Testes E2E**: não se aplica (sem mudança no frontend).
- **QA local**: `FEAT-004_liquidacao-pelo-fetcher.qa.plan.md` (skill `qa-planner`): liquidação direta, direta com banco fechado, boleto pelo Provedor B e pedido até `LIQUIDADO`.
- **Pós-deploy**: acompanhar `settlement evaluated` por `bank` e itens `MANUAL` com `settlement_bank_unknown`.

## 14. Definition of Done

- [ ] Todos os TODOs concluídos.
- [ ] Planos de revisão, testes e QA concluídos, sem pendências.
- [ ] Todos os RN/RF/RNF atendidos.
- [ ] Testes novos e existentes passando; lint sem erros.
- [ ] Código segue `code.instructions.md`, `quality.instructions.md` e o design da seção 9.
- [ ] Banco local recriado e variáveis novas no `.env` local.
- [ ] Documentação atualizada.
- [ ] Débito do Provedor A liquidado sem boleto; débito do Provedor B liquidado por boleto.

## 15. Rastreabilidade

| Requisito | TODOs |
| --- | --- |
| RN-1 | T-01, T-03, T-05, T-06 |
| RN-2 | T-01, T-05, T-06 |
| RN-3 | T-02, T-05, T-06 |
| RN-4 | T-02, T-03 |
| RN-5 | T-05 |
| RN-6 | T-01, T-03, T-04, T-05 |
| RN-7 | T-06 |
| RF-1 | T-01 |
| RF-2 | T-03 |
| RF-3 | T-04 |
| RF-4, RF-5 | T-05 |
| RF-6 | T-05, T-06 |
| RF-7 | T-06 |
| RF-8 | T-02 |
| RF-9 | T-02 a T-07 |
| RNF-1 | T-05, T-06 |
| RNF-2 | T-04, T-06 |
| RNF-3 | T-01, T-04, T-05 |
| RNF-4, RNF-5, RNF-6 | T-06 |
