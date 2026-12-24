---
name: Primeira entrega — Plano de testes backend
overview: 7 repositórios Python, 9 TODOs, meta de 100% de linha e branch do código de produção
status: done
todos:
  - id: TT-01
    content: Biblioteca vehicle-debts-common
    agent: TestEngineer
    repo: vehicle-debts-common
    status: completed
  - id: TT-02
    content: Gateway de API
    agent: TestEngineer
    repo: api-gateway
    status: completed
  - id: TT-03
    content: Consulta de débitos
    agent: TestEngineer
    repo: debts-search-api
    status: completed
  - id: TT-04
    content: Busca nos provedores
    agent: TestEngineer
    repo: fetch-strategies
    status: completed
  - id: TT-05
    content: Orquestrador de fetchers
    agent: TestEngineer
    repo: fetcher-orchestrator-api
    status: completed
  - id: TT-06
    content: Checkout, antifraude, gateways e webhooks
    agent: TestEngineer
    repo: payment-strategies
    status: completed
  - id: TT-07
    content: Liquidação e worker
    agent: TestEngineer
    repo: payment-strategies
    status: completed
  - id: TT-08
    content: Pagamentos - simulação, pedido e cobrança
    agent: TestEngineer
    repo: payments-api
    status: completed
  - id: TT-09
    content: Pagamentos - liquidação, consumidores e comandos
    agent: TestEngineer
    repo: payments-api
    status: completed
---

# Plano de Testes — Primeira entrega

Plano de referência: [primeira-entrega.plan.md](primeira-entrega.plan.md) e [primeira-entrega.review.plan.md](primeira-entrega.review.plan.md).

## 1. Escopo

Todo o código de produção dos repositórios Python (é tudo novo). Meta: **100% de linha e branch**. Os dublês de `infrastructure/mocks` ficam fora: são ferramentas de teste local e são exercitados pela QA.

## 2. Estratégia

- pytest + pytest-asyncio + pytest-cov (acrescentar `pytest-cov` ao extra `dev` onde faltar; `--cov-branch`).
- Sem rede: parceiros e outras APIs com `respx` / `httpx.MockTransport`; fila com o `MessageBus`/`Scheduler` em memória; Redis com `fakeredis`; banco com `aiosqlite`.
- **Exceção:** `payments-api` usa o PostgreSQL local da stack (banco separado `payments_test`), porque a regra RN-12 depende de índice único parcial. TT-08 e TT-09 vão em **fila** (um por vez).
- Data de referência fixa 2024-05-10 nos testes de cálculo (aceitação do task.pdf: IPVA 1500,00 → 1800,00; MULTA 300,50 → 555,93; TOTAL 2355,93; PIX 2238,13; SOMENTE_IPVA em 6x de 347,91).
- Um arquivo de teste por módulo em `tests/`, padrão AAA, docstring em português simples. Os casos abaixo são o mínimo: acrescentar o que faltar para a meta de cobertura.
- Agrupamento: um TODO por área (e não por arquivo), para reaproveitar fixtures.

## 3. TODOs

### TT-01 — `vehicle-debts-common/tests/`
- **Código sob teste**: `src/vehicle_debts_common/**`
- **Casos**:
  - **TC-01** — A placa digitada com hífen e minúsculas é aceita, a inválida é recusada e nos registros ela aparece mascarada. (RN-1, RNF-4)
  - **TC-02** — Valores em dinheiro são arredondados em 2 casas, meio para cima, e nunca passam por `float`. (RN-6)
  - **TC-03** — A mensagem gravada junto com a mudança é publicada uma vez; falha na publicação é repetida; mensagem repetida no consumo é ignorada (outbox/inbox). (RNF-6)
  - **TC-04** — Parceiro que falha várias vezes abre o circuito; depois do tempo ele é testado de novo; timeout e log são aplicados. (RNF-7)
  - **TC-05** — Mensagem com falha volta para a fila e, passado o limite, vai para a DLQ; mensagem agendada só chega na hora (adapters em memória e RabbitMQ com `aio-pika` simulado). (RNF-6, RNF-9)
  - **TC-06** — Um dado com caractere NUL vindo do parceiro é gravado sem ele. (regressão R-03)
  - **TC-07** — Um erro de banco vai para o log sem a placa nem o conteúdo, só com o tipo e o código SQLSTATE. (regressão R-03, RNF-4)
  - **TC-08** — A configuração do banco substitui o padrão do código e um valor ausente ou inválido volta para o padrão. (RN-10)
  - **TC-09** — O `trace_id` segue no cabeçalho HTTP e nas mensagens. (RNF-5)

