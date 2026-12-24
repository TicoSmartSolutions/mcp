---
name: Primeira entrega — Plataforma de débitos veiculares
overview: Nova feature em 9 repositórios existentes e 1 novo (vehicle-debts-common), com 28 TODOs para o SoftwareEngineer em 7 ondas.
status: done
todos:
  - id: T-01
    content: Base da biblioteca comum (dinheiro, relógio, placa, logs, trace, portas)
    agent: SoftwareEngineer
    repo: vehicle-debts-common
    depends_on: []
    status: done
  - id: T-02
    content: Ambiente base (RabbitMQ 4.4, PostgreSQL, Redis, filas e .env.example)
    agent: SoftwareEngineer
    repo: infrastructure
    depends_on: []
    status: done
  - id: T-03
    content: Mocks dos provedores A (JSON) e B (XML)
    agent: SoftwareEngineer
    repo: infrastructure
    depends_on: []
    status: done
  - id: T-04
    content: Base do frontend (Vite, cliente HTTP, rotas, polling)
    agent: SoftwareEngineer
    repo: frontend-web
    depends_on: []
    status: done
  - id: T-05
    content: Decorators de resiliência e cliente HTTP
    agent: SoftwareEngineer
    repo: vehicle-debts-common
    depends_on: [T-01]
    status: done
  - id: T-06
    content: Contratos entre serviços (eventos e DTOs)
    agent: SoftwareEngineer
    repo: vehicle-debts-common
    depends_on: [T-01]
    status: done
  - id: T-07
    content: Adapters de MessageBus e Scheduler (RabbitMQ e em memória)
    agent: SoftwareEngineer
    repo: vehicle-debts-common
    depends_on: [T-01]
    status: done
  - id: T-08
    content: Persistência (banco, outbox, inbox, configuração em memória)
    agent: SoftwareEngineer
    repo: vehicle-debts-common
    depends_on: [T-01]
    status: done
  - id: T-09
    content: Mocks de gateways, antifraude, bancos e tokenização
    agent: SoftwareEngineer
    repo: infrastructure
    depends_on: [T-03]
    status: done
  - id: T-10
    content: Telas de consulta, acompanhamento e simulação
    agent: SoftwareEngineer
    repo: frontend-web
    depends_on: [T-04]
    status: done
  - id: T-11
    content: Telas de pagamento e status do pedido
    agent: SoftwareEngineer
    repo: frontend-web
    depends_on: [T-04]
    status: done
  - id: T-12
    content: Orquestrador - base e seleção do fetcher
    agent: SoftwareEngineer
    repo: fetcher-orchestrator-api
    depends_on: [T-05, T-06, T-07, T-08]
    status: done
  - id: T-13
    content: Consulta - base, domínio de juros e persistência
    agent: SoftwareEngineer
    repo: debts-search-api
    depends_on: [T-05, T-06, T-07, T-08]
    status: done
  - id: T-14
    content: Pagamentos - base, modelos, estados e simulação
    agent: SoftwareEngineer
    repo: payments-api
    depends_on: [T-05, T-06, T-08]
    status: done
  - id: T-15
    content: payment-strategies - core e antifraude
    agent: SoftwareEngineer
    repo: payment-strategies
    depends_on: [T-05, T-06]
    status: done
  - id: T-16
    content: fetch-strategies - core (Template Method e resiliência)
    agent: SoftwareEngineer
    repo: fetch-strategies
    depends_on: [T-05, T-06]
    status: done
  - id: T-17
    content: api-gateway - base e cadeia de middlewares
    agent: SoftwareEngineer
    repo: api-gateway
    depends_on: [T-05, T-06]
    status: done
  - id: T-18
    content: Orquestrador - resultados, circuit breaker e pesos
    agent: SoftwareEngineer
    repo: fetcher-orchestrator-api
    depends_on: [T-12]
    status: done
  - id: T-19
    content: Consulta - casos de uso, API, cache e consumidor
    agent: SoftwareEngineer
    repo: debts-search-api
    depends_on: [T-13]
    status: done
  - id: T-20
    content: Pagamentos - pedido, checkout, PIX e expiração
    agent: SoftwareEngineer
    repo: payments-api
    depends_on: [T-14, T-07]
    status: done
  - id: T-21
    content: payment-strategies - gateways, checkout HTTP e webhooks
    agent: SoftwareEngineer
    repo: payment-strategies
    depends_on: [T-15, T-07]
    status: done
  - id: T-22
    content: payment-strategies - settlement-worker
    agent: SoftwareEngineer
    repo: payment-strategies
    depends_on: [T-15, T-07]
    status: done
  - id: T-23
    content: fetch-strategies - Adapters dos provedores e Factory
    agent: SoftwareEngineer
    repo: fetch-strategies
    depends_on: [T-16]
    status: done
  - id: T-24
    content: api-gateway - proxy e agregação da consulta
    agent: SoftwareEngineer
    repo: api-gateway
    depends_on: [T-17]
    status: done
  - id: T-25
    content: Pagamentos - boleto e liquidação por item
    agent: SoftwareEngineer
    repo: payments-api
    depends_on: [T-20]
    status: done
  - id: T-26
    content: fetch-strategies - worker de consulta e boleto
    agent: SoftwareEngineer
    repo: fetch-strategies
    depends_on: [T-23, T-07]
    status: done
  - id: T-27
    content: Docker Compose completo com todos os serviços
    agent: SoftwareEngineer
    repo: infrastructure
    depends_on: [T-02, T-09, T-10, T-11, T-18, T-19, T-21, T-22, T-24, T-25, T-26]
    status: done
  - id: T-28
    content: Atualizar documentação global
    agent: SoftwareEngineer
    repo: mcp
    depends_on: [T-27]
    status: done
---

# Plano de Desenvolvimento — Primeira entrega da plataforma de débitos veiculares

## 1. Objetivo

Hoje todos os repositórios de serviço têm só o `AGENTS.md`. O objetivo é implementar a primeira entrega descrita nos `AGENTS.md` e no `mcp/docs/task.pdf`: consultar débitos veiculares pela placa em vários provedores, calcular juros, simular PIX e cartão, pagar e liquidar, tudo local com Docker Compose.

Critérios de sucesso:

- `docker compose -f infrastructure/local/docker-compose.yml up --build` sobe tudo, sem passos extras além do `.env`.
- `{"placa": "ABC1234"}` com `REFERENCE_DATE=2024-05-10` devolve os números da seção 9.6.
- Com o Provedor A lento ou indisponível, a consulta responde pelo Provedor B.
- Um pedido pago por PIX ou cartão chega a `LIQUIDADO`, ou a `PENDENCIA_MANUAL` com o motivo.
- Uma mensagem repetida nunca cobra nem paga duas vezes.

## 2. Contexto

| Item | Valor |
| --- | --- |
| Tipo | Nova feature (projeto do zero) |
| Público impactado | Usuário final (site) e avaliadores do teste técnico |
| Repositórios | `vehicle-debts-common` (novo), `api-gateway`, `debts-search-api`, `payments-api`, `fetcher-orchestrator-api`, `fetch-strategies`, `payment-strategies`, `frontend-web`, `infrastructure`, `mcp` |
| Feature flag | Não se aplica |
| Stack | Python 3.13 (imagem `python:3.13-slim`), FastAPI, Pydantic v2, SQLAlchemy 2 async (asyncpg), aio-pika, redis-py, httpx, ruff, pytest; React + TypeScript + Vite; RabbitMQ 4.4, PostgreSQL, Redis |

## 3. Escopo

### Dentro do escopo

- Tudo que os `AGENTS.md` descrevem como primeira entrega: consulta, juros, cache, protocolo, fallback, simulação, pedido, antifraude, gateways, webhooks, boleto, liquidação, frontend, mocks e Docker Compose.
- Logs JSON com `trace_id` de ponta a ponta.

### Fora do escopo

- Tudo em "Melhorias futuras" do `mcp/README.md`: autenticação, PWA, tempo real e push, e-mail, escolha livre de débitos, backoffice, `vehicle-service-api`, pagamento combinado, regras por UF e outros tipos de débito, integrações reais, NoSQL, GCS, BigQuery, migrations, OpenTelemetry, métricas e alertas, Pub/Sub, Terraform, GKE, CI/CD e rate limit compartilhado dos fetchers.
- Testes automatizados: são planejados depois da implementação (skills `test-planner` e `e2e-test-planner`).
- i18n: o projeto não tem; textos da interface em PT-BR.

## 4. Regras de Negócio