### TT-02 — `api-gateway/tests/`
- **Código sob teste**: `app/**`
- **Casos**:
  - **TC-10** — Quem consulta uma placa recebe débitos, resumo e opções de pagamento numa resposta só, com os números exatamente como a API dona escreveu. (RF-1)
  - **TC-11** — Consulta ainda em andamento devolve só o protocolo, e a simulação não é chamada. (RF-1, RF-2)
  - **TC-12** — Se a simulação falhar, a consulta responde mesmo assim, sem as opções. (RF-1)
  - **TC-13** — Pedido inválido (campo faltando, corpo maior que 16 KB, tipo errado, sem `Idempotency-Key`) é recusado com 400. (RF-19, RNF-1)
  - **TC-14** — Cabeçalho com caractere não ASCII dá 400 e não abre o circuito. (regressão R-01)
  - **TC-15** — Só falha de rede e timeout contam para o circuito; resposta HTTP de erro não conta. (regressão R-01)
  - **TC-16** — Quem passa do limite por IP recebe 429 com `Retry-After`; `X-Forwarded-For` é ignorado; com o Redis fora, o pedido passa. (RNF-3)
  - **TC-17** — `/internal/*` e rotas desconhecidas dão 404; CORS só aceita a origem do frontend. (RNF-1)
  - **TC-18** — API fora dá 502, lenta dá 504, corpo fora do padrão vira erro padrão; `trace_id` sempre presente. (RF-19)
  - **TC-19** — Webhook é repassado byte a byte com assinatura e horário; `Cookie` e `Authorization` não são repassados. (RF-19)

### TT-03 — `debts-search-api/tests/`
- **Código sob teste**: `app/**`
- **Casos**:
  - **TC-20** — Os valores de aceitação do PDF saem exatos (IPVA com teto de 20%, multa sem teto, vencimento futuro sem juros). (RN-3 a RN-6, RF-4)
  - **TC-21** — A placa consultada pela primeira vez cria o protocolo e pede a busca. (RF-3)
  - **TC-22** — Uma segunda pessoa consultando a mesma placa reaproveita a busca em andamento ou o cache. (RF-3)
  - **TC-23** — A resposta chega durante a espera (200) ou o cliente recebe o protocolo (202). (RF-3)
  - **TC-24** — A resposta dos provedores é gravada sem juros e entregue a todos que esperavam; mensagem repetida não duplica. (RF-5, RNF-6)
  - **TC-25** — Busca que falhou ou venceu vira erro e libera uma nova. (RF-3)
  - **TC-26** — Duas consultas ao mesmo tempo sobre uma busca vencida ou com erro não ficam presas a ela. (regressão R-05)
  - **TC-27** — Protocolo inexistente dá 404; a rota interna informa fetcher, família e data. (RF-2, RF-6)

### TT-04 — `fetch-strategies/tests/`
- **Código sob teste**: `worker.py`, `core/**`, `providers/**`
- **Casos**:
  - **TC-28** — Respostas JSON do provedor A e XML do provedor B viram a mesma lista de débitos. (RF-9, RN-2)
  - **TC-29** — XML malicioso (entidades/DTD) é recusado. (segurança)
  - **TC-30** — Provedor lento ou fora é tentado de novo e depois trocado por outro; sem opção, a busca termina em erro. (RF-9, RN-20)
  - **TC-31** — O limite por parceiro nunca passa da cota em 60 segundos. (regressão R-04)
  - **TC-32** — O boleto é pedido na mesma família, com reconsulta sem cache; valor mudado ou débito pago é informado. (RF-10, RN-17)
  - **TC-33** — Resultado e desfecho do fetcher são publicados; mensagem repetida não repete o efeito. (RNF-6)

### TT-05 — `fetcher-orchestrator-api/tests/`
- **Código sob teste**: `app/**`
- **Casos**:
  - **TC-34** — O fetcher escolhido respeita categoria, família, já tentados, prioridade e peso; sem candidato, 204. (RF-7, RN-20)
  - **TC-35** — Muitas falhas tiram o fetcher de uso; depois do tempo ele volta em teste e um sucesso o reabilita. (RF-8)
  - **TC-36** — Pedido inválido é recusado e resultado repetido não conta duas vezes. (RF-8, RNF-6)
  - **TC-37** — O estado do circuito sobrevive à sincronização entre pods e reinícios. (RF-8)

### TT-06 — `payment-strategies/tests/checkout/`
- **Código sob teste**: `apps/checkout/**`, `antifraud/**`, `gateways/**`, `core/**` (conftest só dentro da pasta)
- **Casos**:
  - **TC-38** — Antifraude aprova, pede revisão (segunda opinião) ou recusa; duas revisões recusam. (RN-18)
  - **TC-39** — Gateway fora: PIX tenta o próximo; cartão devolve o próximo para tokenizar; cartão recusado não tenta outro. (RN-19, RF-15)
  - **TC-40** — Resposta 200 ilegível ou timeout não troca de gateway nem cobra de novo. (regressão R-02)
  - **TC-41** — No reenvio, a cobrança já existente é recuperada; consulta sem resposta vira resultado incerto. (regressão R-02)
  - **TC-42** — A consulta de cobrança nunca cobra e informa aprovada, recusada, PIX pendente, não encontrada ou incerta; parâmetros inválidos dão 422. (R-02)
  - **TC-43** — Webhook com assinatura certa publica o evento; assinatura errada, velha ou gateway desconhecido é recusado. (RF-16, RNF-2)
  - **TC-44** — O gateway de cartão da rota é informado, com exclusão dos já tentados. (RF-12)