| ID | Regra | Fonte |
| --- | --- | --- |
| RN-1 | A entrada é só a placa, no formato `AAA9999` ou `AAA9A99`. Normalizar para maiúsculas, sem hífen nem espaços. | task.pdf, mcp/AGENTS.md |
| RN-2 | Tipos de débito: `IPVA` e `MULTA`. | mcp/AGENTS.md |
| RN-3 | IPVA: 0,33% do valor original por dia de atraso, teto de 20% do original. | task.pdf |
| RN-4 | MULTA: 1% do valor original por dia de atraso, sem teto. | task.pdf |
| RN-5 | Dias de atraso são corridos até a data de referência (mínimo 0). Juros e resumo são calculados a cada resposta; banco e cache guardam só o débito sem juros. | debts-search-api/AGENTS.md |
| RN-6 | Dinheiro em decimal, 2 casas, meio para cima; arredonda só o resultado final. | mcp/AGENTS.md |
| RN-7 | Opções `TOTAL`, `SOMENTE_IPVA` e `SOMENTE_MULTAS`; uma opção só aparece se houver débito do tipo. A base é o valor atualizado. | payments-api/AGENTS.md |
| RN-8 | PIX: 5% de desconto sobre a base. | task.pdf |
| RN-9 | Cartão: `valor_parcela = base × 1,025^n / n`, inclusive em 1x. A simulação devolve todas as parcelas de 1 até o máximo (12). O valor cobrado é `valor_parcela × n`. | task.pdf, decisão 2 |
| RN-10 | Taxas, desconto, parcelas, TTL, validade e configuração dos fetchers vêm do PostgreSQL da API dona, com valor padrão no código (seção 9.5). | mcp/AGENTS.md |
| RN-11 | Só se cria pedido com consulta válida (30 min desde a resposta do provedor). Os valores são recalculados no servidor; o cliente nunca envia valores. | payments-api/AGENTS.md |
| RN-12 | O mesmo débito (placa, tipo, vencimento, valor original) não pode estar em dois pedidos ativos ou pagos. Pedidos `RECUSADO` e `EXPIRADO` liberam o débito. | decisão 3 |
| RN-13 | Pedido segue os estados da seção 9.4. Sem pagamento confirmado em 30 min, expira. PIX pago depois de expirar nunca é ignorado. | decisão 9 |
| RN-14 | Cada item segue os estados da liquidação; um item por vez em cada pedido. | payments-api/AGENTS.md |
| RN-15 | A liquidação só começa com o pagamento do cliente confirmado. | payments-api/AGENTS.md |
| RN-16 | Dinheiro pago nunca some: falha definitiva de liquidação deixa o item em `MANUAL`, com o motivo, sem desfazer o pagamento. | mcp/AGENTS.md |
| RN-17 | O boleto vem da mesma família de fetcher da consulta, com reconsulta sem cache. Débito que mudou de valor ou já foi pago vai para `MANUAL`. | fetch-strategies/AGENTS.md |
| RN-18 | Antifraude: motor principal; se pedir revisão, segunda opinião; se a segunda também pedir revisão, recusa. | payment-strategies/AGENTS.md |
| RN-19 | Falha técnica de gateway antes da autorização: PIX tenta o próximo; cartão devolve o próximo para tokenizar de novo. Cartão recusado não tenta outro. Timeout: consulta o status antes de cobrar de novo. | payment-strategies/AGENTS.md |
| RN-20 | Fetcher escolhido por categoria, família (boleto), já tentados, circuit breaker, prioridade e peso. Sem fetcher disponível, a consulta termina com erro. | fetcher-orchestrator-api/AGENTS.md |
| RN-21 | Chargeback é registrado no pedido e logado; não desfaz a liquidação. | payments-api/AGENTS.md |
| RN-22 | O número do cartão nunca passa pelos nossos serviços. | frontend-web/AGENTS.md |

## 5. Requisitos Funcionais

| ID | Requisito | Regras | Repositório |
| --- | --- | --- | --- |
| RF-1 | `POST /api/v1/consultas` devolve `protocolo`, `placa`, `debitos`, `resumo` e `pagamentos` (200), só `protocolo` se ainda em andamento (202) ou erro (400, 429, 502). | RN-1, RN-7 | api-gateway |
| RF-2 | `GET /api/v1/consultas/{protocolo}` acompanha a consulta com o mesmo formato; 404 se não existir. | — | api-gateway, debts-search-api |
| RF-3 | Protocolo por consulta, cache por placa, reaproveitamento da busca em andamento, long polling e publicação por outbox. | RN-10 | debts-search-api |
| RF-4 | Juros, dias de atraso e resumo por resposta. | RN-3 a RN-6 | debts-search-api |
| RF-5 | Gravar débitos normalizados (com fetcher e família) e respostas brutas; colocar no cache. | RN-5 | debts-search-api |
| RF-6 | Endpoint interno com débitos, fetcher, família e data da resposta do provedor. | RN-11, RN-17 | debts-search-api |
| RF-7 | Seleção de fetcher com timeout, rate limit e política de retry. | RN-20 | fetcher-orchestrator-api |
| RF-8 | Consumir `fetcher.results` e atualizar circuit breaker e pesos. | RN-20 | fetcher-orchestrator-api |
| RF-9 | Buscar débitos com retry, fallback e rate limit por pod; normalizar e publicar o resultado. | RN-2, RN-20 | fetch-strategies |
| RF-10 | Gerar boleto na mesma família, com reconsulta quente. | RN-17 | fetch-strategies |
| RF-11 | Simular as opções de pagamento de um protocolo. | RN-7 a RN-10 | payments-api |
| RF-12 | Informar o gateway de cartão antes da tokenização. | RN-19, RN-22 | payments-api, payment-strategies |
| RF-13 | Criar pedido e cobrar (com `Idempotency-Key`); nova tentativa no mesmo pedido. | RN-11, RN-12, RN-13 | payments-api |
| RF-14 | Status do pedido e de cada item. | RN-13, RN-14 | payments-api |
| RF-15 | Checkout: antifraude e cobrança no gateway. | RN-18, RN-19 | payment-strategies |
| RF-16 | Webhooks com assinatura conferida, publicando `payment.status_changed`. | RN-21 | payment-strategies |
| RF-17 | Orquestrar boleto e liquidação, com reagendamento e tentativas máximas. | RN-14 a RN-17 | payments-api |
| RF-18 | Liquidar item: verificações, escolha do banco com plano B, pagamento idempotente. | RN-16 | payment-strategies |
| RF-19 | Rotear para a API dona, encaminhar webhooks, validar e criar `trace_id`. | — | api-gateway |
| RF-20 | Telas de consulta, acompanhamento e simulação. | RN-1, RN-7 | frontend-web |
| RF-21 | Telas de pagamento (PIX e cartão tokenizado) e status do pedido. | RN-19, RN-22 | frontend-web |
| RF-22 | Parceiros simulados com falhas por variável de ambiente. | — | infrastructure |
| RF-23 | Um comando sobe todo o ambiente. | — | infrastructure |

## 6. Requisitos Não Funcionais

| ID | Categoria | Requisito |
| --- | --- | --- |
| RNF-1 | Segurança | Sem autenticação. Só `api-gateway`, frontend, tokenização simulada e a tela do RabbitMQ publicados, os três últimos e o gateway em `127.0.0.1`. Rotas `/internal/*` nunca roteadas pelo gateway. CORS só para a origem do frontend. IDs UUIDv4. Limite de 16 KB por corpo. Segredos só em `.env`. |
| RNF-2 | Segurança | Webhooks: HMAC-SHA256 do corpo bruto, comparação em tempo constante, janela de tempo de 5 min contra repetição. |
| RNF-3 | Segurança | Rate limit por IP no Redis (429 com `Retry-After`); não confiar em `X-Forwarded-For`; se o Redis cair, deixa passar e loga aviso. |
| RNF-4 | Privacidade | Placa mascarada nos logs (`ABC***4`); corpo de requisição, token e dados de cartão nunca logados. |
| RNF-5 | Observabilidade | Logs JSON com `trace_id`, `protocol_id`, `fetcher`, `gateway`, `bank`, `attempt`; `traceparent` em HTTP e nas mensagens; `trace_id` gravado no protocolo e no pedido; devolvido em `X-Trace-Id` e nos erros. |
| RNF-6 | Confiabilidade | Outbox na mesma transação; consumidores idempotentes; DLQ por fila; chave de idempotência em toda chamada externa. |
| RNF-7 | Resiliência | Timeout, retry, circuit breaker e log por Decorator em toda chamada externa. Timeout de quem chama sempre maior que o total de quem é chamado. |
| RNF-8 | Manutenibilidade | Novo provedor, gateway, banco, forma de pagamento, opção ou regra de juros = classe nova + registro, sem alterar as existentes. |
| RNF-9 | Portabilidade | Serviços dependem só das portas `MessageBus` e `Scheduler`; Adapter escolhido por `MESSAGE_BROKER`. |
| RNF-10 | Integridade | Um schema PostgreSQL por API (`search`, `payments`, `orchestrator`), `create_all` na subida, nenhuma leitura de schema de outra API, unicidade garantida por constraint. |
| RNF-11 | Desempenho | Cache Redis, configuração em memória, sem N+1, resultado de fetcher fora do caminho do cliente. |
| RNF-12 | Documentação | `AGENTS.md` sempre atualizado (o projeto será alterado ao vivo com IA). |

## 7. Dependências e Pré-requisitos

- **Ação manual antes da onda 1**: criar o repositório `TicoSmartSolutions/vehicle-debts-common`, cloná-lo em `vehicle-debts/vehicle-debts-common` e adicioná-lo ao workspace.
- **Ordem entre repositórios**: `vehicle-debts-common` → serviços → `infrastructure` (compose completo) → `mcp`.
- **Como a biblioteca é consumida**: localmente `pip install -e ../vehicle-debts-common`; no Docker, `additional_contexts: {common: ../../vehicle-debts-common}` no compose e `COPY --from=common` no Dockerfile. Sem registro de pacotes.
- **Serviços externos e secrets**: nenhum externo. No `.env`: `POSTGRES_PASSWORD`, `RABBITMQ_DEFAULT_PASS`, `WEBHOOK_SECRET_CARD_A`, `WEBHOOK_SECRET_CARD_B`, `WEBHOOK_SECRET_PIX_A`, `WEBHOOK_SECRET_PIX_B`.
- **Infraestrutura**: Docker e Docker Compose (instalados); Node 24 para o frontend local.
- **Dados**: sem migrations; mudar tabela exige recriar o volume do PostgreSQL.
- **Decisões de negócio pendentes**: nenhuma bloqueante. As decisões "aberta" da seção 8 valem como recomendadas quando o plano for aprovado.

## 8. Decisões e Ambiguidades

| # | Categoria | Questão | Resolução recomendada | Status |
| --- | --- | --- | --- | --- |
| 1 | Arquitetura | Onde fica o código comum? | Novo repositório `vehicle-debts-common`. | confirmada |
| 2 | Negócio | Quais parcelas a simulação devolve? | Todas, de 1x ao máximo. | confirmada |
| 3 | Negócio | Pagamento repetido do mesmo débito? | Bloquear por débito da placa (409). | confirmada |
| 4 | Ambiente | Data de referência local? | `REFERENCE_DATE` (`2024-05-10` no `.env.example`); vazia usa a data real em `America/Sao_Paulo`. Vale só para regra de negócio; TTL, expiração e agendamento usam o relógio real. | confirmada |
| 5 | Infra | O plugin `delayed message exchange`, previsto no `infrastructure/AGENTS.md`, foi arquivado e não carrega no RabbitMQ 4.3+. | RabbitMQ 4.4 com quorum queues e header `x-opt-delivery-time` (epoch em ms), sem plugin. Validado no T-02. | confirmada |
| 6 | Segurança | O frontend tokeniza direto no gateway, mas os mocks ficam só na rede interna. | Publicar em `127.0.0.1:8091` um app só de tokenização no container `mock-providers`; o resto segue interno na 8090. | aberta |
| 7 | Arquitetura | Há fallback e plano B, mas só um mock de cada parceiro. | Dois de cada: `card-a`/`card-b`, `pix-a`/`pix-b`, antifraude `primary`/`secondary`, `bank-a`/`bank-b`. | aberta |
| 8 | Negócio | A saída de exemplo do PDF não bate com a fórmula do cartão. | Vale a fórmula (seção 9.6). | confirmada |
| 9 | Negócio | Estados do pedido não estão definidos. | Seção 9.4. | aberta |
| 10 | Negócio | Vários valores padrão não estão definidos. | Seção 9.5. | aberta |
| 11 | API | Como indicar pendente e erro sem criar campos além do `protocolo`? | HTTP 202 (pendente) e 502 (erro dos provedores). | aberta |
| 12 | API | E se a consulta der certo e a simulação falhar? | 200 com `pagamentos: null`; o app tenta de novo pelo `GET`. | aberta |
| 13 | API | Dinheiro no JSON público. | Número com 2 casas (convertido só na borda); string nos eventos e chamadas internas. | aberta |
| 14 | Mocks | Que débitos o mock devolve para outras placas? | Qualquer placa válida recebe os débitos do PDF; `ZZZ0000` devolve lista vazia. | aberta |
| 15 | Negócio | Quando começa o próximo item do pedido? | Quando o atual fica `LIQUIDADO` ou `MANUAL`; `AGENDADO` segura a fila do pedido. | aberta |
| 16 | Código | `apps/settlement-worker` não é importável em Python. | Pasta `apps/settlement_worker`; o serviço do compose segue `settlement-worker`. | aberta |
| 17 | API | Criar pedido e pagar são uma ou duas chamadas? | Uma (`POST /api/v1/pedidos`), e `POST /api/v1/pedidos/{id}/pagamentos` só para nova tentativa. | aberta |

## 9. Arquitetura e Fluxo

A visão geral e os diagramas de sequência da consulta e do pagamento estão no `mcp/AGENTS.md` e continuam valendo. Abaixo estão só os contratos que os TODOs precisam seguir.

### 9.1 Portas e variáveis

| Serviço | Porta | Publicada | Variáveis principais |
| --- | --- | --- | --- |
| `api-gateway` | 8000 | `127.0.0.1` | `REDIS_URL`, `DEBTS_SEARCH_URL`, `PAYMENTS_URL`, `CHECKOUT_URL`, `FRONTEND_ORIGIN`, `RATE_LIMIT_PER_MINUTE`, `WEBHOOK_RATE_LIMIT_PER_MINUTE` |
| `debts-search-api` | 8001 | não | `DATABASE_URL`, `REDIS_URL`, `RABBITMQ_URL`, `MESSAGE_BROKER`, `REFERENCE_DATE` |
| `payments-api` | 8002 | não | `DATABASE_URL`, `RABBITMQ_URL`, `MESSAGE_BROKER`, `REFERENCE_DATE`, `DEBTS_SEARCH_URL`, `CHECKOUT_URL` |
| `fetcher-orchestrator-api` | 8003 | não | `DATABASE_URL`, `RABBITMQ_URL`, `MESSAGE_BROKER` |
| `checkout` | 8004 | não | `MOCK_PROVIDERS_URL`, `RABBITMQ_URL`, `MESSAGE_BROKER`, `WEBHOOK_SECRET_*` |
| `settlement-worker` | — | não | `MOCK_PROVIDERS_URL`, `RABBITMQ_URL`, `MESSAGE_BROKER` |
| `fetch-strategies` | — | não | `ORCHESTRATOR_URL`, `MOCK_PROVIDERS_URL`, `RABBITMQ_URL`, `MESSAGE_BROKER`, `FETCH_STRATEGIES_REPLICAS` |
| `mock-providers` | 8090 / 8091 | só 8091 | `MOCK_*`, `WEBHOOK_BASE_URL`, `WEBHOOK_SECRET_*`, `FRONTEND_ORIGIN` |
| `frontend-web` | 5173 | `127.0.0.1` | `VITE_API_URL`, `VITE_GATEWAY_SDK_URL` |

Toda API expõe `GET /health`.

### 9.2 Contratos HTTP

Erro padrão: `{"erro": {"codigo": "...", "mensagem": "..."}, "trace_id": "...", "protocolo": "..."}` (`protocolo` só quando houver).

**Públicos (via `api-gateway`)**

| Método e rota | Entrada | Saída | Destino |
| --- | --- | --- | --- |
| `POST /api/v1/consultas` | `{placa}` | 200 `{protocolo, placa, debitos, resumo, pagamentos}`; 202 `{protocolo}`; 400; 429; 502 | agregação |
| `GET /api/v1/consultas/{protocolo}` | — | idem; 404 | agregação |
| `GET /api/v1/consultas/{protocolo}/pagamentos` | — | 200 `{opcoes}`; 404; 409 se pendente ou vencida | `payments-api` |
| `GET /api/v1/pagamentos/gateway-cartao` | — | 200 `{gateway}` | `payments-api` |
| `POST /api/v1/pedidos` + `Idempotency-Key` | `{protocolo, opcao, pagamento}` | 201 `Pedido`; 409 (débito duplicado ou consulta vencida); 422 | `payments-api` |
| `POST /api/v1/pedidos/{id}/pagamentos` + `Idempotency-Key` | `pagamento` | 200 `Pedido`; 409 se o estado não permitir | `payments-api` |
| `GET /api/v1/pedidos/{id}` | — | 200 `Pedido`; 404 | `payments-api` |
| `POST /webhooks/{gateway}` | corpo do gateway, `X-Signature`, `X-Timestamp` | 200; 401 | `checkout` |

- `pagamento`: `{forma: "PIX"|"CARTAO_CREDITO", parcelas?, gateway?, token_cartao?}` (os três últimos obrigatórios no cartão).
- `Pedido`: `{pedido_id, protocolo, placa, opcao, status, valor_total, pagamento: {forma, parcelas?, valor_parcela?, pix_copia_e_cola?, expira_em?}, proximo_gateway?, motivo?, itens: [{tipo, valor, vencimento, status, motivo?}]}`.
- `opcoes[]`: `{tipo, valor_base, pix: {total_com_desconto}, cartao_credito: {parcelas: [{quantidade, valor_parcela}]}}`.
- `debitos[]` e `resumo`: exatamente os campos do `task.pdf`.

**Internos**

| Rota | Entrada | Saída |
| --- | --- | --- |
| `debts-search-api`: `POST /api/v1/consultas`, `GET /api/v1/consultas/{protocolo}` | igual ao público | sem `pagamentos` |
| `debts-search-api`: `GET /internal/v1/consultas/{protocolo}` | — | `{protocolo, placa, status, provider_responded_at, debts: [{type, original_amount, updated_amount, due_date, days_overdue, fetcher, family}]}` |
| `fetcher-orchestrator-api`: `POST /internal/v1/fetchers/selection` | `{category: "debt-search"\|"bills", family?, tried: []}` | 200 `{fetcher, family, timeout_ms, rate_limit_per_minute, retry: {max_attempts, backoff_base_ms, backoff_max_ms, jitter_ms}}`; 204 |
| `checkout`: `GET /internal/v1/gateways/cartao` | `?exclude=` | `{gateway}` |
| `checkout`: `POST /internal/v1/checkout` | `{order_id, protocol_id, attempt_id, amount, method, installments?, card_token?, gateway?, resend?}` (`attempt_id` é a chave de idempotência; `resend=true` no reenvio, quando a cobrança pode já existir) | `{status: APPROVED\|DECLINED\|PENDING_PIX\|GATEWAY_UNAVAILABLE, gateway, gateway_payment_id?, pix_code?, expires_at?, next_gateway?, reason?}` |

**Mocks**

| Rota | Observação |
| --- | --- |
| `GET /provider-a/debts/{placa}`; `POST /provider-a/bills` | JSON; formato do PDF |
| `GET /provider-b/debts/{placa}`; `POST /provider-b/bills` | XML; formato do PDF |
| `POST /card-gateway/{card-a\|card-b}/tokens` (porta 8091); `POST .../charges`; `GET .../charges/{chave}` | `Idempotency-Key` |
| `POST /pix-gateway/{pix-a\|pix-b}/charges`; `GET .../charges/{chave}` | chama o webhook depois de um atraso |
| `POST /antifraud/{primary\|secondary}/analyses` | `APPROVE`, `DENY`, `REVIEW` |
| `GET /banks/{bank-a\|bank-b}/status`; `POST /banks/{banco}/payments`; `GET /banks/{banco}/payments/{chave}` | `{open, next_open_at, active, has_balance}`; `Idempotency-Key` |

Variáveis: `MOCK_PROVIDER_{A,B}_FAILURE` (`none|slow|unavailable`), `_DELAY_MS`, `_BILL_RESULT` (`ok|amount_changed|already_paid`); `MOCK_CARD_{A,B}_RESULT` (`approve|decline|technical_failure|slow`), `MOCK_CARD_{A,B}_CHARGEBACK` (`true|false`); `MOCK_PIX_{A,B}_RESULT` (`confirm|never_confirm|technical_failure`), `_CONFIRM_DELAY_MS`; `MOCK_ANTIFRAUD_{PRIMARY,SECONDARY}_RESULT` (`approve|deny|review`); `MOCK_BANK_{A,B}_RESULT` (`pay|out_of_hours|no_balance|disabled|definitive_error`), `_REOPEN_SECONDS`.

### 9.3 Mensagens

Envelope: `{event_id, type, occurred_at, data}`; header `traceparent`; routing key = `protocol_id`. Dinheiro como string.