### TT-07 — `payment-strategies/tests/settlement/`
- **Código sob teste**: `settlement/**`, `apps/settlement_worker/**` (conftest só dentro da pasta)
- **Casos**:
  - **TC-45** — Boleto válido é pago no banco escolhido, uma única vez. (RF-18)
  - **TC-46** — Banco fechado reagenda; banco com falha certa vai para o plano B. (RF-18, RN-16)
  - **TC-47** — Banco que não responde é consultado pela chave e nunca se paga no plano B com resultado incerto. (regressão R-02)
  - **TC-48** — Boleto vencido, com valor diferente ou já pago vai para `MANUAL` com motivo. (RN-16, RN-17)
  - **TC-49** — Mensagem repetida não paga duas vezes e o resultado é publicado. (RNF-6)

### TT-08 — `payments-api/tests/` (simulação, pedido e cobrança)
- **Código sob teste**: `app/{routes,domain,clients}/**`, serviços de simulação, pedido, cobrança, idempotência, confirmação, expiração e reconciliação, consumidores `payment_status`, `order_expiry`, `attempt_reconcile`
- **Casos**:
  - **TC-50** — A simulação traz as opções existentes, PIX com 5% e cartão de 1x a 12x com os números do PDF. (RF-11, RN-7 a RN-9)
  - **TC-51** — Criar pedido com consulta vencida ou em andamento é recusado; os valores são recalculados no servidor. (RN-11)
  - **TC-52** — O mesmo débito não entra em dois pedidos; recusado ou expirado libera. (RN-12)
  - **TC-53** — Repetir o envio com a mesma chave não cobra de novo; chave igual com corpo diferente é recusada. (RF-13)
  - **TC-54** — Cartão aprovado, recusado, gateway indisponível (novo gateway) e PIX pendente atualizam o pedido. (RN-13, RN-19)
  - **TC-55** — Pedido sem pagamento expira em 30 min; PIX pago depois de expirar não é ignorado e só os débitos em conflito ficam soltos. (RN-13, RN-12, regressão R-06)
  - **TC-56** — Cobrança sem resposta fica em confirmação, é consultada com intervalos até resolver, e o pedido não expira nesse meio tempo. (regressão R-06)
  - **TC-57** — No reenvio, um erro do checkout não marca a tentativa como não cobrada; pedido expirado nunca é cobrado. (regressão R-06)
  - **TC-58** — O cliente vê o status do pedido e dos itens, sem dados técnicos. (RF-14)
  - **TC-59** — Chargeback é registrado sem desfazer a liquidação. (RN-21)

### TT-09 — `payments-api/tests/` (liquidação)
- **Código sob teste**: `app/commands/**`, `app/consumers/{bills,settlement,item_retry,item_consumer}.py`, serviços de boleto, liquidação, progresso e retentativas, restante do app
- **Casos**:
  - **TC-60** — A liquidação só começa com pagamento confirmado, um item por vez. (RN-14, RN-15)
  - **TC-61** — Boleto recebido segue para o banco; valor mudado ou já pago vai para `MANUAL`. (RN-17, RF-17)
  - **TC-62** — Falha temporária reagenda até o máximo e então vai para `MANUAL`, sem perder o pagamento. (RN-16)
  - **TC-63** — Todos os itens liquidados fecham o pedido; com pendência manual, o pedido mostra a pendência. (RF-17)
  - **TC-64** — Mensagem repetida ou fora de ordem não muda o estado indevidamente. (RNF-6)

- **Validação (todos os TODOs)**: `pytest --cov=<pacotes do TODO> --cov-branch --cov-report=term-missing` e `ruff check . && ruff format --check .`

## 4. Rastreabilidade

| Requisito | Casos |
| --- | --- |
| RN-1 a RN-6 | TC-01, TC-02, TC-20 |
| RN-7 a RN-10 | TC-08, TC-50 |
| RN-11 a RN-13 | TC-51, TC-52, TC-55 |
| RN-14 a RN-17 | TC-32, TC-48, TC-60 a TC-63 |
| RN-18, RN-19 | TC-38, TC-39, TC-54 |
| RN-20, RN-21 | TC-30, TC-34, TC-59 |
| RF-1 a RF-6 | TC-10 a TC-12, TC-21 a TC-27 |
| RF-7 a RF-10 | TC-28, TC-32, TC-34, TC-35 |
| RF-11 a RF-19 | TC-43, TC-44, TC-45, TC-50, TC-53, TC-58, TC-18, TC-19 |
| RNF-1 a RNF-4 | TC-07, TC-13, TC-16, TC-17, TC-43 |
| RNF-5 a RNF-9 | TC-03 a TC-05, TC-09 |
| RNF-10 a RNF-12 | TC-08, TC-52 (RNF-12 é documental, validado na revisão) |