| Exchange | `data` |
| --- | --- |
| `debts.search.requested` | `search_id, protocol_id, plate` |
| `debts.search.completed` | `search_id, plate, status: SUCCESS\|FAILED, provider_responded_at, debts[{type, original_amount, due_date, fetcher, family}], raw_responses[{fetcher, attempt, status_code, content_type, body, received_at}]` |
| `fetcher.results` | `fetcher, category, success, error_type?: TIMEOUT\|UNAVAILABLE\|INVALID_RESPONSE, duration_ms, attempts, reference_id` |
| `bills.requested` | `request_id, order_id, item_id, protocol_id, plate, family, debt{type, original_amount, due_date}` |
| `bills.completed` | `request_id, item_id, status: ISSUED\|AMOUNT_CHANGED\|ALREADY_PAID\|FAILED, barcode?, amount?, fetcher?, raw_responses` |
| `settlement.requested` | `settlement_id, order_id, item_id, protocol_id, debt_type, amount, barcode, attempt` (`settlement_id` = `item_id`) |
| `settlement.completed` | `item_id, attempt, result: SETTLED\|RESCHEDULE\|MANUAL, bank?, receipt?, retry_at?, reason?` |
| `payment.status_changed` | `order_id, gateway, gateway_payment_id, status: PAID\|CHARGEBACK` |
| `payments.item.retry` (interno, agendado) | `item_id, step: BILL\|SETTLEMENT, attempt` |
| `payments.order.expiry` (interno, agendado) | `order_id` |

Topologia: exchanges `topic` com o nome do evento; filas quorum `<consumidor>.<exchange>` (bind `#`), cada uma com DLX para `<fila>.dlq` e `delivery-limit` 5. Para `settlement.requested`: `topic` → exchange `x-consistent-hash` → 4 filas `payment-strategies.settlement.requested.{0..3}` com `x-single-active-consumer`.

### 9.4 Estados

```mermaid
stateDiagram-v2
    state "AGUARDANDO_PAGAMENTO" as W
    state "RECUSADO" as R
    state "EXPIRADO" as E
    state "EM_LIQUIDACAO" as L
    state "LIQUIDADO" as S
    state "PENDENCIA_MANUAL" as M
    [*] --> W: pedido criado
    W --> R: antifraude nega ou cartão recusado
    W --> E: 30 min sem confirmação
    W --> L: pagamento confirmado
    E --> L: PIX pago depois e débito livre
    E --> M: PIX pago depois e débito em outro pedido
    L --> S: todos os itens liquidados
    L --> M: itens finais e ao menos um manual
```

- Chargeback: campo `chargeback_at` no pedido, sem mudar o estado.
- Item: `PENDENTE → GERANDO_BOLETO → PRONTO → LIQUIDANDO → LIQUIDADO`; `GERANDO_BOLETO` e `LIQUIDANDO` podem ir para `AGENDADO` ou `MANUAL`; `AGENDADO` volta para `GERANDO_BOLETO` (sem boleto) ou `PRONTO` (com boleto).
- Consulta: `PENDENTE → CONCLUIDA | ERRO`; `PENDENTE` além do prazo da busca vira `ERRO` na próxima leitura.

### 9.5 Valores padrão

| Configuração | Padrão | Dono |
| --- | --- | --- |
| Juros IPVA / teto / MULTA | 0,0033 / 0,20 / 0,01 | `debts-search-api` |
| TTL do cache / long polling / prazo da busca | 600 s / 5 s / 30 s | `debts-search-api` |
| Validade da consulta (maior que o TTL) | 1800 s | `payments-api` |
| Desconto PIX / juros do cartão / máximo de parcelas | 0,05 / 0,025 / 12 | `payments-api` |
| Expiração do pedido | 30 min | `payments-api` |
| Tentativas de boleto e de liquidação / espera entre elas | 5 / 30 s, 2 min, 10 min, 30 min | `payments-api` |
| Provedor A / B: prioridade, peso, rate limit | 1 / 2, 1, 120 por minuto | `fetcher-orchestrator-api` |
| Timeout / tentativas / backoff base, máximo, jitter | 3 s / 2 / 200 ms, 1 s, 100 ms | `fetcher-orchestrator-api` |
| Circuit breaker: falhas seguidas / aberto / sondas | 3 / 30 s / 1 | `fetcher-orchestrator-api` e `payment-strategies` |
| Rate limit por IP: API / webhooks | 120 / 600 por minuto | `api-gateway` (variável de ambiente, sem banco) |
| Polling do frontend | 2 s | `frontend-web` |

### 9.6 Casos de aceitação (`REFERENCE_DATE=2024-05-10`)

- IPVA 1500,00 → 1800,00 (121 dias); MULTA 300,50 → 555,93 (85 dias); totais 1800,50 e 2355,93.

| Opção | Base | PIX | 1x | 6x | 12x |
| --- | --- | --- | --- | --- | --- |
| `TOTAL` | 2355,93 | 2238,13 | 2414,83 | 455,36 | 264,04 |
| `SOMENTE_IPVA` | 1800,00 | 1710,00 | 1845,00 | 347,91 | 201,73 |
| `SOMENTE_MULTAS` | 555,93 | 528,13 | 569,83 | 107,45 | 62,31 |

### Design de código

| Componente | Camada / Repositório | Responsabilidade | Padrão / Princípio | Justificativa | Referência existente |
| --- | --- | --- | --- | --- | --- |
| `MessageBus`, `Scheduler` e Adapters | biblioteca comum | Publicar, consumir e agendar | Port + Adapter + Factory | Troca de broker (RNF-9) | `mcp/AGENTS.md`, Padrões comuns |
| `with_timeout`, `with_retry`, `with_circuit_breaker`, `with_logging` | biblioteca comum | Cuidados transversais | Decorator | Toda chamada externa (RNF-7) | idem |
| `OutboxWriter` / `OutboxPublisher` | biblioteca comum | Status e evento na mesma transação | Outbox | RNF-6 | idem |
| `ConfigProxy` | biblioteca comum | Configuração em memória com padrão | Proxy | RN-10 | idem |
| Middlewares `Trace` → `RateLimit` → `Validation` | `api-gateway` | Uma etapa cada | Chain of Responsibility | Etapas que podem parar o pedido | `api-gateway/AGENTS.md` |
| Tabela de rotas + `ProxyService` | `api-gateway` | Encaminhar à API dona | Proxy (rotas como dados) | Sem classe por rota | idem |
| `ConsultaAggregator` | `api-gateway` | Juntar consulta e simulação | Aggregator | RF-1 | idem |
| `InterestStrategy` (`Ipva`, `Multa`) | `debts-search-api` | Juros por tipo | Strategy + registro | Variação por tipo | `debts-search-api/AGENTS.md` |
| Cache de consultas | `debts-search-api` | Cache-aside | Proxy | RNF-11 | idem |
| `SearchFacade`, `OrderFacade` e afins | APIs | Um serviço por caso de uso | Facade | Rotas finas | `AGENTS.md` de cada API |
| Matrizes de transição (consulta, pedido, item) | APIs | Só transições permitidas | State (matriz) | Regras por status; matriz evita uma classe por estado | `design-patterns` 3.2 |
| `PaymentOptionStrategy`, `PaymentMethodStrategy` | `payments-api` | Opção e forma de pagamento | Strategy + registro | RNF-8 | `payments-api/AGENTS.md` |
| `GenerateBillCommand`, `SettleItemCommand` | `payments-api` | Passos reagendáveis | Command | Enfileirar e reagendar | idem |
| Filtros de seleção | `fetcher-orchestrator-api` | Tirar candidatos | Chain of Responsibility | RN-20 | `AGENTS.md` do repo |
| `WeightedSelectionStrategy`, `CircuitBreaker` | `fetcher-orchestrator-api` / comum | Peso; fechado, aberto, meio aberto | Strategy; State | RN-20 | idem |
| `DebtQuery`, `BillIssuer`, famílias por provedor | `fetch-strategies` | Consulta e boleto | Adapter + Abstract Factory + Factory | Formatos diferentes, mesma família | `AGENTS.md` do repo |
| `FetchWorkflow` | `fetch-strategies` | Passos fixos com fallback | Template Method | Só o provedor muda | idem |
| Gateways, métodos, rotas, `ChargeBuilder` | `payment-strategies` | Cobrança | Adapter, Strategy, Factory, Builder | Vários gateways e campos opcionais | `AGENTS.md` do repo |
| Cadeia antifraude; verificações da liquidação | `payment-strategies` | Etapas que param o fluxo | Chain of Responsibility | RN-18, RF-18 | idem |
| Adapter de SDK e forma de pagamento | `frontend-web` | Tokenização e formulário | Adapter, Strategy | Um por gateway e forma | `frontend-web/AGENTS.md` |
| `apiClient` + decorator de `trace_id` | `frontend-web` | Chamadas e erros iguais | Facade + Decorator | RNF-5 | idem |

Observer: as mudanças de status usam um publicador simples em memória (na biblioteca comum), com o log como assinante. Juntar a placa, validar entrada e os mocks são funções simples, sem padrão.

**Pontos de extensão**: novo provedor → pasta em `fetch-strategies/providers/`, registro e linha de configuração no orquestrador; novo gateway ou banco → Adapter, registro e arquivo de rotas; novo tipo de débito ou opção → Strategy nova e registro; novo broker → Adapter de `MessageBus`/`Scheduler`.

## 10. Riscos

| Risco | Impacto | Mitigação |
| --- | --- | --- |
| Entrega agendada nativa do RabbitMQ 4.4 é recente | Reagendamento pode sair imediato | T-02 valida com um teste de fumaça; alternativa: TTL + dead-letter. |
| Escopo grande para o prazo do teste (até 7 dias) | Entrega incompleta | Ondas 1 a 4 já cobrem os requisitos obrigatórios do `task.pdf` pela API (falta só o compose completo). |
| Contratos divergentes entre repositórios | Falha na integração | Contratos na biblioteca comum (T-06) e nesta seção 9. |
| Bloqueio por débito atrapalha repetir a demonstração | Pedido novo recebe 409 | Usar outra placa ou recriar o volume; documentar no README. |
| Contexto Docker fora do repositório | Build falha se a biblioteca não estiver ao lado | `additional_contexts` e pré-requisito no README. |
| Timeouts encadeados mal dimensionados | Erro no cliente com cobrança feita | RNF-7 e consulta de status antes de repetir (RN-19). |

## 11. TODOs

| ID | Título | Agente | Repositório | Depende de | Onda | Requisitos |
| --- | --- | --- | --- | --- | --- | --- |
| T-01 | Base da biblioteca comum | SoftwareEngineer | vehicle-debts-common | — | 1 | RN-1, RN-5, RN-6, RNF-4, RNF-5 |
| T-02 | Ambiente base | SoftwareEngineer | infrastructure | — | 1 | RF-23, RNF-6 |
| T-03 | Mocks dos provedores | SoftwareEngineer | infrastructure | — | 1 | RF-22 |
| T-04 | Base do frontend | SoftwareEngineer | frontend-web | — | 1 | RF-20, RNF-5 |
| T-05 | Resiliência e HTTP | SoftwareEngineer | vehicle-debts-common | T-01 | 2 | RNF-7 |
| T-06 | Contratos | SoftwareEngineer | vehicle-debts-common | T-01 | 2 | RF-6, RF-7, RF-15 |
| T-07 | Mensageria | SoftwareEngineer | vehicle-debts-common | T-01 | 2 | RNF-6, RNF-9 |
| T-08 | Persistência | SoftwareEngineer | vehicle-debts-common | T-01 | 2 | RN-10, RNF-6, RNF-10 |
| T-09 | Mocks de pagamento | SoftwareEngineer | infrastructure | T-03 | 2 | RF-22, RNF-2 |
| T-10 | Telas de consulta | SoftwareEngineer | frontend-web | T-04 | 2 | RF-20 |
| T-11 | Telas de pagamento | SoftwareEngineer | frontend-web | T-04 | 2 | RF-21 |
| T-12 | Seleção do fetcher | SoftwareEngineer | fetcher-orchestrator-api | T-05..T-08 | 3 | RF-7 |
| T-13 | Domínio da consulta | SoftwareEngineer | debts-search-api | T-05..T-08 | 3 | RF-4, RF-5 |
| T-14 | Base e simulação | SoftwareEngineer | payments-api | T-05, T-06, T-08 | 3 | RF-11 |
| T-15 | Core e antifraude | SoftwareEngineer | payment-strategies | T-05, T-06 | 3 | RF-15 |
| T-16 | Core dos fetchers | SoftwareEngineer | fetch-strategies | T-05, T-06 | 3 | RF-9 |
| T-17 | Base e middlewares | SoftwareEngineer | api-gateway | T-05, T-06 | 3 | RF-19 |
| T-18 | Resultados e circuit breaker | SoftwareEngineer | fetcher-orchestrator-api | T-12 | 4 | RF-8 |
| T-19 | API da consulta | SoftwareEngineer | debts-search-api | T-13 | 4 | RF-2, RF-3, RF-5, RF-6 |
| T-20 | Pedido e checkout | SoftwareEngineer | payments-api | T-14, T-07 | 4 | RF-12, RF-13, RF-14 |
| T-21 | Gateways e webhooks | SoftwareEngineer | payment-strategies | T-15, T-07 | 4 | RF-12, RF-15, RF-16 |
| T-22 | Liquidação | SoftwareEngineer | payment-strategies | T-15, T-07 | 4 | RF-18 |
| T-23 | Adapters dos provedores | SoftwareEngineer | fetch-strategies | T-16 | 4 | RF-9, RF-10 |
| T-24 | Proxy e agregação | SoftwareEngineer | api-gateway | T-17 | 4 | RF-1, RF-2, RF-19 |
| T-25 | Boleto e liquidação | SoftwareEngineer | payments-api | T-20 | 5 | RF-17 |
| T-26 | Worker dos fetchers | SoftwareEngineer | fetch-strategies | T-23, T-07 | 5 | RF-9, RF-10 |
| T-27 | Compose completo | SoftwareEngineer | infrastructure | T-02, T-09..T-11, T-18, T-19, T-21, T-22, T-24..T-26 | 6 | RF-23 |
| T-28 | Documentação global | SoftwareEngineer | mcp | T-27 | 7 | RNF-12 |

### Regras para todos os TODOs

- Ler o `AGENTS.md` do repositório e as instruções em `mcp/.github/instructions/` (`code`, `quality`, `design-patterns`). Código e comentários em inglês; campos da API como na seção 9.2.
- **Validação Python (`VAL-PY`)**, na raiz do repositório: `python3 -m venv .venv && .venv/bin/pip install -q -e ../vehicle-debts-common -e '.[dev]' && .venv/bin/ruff check . && .venv/bin/ruff format --check .`, mais o comando do TODO. Na própria biblioteca: sem o `-e ../vehicle-debts-common`.
- Serviços Python: `pyproject.toml` (Python ≥ 3.13, ruff, pytest), `Dockerfile` com usuário sem root, `.gitignore` atualizado e `GET /health` nas APIs.
- Critério comum a todos: código segue `code.instructions.md`, `quality.instructions.md` e o design definido.

### T-01 — Base da biblioteca comum
- **Agente**: SoftwareEngineer · **Repositório**: vehicle-debts-common · **Depende de**: —
- **Requisitos cobertos**: RN-1, RN-5, RN-6, RNF-4, RNF-5, RNF-9
- **Arquivos**: criar `pyproject.toml`, `README.md`, `AGENTS.md`, `.gitignore`, `src/vehicle_debts_common/{__init__,money,clock,plate,logging,tracing,events_bus}.py` e `messaging/ports.py`
- **Descrição**: pacote `vehicle_debts_common`. Declarar já no `pyproject.toml` todas as dependências que T-05 a T-08 usam (pydantic, fastapi, httpx, aio-pika, SQLAlchemy async, asyncpg, redis), para esses TODOs não editarem o arquivo. `money`: quantização meio para cima e tipo Pydantic (string interna, número na borda). `clock`: `Clock` com `today()` (negócio, respeita `REFERENCE_DATE`, fuso `America/Sao_Paulo`) e `now()` (UTC real). `plate`: validar, normalizar e mascarar. `logging`: JSON com contexto (`contextvars`). `tracing`: criar, ler e propagar `traceparent`; middleware ASGI. `messaging/ports.py`: `MessageBus`, `Scheduler`, envelope. `events_bus`: publicador em memória para Observer de mudanças de status.
- **Design**: funções simples para dinheiro e placa (sem padrão, sem variação); `Protocol` para relógio e portas (injeção de dependência).
- **Critérios de aceite**:
  - [ ] `money` arredonda 255,425 para 255,43.
  - [ ] `REFERENCE_DATE` altera só `today()`; data inválida impede a subida.
  - [ ] `traceparent` inválido gera um novo, sem erro.
- **Validação**: `VAL-PY` e `.venv/bin/python -c "import vehicle_debts_common.tracing"`

### T-02 — Ambiente base
- **Agente**: SoftwareEngineer · **Repositório**: infrastructure · **Depende de**: —
- **Requisitos cobertos**: RF-23, RNF-1, RNF-6 (decisão 5)
- **Arquivos**: criar `local/docker-compose.yml`, `local/.env.example`, `local/rabbitmq/` · modificar `AGENTS.md`, `.gitignore`
- **Descrição**: RabbitMQ `4.4-management` com o plugin `rabbitmq_consistent_hash_exchange`, PostgreSQL e Redis com healthcheck. Criar a topologia da seção 9.3 por script ou definitions idempotente. `.env.example` com **todas** as variáveis das seções 9.1 e 9.2 (incluindo os `MOCK_*`) e segredos de exemplo não reais. Atualizar o `AGENTS.md`: sem plugin de atraso; entrega agendada nativa; portas 8090/8091.
- **Design**: configuração declarativa, sem código de aplicação.
- **Critérios de aceite**:
  - [ ] Todas as exchanges, filas, DLQs e as 4 filas de liquidação existem após o `up`.
  - [ ] Mensagem publicada via AMQP 0-9-1 com `x-opt-delivery-time` 10 s à frente só é entregue depois (registrar o resultado; se falhar, parar e reportar).
- **Validação**: `cp -n local/.env.example local/.env && docker compose -f local/docker-compose.yml config -q && docker compose -f local/docker-compose.yml up -d --wait`, teste de fumaça e `down`

### T-03 — Mocks dos provedores
- **Agente**: SoftwareEngineer · **Repositório**: infrastructure · **Depende de**: —
- **Requisitos cobertos**: RF-22, RN-17
- **Arquivos**: criar `mocks/{Dockerfile,pyproject.toml,app/,data/}`
- **Descrição**: FastAPI na porta 8090 com `/provider-a` (JSON) e `/provider-b` (XML): consulta e boleto da seção 9.2, falhas por variável, decisão 14. O mock não depende da biblioteca comum. Não editar `local/` (é de T-02).
- **Design**: um módulo de rotas por parceiro; função única para aplicar demora e indisponibilidade (sem padrão).
- **Critérios de aceite**:
  - [ ] Respostas de `ABC1234` idênticas em conteúdo às do `task.pdf`.
  - [ ] `slow` e `unavailable` funcionam por provedor.
- **Validação**: `docker build mocks/ -t mock-providers` e `curl` nas rotas

### T-04 — Base do frontend
- **Agente**: SoftwareEngineer · **Repositório**: frontend-web · **Depende de**: —
- **Requisitos cobertos**: RF-20, RNF-5
- **Arquivos**: criar projeto Vite React + TypeScript (`package.json`, `Dockerfile`, `src/api/`, `src/hooks/usePolling.ts`, `src/routes.tsx`, `src/pages/` com páginas vazias, `src/components/`)
- **Descrição**: cliente HTTP único com tipos da seção 9.2, captura de `X-Trace-Id` e erro padrão. Rotas: `/`, `/consultas/:protocolo`, `/consultas/:protocolo/pagamento`, `/pedidos/:pedidoId`. `usePolling` para ao receber estado final ou ao desmontar, sem chamadas sobrepostas. Componente de erro com `trace_id`. Layout responsivo base.
- **Design**: Facade (`apiClient`) + Decorator de `trace_id`; Observer via hook.
- **Critérios de aceite**:
  - [ ] Nenhum componente chama `fetch` direto.
  - [ ] As 4 rotas renderizam.
- **Validação**: `npm ci && npm run lint && npm run build`

### T-05 — Resiliência e HTTP
- **Agente**: SoftwareEngineer · **Repositório**: vehicle-debts-common · **Depende de**: T-01
- **Requisitos cobertos**: RNF-7, RNF-8
- **Arquivos**: criar `src/vehicle_debts_common/{resilience,circuit_breaker,http}.py`
- **Descrição**: decorators async de timeout, retry (backoff exponencial com jitter, só em erros marcados como repetíveis), circuit breaker e log com duração e `attempt`; fábrica de cliente httpx que propaga `traceparent`.
- **Design**: Decorator; circuit breaker com State e relógio injetado.
- **Critérios de aceite**:
  - [ ] Decorators combináveis e configuráveis por chamada.
  - [ ] Erro não repetível não é repetido.
- **Validação**: `VAL-PY`

### T-06 — Contratos entre serviços
- **Agente**: SoftwareEngineer · **Repositório**: vehicle-debts-common · **Depende de**: T-01
- **Requisitos cobertos**: RF-6, RF-7, RF-15, RN-2
- **Arquivos**: criar `src/vehicle_debts_common/contracts/{enums,events,debts,fetchers,checkout}.py`
- **Descrição**: modelos Pydantic de todos os eventos (9.3) e DTOs internos (9.2), com enums de tipos e status.
- **Design**: DTOs; sem padrão.
- **Critérios de aceite**:
  - [ ] Nomes de campos e valores idênticos às seções 9.2 e 9.3.
  - [ ] Dinheiro em `Decimal`, serializado como string.
- **Validação**: `VAL-PY`

### T-07 — Mensageria
- **Agente**: SoftwareEngineer · **Repositório**: vehicle-debts-common · **Depende de**: T-01
- **Requisitos cobertos**: RNF-6, RNF-9, RNF-5
- **Arquivos**: criar `src/vehicle_debts_common/messaging/{rabbitmq,memory,factory}.py`
- **Descrição**: Adapter aio-pika com publisher confirms, consumo com ack manual, `reject(requeue=true)` para tentar de novo (o `nack` não conta no `delivery-limit`), `reject(requeue=false)` para mensagem malformada, sem `basic.get` nas filas de liquidação, `traceparent` nos headers, reconexão; `Scheduler` com `x-opt-delivery-time`; `publish`/`schedule` aceitam routing key. Adapter em memória para testes. Factory por `MESSAGE_BROKER`. Não declarar topologia (é do `infrastructure`).
- **Design**: Port + Adapter + Factory.
- **Critérios de aceite**:
  - [ ] `MESSAGE_BROKER` desconhecido falha na subida com mensagem clara.
  - [ ] Mensagem malformada vai para a DLQ, sem laço.
- **Validação**: `VAL-PY`

### T-08 — Persistência
- **Agente**: SoftwareEngineer · **Repositório**: vehicle-debts-common · **Depende de**: T-01
- **Requisitos cobertos**: RN-10, RNF-6, RNF-10, RNF-11
- **Arquivos**: criar `src/vehicle_debts_common/{db,outbox,inbox,config_proxy}.py`
- **Descrição**: engine e sessão async; criar schema e `create_all` com espera pelo banco; outbox com `deliver_at` opcional (usa `Scheduler`) e laço publicador com `FOR UPDATE SKIP LOCKED`; inbox `processed_events` na mesma transação do efeito; tabela de configuração com inserção dos padrões faltantes e `ConfigProxy` com atualização periódica.
- **Design**: Outbox, Proxy; depende só das portas de T-01.
- **Critérios de aceite**:
  - [ ] Falha ao publicar mantém o registro para nova tentativa.
  - [ ] Valor ausente ou inválido no banco devolve o padrão e loga aviso.
- **Validação**: `VAL-PY`

### T-09 — Mocks de pagamento
- **Agente**: SoftwareEngineer · **Repositório**: infrastructure · **Depende de**: T-03
- **Requisitos cobertos**: RF-22, RNF-1, RNF-2, RN-22 (decisões 6 e 7)
- **Arquivos**: criar `mocks/app/{card_gateway,pix_gateway,antifraud,banks,tokenization}.py` · modificar `mocks/app/main.py`, `mocks/Dockerfile`
- **Descrição**: rotas e variáveis da seção 9.2, com idempotência em memória. App de tokenização separado na 8091, com CORS para `FRONTEND_ORIGIN`, que não guarda nem loga o número do cartão. PIX e chargeback chamam `WEBHOOK_BASE_URL/webhooks/{gateway}` com `X-Timestamp` e `X-Signature` = HMAC-SHA256 hex de `timestamp.corpo`; corpo `{event, payment_id, order_id, occurred_at}`, `event` `PAID` ou `CHARGEBACK`.
- **Design**: um módulo por parceiro (sem padrão).
- **Critérios de aceite**:
  - [ ] Cada valor de cada variável `MOCK_*` produz o comportamento descrito.
  - [ ] Mesma `Idempotency-Key` devolve o mesmo resultado, sem nova cobrança ou pagamento.
- **Validação**: `docker build mocks/ -t mock-providers` e `curl` nas rotas

### T-10 — Telas de consulta, acompanhamento e simulação
- **Agente**: SoftwareEngineer · **Repositório**: frontend-web · **Depende de**: T-04
- **Requisitos cobertos**: RF-20, RN-1, RN-7
- **Arquivos**: modificar `src/pages/{Home,Consulta}*` · criar `src/features/consulta/`
- **Descrição**: formulário de placa com validação; 202 navega para o acompanhamento com polling; resultado com débitos, resumo, opções (PIX e parcelas 1x a 12x) e botão para pagar. Estados de carregando, vazio (sem débitos), erro com `trace_id`, 429 e `pagamentos: null` (botão de tentar de novo). Formatação em BRL sem calcular valores. HTML semântico e `data-testid` estáveis. Não editar arquivos de T-11 nem as rotas.
- **Design**: componentes de apresentação + hooks.
- **Critérios de aceite**:
  - [ ] Funciona em largura de celular.
  - [ ] Polling para no estado final.
- **Validação**: `npm run lint && npm run build`

### T-11 — Telas de pagamento e pedido
- **Agente**: SoftwareEngineer · **Repositório**: frontend-web · **Depende de**: T-04
- **Requisitos cobertos**: RF-21, RN-19, RN-22, RNF-4
- **Arquivos**: modificar `src/pages/{Pagamento,Pedido}*` · criar `src/features/pagamento/`, `src/gateways/` · modificar `AGENTS.md`, `README.md`
- **Descrição**: escolha de PIX ou cartão; no cartão, pedir o gateway, tokenizar em `VITE_GATEWAY_SDK_URL` e enviar só o token; se vier `proximo_gateway`, tokenizar de novo e chamar `/pagamentos`. `Idempotency-Key` UUID por tentativa, reutilizada no reenvio por erro de rede. PIX: código copia e cola e expiração. Tela do pedido com polling do status de cada item. Tratar 409 e recusa.
- **Design**: Adapter por SDK (`card-a`, `card-b`) com registro; Strategy por forma de pagamento.
- **Critérios de aceite**:
  - [ ] O número do cartão só vai para a URL do SDK e não é persistido.
  - [ ] Duplo clique não cria dois pedidos.
- **Validação**: `npm run lint && npm run build`

### T-12 — Orquestrador: base e seleção
- **Agente**: SoftwareEngineer · **Repositório**: fetcher-orchestrator-api · **Depende de**: T-05, T-06, T-07, T-08
- **Requisitos cobertos**: RF-7, RN-10, RN-20
- **Arquivos**: criar `pyproject.toml`, `Dockerfile`, `app/{main,models,repository,routes}.py`, `app/selection/`
- **Descrição**: schema `orchestrator`; configuração dos dois fetchers nas duas categorias (9.5); estado do circuit breaker em tabela; endpoint de seleção com 204 quando não sobra candidato; log com o motivo.
- **Design**: Chain of Responsibility (categoria → família → tentados → circuit breaker → prioridade); Strategy de peso com gerador aleatório injetado; Proxy de configuração.
- **Critérios de aceite**:
  - [ ] Sem tentados devolve `provider_a`; com `provider_a` tentado devolve `provider_b`; com os dois, 204.
  - [ ] Em `bills`, só a família pedida.
- **Validação**: `VAL-PY` e `.venv/bin/python -c "import app.main"`

### T-13 — Consulta: base, domínio e persistência
- **Agente**: SoftwareEngineer · **Repositório**: debts-search-api · **Depende de**: T-05, T-06, T-07, T-08
- **Requisitos cobertos**: RF-4, RF-5, RN-3 a RN-6, RN-10
- **Arquivos**: criar `pyproject.toml`, `Dockerfile`, `app/main.py`, `app/domain/{interest,summary,search_status}.py`, `app/{models,repository,config}.py`
- **Descrição**: schema `search`: protocolo, busca, débito, resposta bruta (JSONB). Índice único parcial para uma só busca `PENDENTE` por placa. Juros e resumo puros, recebendo a data de referência.
- **Design**: Strategy por tipo com registro; State por matriz; domínio sem dependência de framework ou banco.
- **Critérios de aceite**:
  - [ ] Os casos da seção 9.6 saem exatos.
  - [ ] Nada com juros é persistido.
- **Validação**: `VAL-PY` e um comando `python -c` que imprima os dois casos da 9.6

### T-14 — Pagamentos: base, modelos, estados e simulação
- **Agente**: SoftwareEngineer · **Repositório**: payments-api · **Depende de**: T-05, T-06, T-08
- **Requisitos cobertos**: RF-11, RN-7 a RN-12, RNF-10
- **Arquivos**: criar `pyproject.toml`, `Dockerfile`, `app/main.py`, `app/{models,repository,config}.py`, `app/domain/{options,methods,order_state,item_state}.py`, `app/clients/debts_search.py`, `app/routes/simulation.py`
- **Descrição**: schema `payments`: pedido, item, tentativa de pagamento (`Idempotency-Key` única), resposta bruta; índice único parcial da chave do débito (RN-12). Matrizes de estado da 9.4. `GET /api/v1/consultas/{protocolo}/pagamentos`: 404 desconhecido, 409 pendente, com erro ou vencida.
- **Design**: Strategy de opções e de formas de pagamento com registro; Facade; cliente HTTP com os Decorators comuns.
- **Critérios de aceite**:
  - [ ] A tabela da 9.6 sai exata, com as parcelas de 1 a 12.
  - [ ] Opção sem débito do tipo não aparece.
- **Validação**: `VAL-PY` e `python -c` imprimindo a tabela da 9.6

### T-15 — payment-strategies: core e antifraude
- **Agente**: SoftwareEngineer · **Repositório**: payment-strategies · **Depende de**: T-05, T-06
- **Requisitos cobertos**: RF-15, RN-18, RNF-8
- **Arquivos**: criar `pyproject.toml` (com todas as dependências de T-21 e T-22), `Dockerfile` (uma imagem, dois comandos), `core/`, `antifraud/{providers,chain,facade}`
- **Descrição**: contratos, registro e erros técnicos x de negócio; Adapters `primary` e `secondary`; `AntifraudFacade`. Indisponibilidade do antifraude recusa a cobrança com motivo técnico, sem aprovar.
- **Design**: Adapter, Chain of Responsibility, Facade, Decorators comuns.
- **Critérios de aceite**:
  - [ ] `REVIEW` + `REVIEW` recusa.
  - [ ] `gateways/` e `settlement/` podem ser criados sem alterar `antifraud/`.
- **Validação**: `VAL-PY` e `python -c "import antifraud.facade"`

### T-16 — fetch-strategies: core
- **Agente**: SoftwareEngineer · **Repositório**: fetch-strategies · **Depende de**: T-05, T-06
- **Requisitos cobertos**: RF-9, RF-10, RN-20, RNF-7
- **Arquivos**: criar `pyproject.toml`, `Dockerfile`, `core/{contracts,domain,workflow,resilience,observability}/`
- **Descrição**: `DebtQuery`, `BillIssuer`, família; cliente do orquestrador; Template Method com pedir fetcher → token bucket (`limite / FETCH_STRATEGIES_REPLICAS`) → consultar com retry (cada tentativa gasta uma ficha) → publicar `fetcher.results` → próximo fetcher ou fim no prazo da busca. Sem ficha: próximo fetcher, sem registrar falha. Publicação pela porta `MessageBus` injetada.
- **Design**: Template Method, Decorator, interfaces segregadas.
- **Critérios de aceite**:
  - [ ] O workflow não cita nenhum provedor concreto.
  - [ ] Orquestrador fora do ar termina com resultado `FAILED`, sem travar.
- **Validação**: `VAL-PY` e `python -c "import core.workflow"`

### T-17 — api-gateway: base e middlewares
- **Agente**: SoftwareEngineer · **Repositório**: api-gateway · **Depende de**: T-05, T-06
- **Requisitos cobertos**: RF-19, RNF-1, RNF-3, RNF-4, RNF-5
- **Arquivos**: criar `pyproject.toml`, `Dockerfile`, `app/{main,settings,errors}.py`, `app/middlewares/{trace,rate_limit,validation,access_log}.py`
- **Descrição**: cadeia trace → rate limit (janela por minuto, incremento atômico no Redis, limite próprio para `/webhooks`) → validação (tamanho, `Content-Type`, placa, campos obrigatórios, UUIDs). CORS só para `FRONTEND_ORIGIN`, expondo `X-Trace-Id`. Criar sempre um `trace_id` novo para pedidos externos. Log de acesso sem corpo, com protocolo e pedido mascarados na rota.
- **Design**: Chain of Responsibility com middlewares ASGI.
- **Critérios de aceite**:
  - [ ] Excesso devolve 429 com `Retry-After`; Redis fora não bloqueia.
  - [ ] Todo erro segue o formato padrão com `trace_id`.
- **Validação**: `VAL-PY` e `python -c "import app.main"`

### T-18 — Orquestrador: resultados e circuit breaker
- **Agente**: SoftwareEngineer · **Repositório**: fetcher-orchestrator-api · **Depende de**: T-12
- **Requisitos cobertos**: RF-8, RN-20, RNF-6
- **Arquivos**: criar `app/{consumer,observers}.py`, `app/domain/breaker.py` · modificar `app/main.py`, `AGENTS.md`, criar `README.md`
- **Descrição**: consumir `fetcher.results` com inbox; atualizar estado (fechado, aberto, meio aberto) e reduzir o peso efetivo em falhas, recuperando em sucessos; persistir e refletir em memória.
- **Design**: State, Observer; reutilizar o circuit breaker da biblioteca.
- **Critérios de aceite**:
  - [ ] 3 falhas seguidas abrem por 30 s; 1 sonda decide fechar ou reabrir.
  - [ ] Evento repetido não conta duas vezes.
- **Validação**: `VAL-PY` e `python -c "import app.main"`

### T-19 — Consulta: casos de uso, API, cache e consumidor
- **Agente**: SoftwareEngineer · **Repositório**: debts-search-api · **Depende de**: T-13
- **Requisitos cobertos**: RF-2, RF-3, RF-5, RF-6, RNF-4, RNF-5, RNF-11
- **Arquivos**: criar `app/{routes,schemas,services,cache,consumer,observers}` · modificar `app/main.py`, `AGENTS.md`, criar `README.md`
- **Descrição**: fluxo do `AGENTS.md` e rotas da 9.2. Cache guarda débitos sem juros e a data da resposta do provedor. Corrida entre duas consultas da mesma placa resolvida pelo índice único. Long polling consultando o banco em intervalos curtos, sem segurar conexão nem transação. Consumidor idempotente; resultado atrasado de busca já em `ERRO` é ignorado. Placa sem débitos é sucesso. Redis fora do ar não impede a consulta.
- **Design**: Facade por caso de uso, Proxy (cache-aside), Outbox, Observer.
- **Critérios de aceite**:
  - [ ] Segunda consulta usa o cache e recebe protocolo novo.
  - [ ] Duas consultas simultâneas publicam um só `debts.search.requested`.
- **Validação**: `VAL-PY` e `python -c "import app.main"`

### T-20 — Pagamentos: pedido, checkout, PIX e expiração
- **Agente**: SoftwareEngineer · **Repositório**: payments-api · **Depende de**: T-14, T-07
- **Requisitos cobertos**: RF-12, RF-13, RF-14, RN-9, RN-11 a RN-13, RN-15, RN-19, RN-21
- **Arquivos**: criar `app/routes/orders.py`, `app/services/{create_order,pay_order,get_order}.py`, `app/clients/checkout.py`, `app/consumers/{payment_status,order_expiry}.py`, `app/observers.py` · modificar `app/main.py`
- **Descrição**: rotas de gateway e pedidos (9.2). Gravar pedido e tentativa antes de chamar o checkout; nunca manter transação aberta durante a chamada. Mesma `Idempotency-Key` devolve o mesmo pedido (422 se o corpo mudar). Timeout do checkout deixa o pedido aguardando e o reenvio usa o mesmo `attempt_id`. Agendar expiração na criação. Ao confirmar o pagamento, mover para `EM_LIQUIDACAO` e emitir o evento de domínio que T-25 assina. Tratar PIX pago após expirar e chargeback.
- **Design**: Facade, State, Outbox, Observer.
- **Critérios de aceite**:
  - [ ] Débito duplicado devolve 409, inclusive em corrida.
  - [ ] Parcelas fora de 1 a 12, gateway ou token ausentes no cartão: 422.
  - [ ] Evento de pagamento repetido não inicia liquidação de novo.
- **Validação**: `VAL-PY` e `python -c "import app.main"`

### T-21 — payment-strategies: gateways, checkout e webhooks
- **Agente**: SoftwareEngineer · **Repositório**: payment-strategies · **Depende de**: T-15, T-07
- **Requisitos cobertos**: RF-12, RF-15, RF-16, RN-19, RN-21, RNF-2
- **Arquivos**: criar `gateways/{providers,methods,routing,webhooks,facade}`, `apps/checkout/`, `config/gateways.yaml`, `README.md` · modificar `AGENTS.md`
- **Descrição**: rotas internas e webhooks da 9.2; antifraude antes da cobrança; consultar a cobrança pela chave antes de cobrar; timeout sem resposta consulta o status e, se continuar incerto, devolve erro sem trocar de gateway. Webhook válido publica `payment.status_changed` antes de responder 200. Sem banco.
- **Design**: Adapter e Factory por gateway, Strategy por forma, Chain de fallback, Builder da cobrança, Facade.
- **Critérios de aceite**:
  - [ ] Assinatura inválida ou fora da janela: 401, sem publicar.
  - [ ] Recusa não tenta outro gateway; falha técnica no cartão devolve `next_gateway`.
- **Validação**: `VAL-PY` e `python -c "import apps.checkout.main"`

### T-22 — payment-strategies: settlement-worker
- **Agente**: SoftwareEngineer · **Repositório**: payment-strategies · **Depende de**: T-15, T-07
- **Requisitos cobertos**: RF-18, RN-16, RNF-6, RNF-7
- **Arquivos**: criar `settlement/{banks,checks,routing,facade}`, `apps/settlement_worker/`, `config/banks.yaml`
- **Descrição**: consumir as 4 filas com prefetch 1; verificações (já liquidado → horário → ativo e saldo), plano B (`IPVA`: `bank-a`, depois `bank-b`; `MULTA`: o inverso), pagamento com chave = `item_id`, publicar `settlement.completed`. Timeout: consultar o pagamento antes de decidir. Não tentar o plano B enquanto o resultado do primeiro banco for incerto. Não editar `AGENTS.md` nem `pyproject.toml` (são de T-21 e T-15).
- **Design**: Command, Chain of Responsibility, Adapter, Strategy de roteamento, Facade.
- **Critérios de aceite**:
  - [ ] Fora do horário ou sem banco disponível: `RESCHEDULE` com `retry_at`.
  - [ ] Erro definitivo: `MANUAL` com motivo; mensagem repetida não paga duas vezes.
- **Validação**: `VAL-PY` e `python -c "import apps.settlement_worker.main"`

### T-23 — fetch-strategies: Adapters e Factory
- **Agente**: SoftwareEngineer · **Repositório**: fetch-strategies · **Depende de**: T-16
- **Requisitos cobertos**: RF-9, RF-10, RN-2, RN-17, RNF-8
- **Arquivos**: criar `providers/{provider_a,provider_b,registry}`
- **Descrição**: consulta e boleto dos dois mocks, normalizando para o débito único. XML com parser seguro (`defusedxml`, adicionar ao `pyproject.toml`). Resposta inválida é erro `INVALID_RESPONSE`.
- **Design**: Adapter, Abstract Factory por família, Factory com registro.
- **Critérios de aceite**:
  - [ ] A e B geram a mesma lista normalizada.
  - [ ] Terceiro provedor exige só pasta nova e registro.
- **Validação**: `VAL-PY` e `python -c "import providers.registry"`

### T-24 — api-gateway: proxy e agregação
- **Agente**: SoftwareEngineer · **Repositório**: api-gateway · **Depende de**: T-17
- **Requisitos cobertos**: RF-1, RF-2, RF-19, RNF-1, RNF-7
- **Arquivos**: criar `app/{proxy,aggregator,routes}.py`, `README.md` · modificar `app/main.py`, `AGENTS.md`
- **Descrição**: rotas públicas da 9.2 numa lista explícita (nada de prefixo aberto). Webhooks repassam o corpo bruto e os headers de assinatura. Repassar `Idempotency-Key` e `traceparent`. Agregar consulta e simulação (decisões 11 e 12). Upstream fora ou lento: 502/504 padrão. Sem retry em `POST`.
- **Design**: Proxy com tabela de rotas; Aggregator.
- **Critérios de aceite**:
  - [ ] `/internal/*` responde 404.
  - [ ] Falha só na simulação devolve 200 com `pagamentos: null`.
- **Validação**: `VAL-PY` e `python -c "import app.main"`

### T-25 — Pagamentos: boleto e liquidação
- **Agente**: SoftwareEngineer · **Repositório**: payments-api · **Depende de**: T-20
- **Requisitos cobertos**: RF-17, RN-14 a RN-17, RNF-6
- **Arquivos**: criar `app/commands/`, `app/consumers/{bills,settlement,item_retry}.py`, `README.md` · modificar `app/main.py`, `AGENTS.md`
- **Descrição**: ao confirmar o pagamento, iniciar o primeiro item (por vencimento); gravar respostas brutas do boleto; publicar `settlement.requested` com routing key do protocolo; reagendar pelo outbox com `deliver_at`; esgotadas as tentativas, `MANUAL`; avançar conforme decisão 15; fechar o pedido. Ignorar resposta de tentativa antiga ou estado incompatível.
- **Design**: Command, State, Outbox, Observer.
- **Critérios de aceite**:
  - [ ] Nunca há dois itens do mesmo pedido em andamento.
  - [ ] `AMOUNT_CHANGED` e `ALREADY_PAID` levam a `MANUAL` com motivo.
- **Validação**: `VAL-PY` e `python -c "import app.main"`

### T-26 — fetch-strategies: worker
- **Agente**: SoftwareEngineer · **Repositório**: fetch-strategies · **Depende de**: T-23, T-07
- **Requisitos cobertos**: RF-9, RF-10, RN-17, RNF-5
- **Arquivos**: criar `worker.py`, `README.md` · modificar `AGENTS.md`, `Dockerfile`
- **Descrição**: consumir `debts.search.requested` e `bills.requested`, montar o workflow e publicar `completed` com respostas brutas, inclusive nas falhas.
- **Design**: composição das peças de T-16 e T-23 (injeção de dependência).
- **Critérios de aceite**:
  - [ ] Toda mensagem válida gera um `completed`, com sucesso ou falha.
  - [ ] `trace_id` da mensagem aparece nos logs e eventos de saída.
- **Validação**: `VAL-PY` e `python -c "import worker"`

### T-27 — Docker Compose completo
- **Agente**: SoftwareEngineer · **Repositório**: infrastructure · **Depende de**: T-02, T-09, T-10, T-11, T-18, T-19, T-21, T-22, T-24, T-25, T-26
- **Requisitos cobertos**: RF-23, RNF-1
- **Arquivos**: modificar `local/docker-compose.yml`, `local/.env.example`, `AGENTS.md` · criar `README.md`
- **Descrição**: todos os serviços da 9.1 com `additional_contexts`, healthchecks e `depends_on`. Fazer o fluxo completo manualmente (consulta, fallback, PIX, cartão, liquidação). Defeito de outro repositório: reportar ao orquestrador, sem editar.
- **Design**: configuração declarativa.
- **Critérios de aceite**:
  - [ ] Sobe do zero com um comando.
  - [ ] Seções 1 e 9.6 atendidas, inclusive com `MOCK_PROVIDER_A_FAILURE=unavailable` e `slow`.
  - [ ] O mesmo `trace_id` aparece nos logs de todos os serviços de um fluxo.
- **Validação**: `docker compose -f local/docker-compose.yml up -d --build --wait` e `curl` dos fluxos

### T-28 — Documentação global
- **Agente**: SoftwareEngineer · **Repositório**: mcp · **Depende de**: T-27
- **Requisitos cobertos**: RNF-12
- **Arquivos**: modificar `AGENTS.md`, `README.md`
- **Descrição**: trocar "arquitetura planejada" pelo estado real; registrar `vehicle-debts-common`, as decisões 5 a 7 e 9 a 17, contratos, "Como rodar" conferido, decisões técnicas, trade-offs e padrões. Seguir `documentation.instructions.md` quando tocar em `docs/`.
- **Design**: documentação; sem padrão.
- **Critérios de aceite**:
  - [ ] README cobre como rodar, decisões, trade-offs e melhorias futuras.
  - [ ] Nenhuma afirmação contradiz o código.
- **Validação**: conferir comandos e links

## 12. Plano de Execução

| Onda | TODOs | Paralelizável | Observação |
| --- | --- | --- | --- |
| 1 | T-01, T-02, T-03, T-04 | sim | Exige o repositório `vehicle-debts-common` criado. |
| 2 | T-05, T-06, T-07, T-08, T-09, T-10, T-11 | sim | Arquivos separados; T-05 a T-08 não editam `pyproject.toml`. |
| 3 | T-12 a T-17 | sim | Um repositório cada. |
| 4 | T-18 a T-24 | sim | T-21 e T-22 em pastas separadas. |
| 5 | T-25, T-26 | sim | |
| 6 | T-27 | não | Integração de ponta a ponta. |
| 7 | T-28 | não | |

## 13. Validação

- **Lint / build**: `VAL-PY` em cada repositório Python; `npm run lint && npm run build` no frontend; `docker compose ... up --build --wait`.
- **Revisão de código**: `primeira-entrega.review.plan.md` (skill `code-review-planner`).
- **Testes backend**: `primeira-entrega.test.plan.md` (skill `test-planner`), suítes com banco em fila.
- **Testes E2E**: `primeira-entrega.e2e.plan.md` (skill `e2e-test-planner`).
- **QA local**: `primeira-entrega.qa.plan.md` (skill `qa-planner`).
- **Pós-deploy**: não se aplica (só local); conferir logs e DLQs vazias.

## 14. Definition of Done

- [x] Todos os TODOs concluídos.
- [x] Planos de revisão, testes, E2E e QA concluídos, sem pendências.
- [x] Todos os RN/RF/RNF atendidos.
- [x] Testes passando e lint sem erros.
- [x] Código segue `code`, `quality` e `design-patterns`, sem anti-padrões.
- [x] Números do `task.pdf` (seção 9.6) como testes de aceitação.
- [x] Ambiente sobe com um comando; `.env` fora do Git.
- [x] `AGENTS.md`, `README.md` e documentação atualizados.

## 15. Rastreabilidade

| Requisito | TODOs |
| --- | --- |
| RN-1 | T-01, T-10, T-17 |
| RN-2 | T-06, T-23 |
| RN-3, RN-4 | T-13 |
| RN-5, RN-6 | T-01, T-13, T-14 |
| RN-7, RN-8, RN-9 | T-14, T-10, T-20 |
| RN-10 | T-08, T-12, T-13, T-14 |
| RN-11, RN-12 | T-14, T-20 |
| RN-13 | T-20 |
| RN-14, RN-15, RN-16 | T-20, T-22, T-25 |
| RN-17 | T-03, T-23, T-25, T-26 |
| RN-18 | T-15 |
| RN-19 | T-11, T-20, T-21 |
| RN-20 | T-12, T-16, T-18 |
| RN-21 | T-20, T-21 |
| RN-22 | T-09, T-11 |
| RF-1, RF-2 | T-24, T-19 |
| RF-3 | T-19 |
| RF-4, RF-5 | T-13, T-19 |
| RF-6 | T-06, T-19 |
| RF-7, RF-8 | T-12, T-18 |
| RF-9, RF-10 | T-16, T-23, T-26 |
| RF-11 | T-14 |
| RF-12, RF-13, RF-14 | T-20, T-21 |
| RF-15, RF-16 | T-15, T-21 |
| RF-17, RF-18 | T-25, T-22 |
| RF-19 | T-17, T-24 |
| RF-20, RF-21 | T-04, T-10, T-11 |
| RF-22, RF-23 | T-02, T-03, T-09, T-27 |
| RNF-1, RNF-2 | T-02, T-09, T-17, T-21, T-24, T-27 |
| RNF-3, RNF-4 | T-17, T-01, T-11, T-19 |
| RNF-5 | T-01, T-04, T-07, T-17, T-26 |
| RNF-6 | T-02, T-07, T-08, T-18, T-22, T-25 |
| RNF-7 | T-05, T-16, T-22, T-24 |
| RNF-8 | T-05, T-15, T-23 |
| RNF-9 | T-01, T-07 |
| RNF-10, RNF-11 | T-08, T-14, T-19 |
| RNF-12 | T-28 |
