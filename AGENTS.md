# Agentes MCP

## Arquitetura

### Resumo

Plataforma para consultar, parcelar e pagar débitos veiculares (IPVA e multas). O cliente consulta os débitos do veículo pela placa, escolhe o que pagar, paga a empresa (cartão ou PIX) e a empresa paga o órgão ou o banco por ele. Esse último passo é a **liquidação**.

Este documento trata só do que é comum a todos os serviços: como eles se comunicam, os eventos, os dados e as regras de observabilidade, confiabilidade e desempenho. O detalhe de cada serviço fica no `AGENTS.md` do próprio repositório (veja [Serviços](#serviços)). Como rodar, decisões técnicas, trade-offs e melhorias futuras ficam no [README.md](README.md).

Esta é a arquitetura **implementada** na primeira entrega: todos os serviços existem e sobem juntos com um comando (ver [Como rodar](README.md#como-rodar)). Se um `AGENTS.md` de serviço contradizer o código, o código vale e o documento deve ser corrigido. Os padrões de projeto seguem [design-patterns.instructions.md](.github/instructions/design-patterns.instructions.md).

O repositório `mcp` só tem documentação e a organização de IA (`.github/`): a arquitetura global fica aqui, o passo a passo e as decisões no [README.md](README.md).

### Princípios

1. **As APIs guardam o estado e os executores só integram.** As APIs são donas dos dados e decidem o próximo passo. Os executores (`*-strategies`) falam com os provedores, não guardam estado e não conversam entre si.
2. **Cada integração é um Adapter.** Um novo provedor, gateway ou banco é uma classe nova registrada numa Factory, sem mexer no resto (princípio aberto/fechado).
3. **Trabalho demorado vai por fila, com idempotência.** Uma mensagem pode chegar mais de uma vez; processar de novo nunca pode cobrar ou pagar duas vezes.
4. **Toda chamada externa tem timeout, retry, circuit breaker e log com o `trace_id`.** Esses cuidados são aplicados por Decorator, para nenhuma integração ficar sem eles.
5. **Dinheiro pago nunca some.** O pagamento do cliente não é desfeito quando a liquidação falha. Falha definitiva deixa o item em **manual**, com o motivo.

### Requisitos principais

Os requisitos do teste técnico em [docs/task.pdf](docs/task.pdf) são a referência principal da implementação. O objetivo é **consultar e simular o pagamento de débitos veiculares** a partir da placa, usando vários provedores que devolvem os mesmos dados em formatos diferentes.

| Requisito | Onde fica |
|---|---|
| Consultar vários provedores (Provedor A em JSON e Provedor B em XML) | `fetch-strategies`, um Adapter por provedor |
| Normalizar os dados para um formato único de débito | `fetch-strategies` |
| Calcular o valor atualizado com juros por atraso (IPVA e multa) | `debts-search-api`, nas regras de domínio, na data de cada resposta |
| Fallback quando um provedor falha | `fetcher-orchestrator-api` escolhe o próximo; `fetch-strategies` executa |
| Simular PIX e cartão de crédito | `payments-api` |
| Pagamento total ou parcial por tipo de débito (total, só IPVA, só multas) | `payments-api` |
| Devolver débitos, resumo e opções de pagamento numa resposta só | `api-gateway`, que junta a consulta e a simulação (Aggregator) |
| Isolar integração, domínio (regras de negócio) e pagamento | Integração nos Adapters do `fetch-strategies`, juros na `debts-search-api` e pagamento na `payments-api` |
| Ser fácil adicionar provedores e regras | Adapter + Factory com registro para provedores; Strategy para juros e formas de pagamento |

Desejáveis (o teste chama de "seria bacana"), tratados como parte da entrega:

- **Simular falha de provedor** (demora acima do timeout e indisponibilidade), por configuração, para mostrar o fallback.
- **Retry e fallback** entre provedores.
- **Testes automatizados**, com os números do PDF como teste de aceitação.
- **Logs** estruturados em cada tentativa, fallback e cálculo.
- **Explicação dos padrões** usados (Strategy, Adapter etc.) no [README.md](README.md).

Regras gerais:

- **Entrada:** só a placa, como no teste: `{"placa": "ABC1234"}`. As mesmas regras valem para todo o país; a UF e as regras de cada estado são melhoria futura.
- **Tipos de débito:** `IPVA` e `MULTA`. Os outros tipos de debitos estão em melhorias futuras.
- **Data de referência:** o cálculo recebe a data por um relógio injetável, nunca lê a data do sistema direto. No ambiente local ela vem da variável `REFERENCE_DATE` (`2024-05-10` no `.env.example`, a data dos testes); vazia, vale a data real em `America/Sao_Paulo`. Vale só para regra de negócio (juros, dias de atraso, validade de datas): TTL do cache, expiração do pedido e agendamento usam sempre o relógio real.
- **Dinheiro** em decimal (nunca ponto flutuante), com 2 casas e arredondamento "meio para cima" (ex.: 255,425 vira 255,43), como nos exemplos do PDF. Nenhum serviço calcula dinheiro com `float`: nos eventos e nas chamadas internas o valor viaja como texto (`"1800.00"`) e só na borda pública vira número JSON. Por isso um número público pode aparecer sem o zero final (`1800.0`, `300.5`): o valor está certo, só não preserva zeros à direita.
- **Configuração com valor padrão:** taxas de juros, desconto do PIX, juros e máximo de parcelas do cartão, prazo do cache, validade da consulta e configuração dos fetchers ficam no PostgreSQL, numa tabela de configuração da API dona. Se não houver configuração, vale o valor padrão do código (os valores do teste). Editar a configuração por tela e utilizar outros tipos de banco para as configurações são melhorias futuras (backoffice, mongodb e bigquery).
- **Provedores simulados (mocks):** os provedores de consulta e de boleto (Provedor A e Provedor B), os gateways de pagamento, o antifraude e os bancos liquidantes são simulados. Eles rodam o fluxo completo e podem simular falhas por configuração. As integrações reais são melhoria futura.
- **Escopo da primeira entrega:** todos os serviços rodando localmente com Docker Compose (RabbitMQ, PostgreSQL e Redis), sem autenticação. O teste não exige banco, autenticação nem interface; banco e interface foram implementados, autenticação não. Detalhes no [AGENTS.md do infrastructure](https://github.com/TicoSmartSolutions/infrastructure/blob/main/AGENTS.md). O que ficou de fora está em [Melhorias futuras](README.md#melhorias-futuras).
- **Ambiente:** só o local (Docker Compose). O código não depende do RabbitMQ direto, e sim das interfaces `MessageBus` e `Scheduler` (ver [Padrões comuns](#padrões-comuns)), para trocar por Pub/Sub e Cloud Tasks em produção sem mudar as regras.
- **Entrega:** repositório Git com README contendo como rodar, decisões técnicas, trade-offs e melhorias futuras ([README.md](README.md)).
- **Apresentação:** o projeto será alterado ao vivo com ajuda de IA. Por isso os `AGENTS.md` devem estar sempre atualizados.

As regras de juros e de pagamento estão nos `AGENTS.md` da [debts-search-api](https://github.com/TicoSmartSolutions/debts-search-api/blob/main/AGENTS.md) e da [payments-api](https://github.com/TicoSmartSolutions/payments-api/blob/main/AGENTS.md). Os provedores do teste estão no do [fetch-strategies](https://github.com/TicoSmartSolutions/fetch-strategies/blob/main/AGENTS.md).

### Visão geral

Comunicação entre os serviços:

```mermaid
---
config:
  layout: dagre
---
flowchart LR
    clients["frontend-web<br/>(React)"]
    gateway["api-gateway"]

    subgraph apis["APIs (donas do estado)"]
        search["debts-search-api"]
        payments["payments-api"]
    end

    bus[["RabbitMQ<br/>comandos e eventos"]]

    subgraph workers["Executores (sem estado)"]
        fetchStrategies["fetch-strategies"]
        payStrategies["payment-strategies<br/>(antifraude, gateways,<br/>liquidação)"]
    end

    fetcher["fetcher-orchestrator-api"]
    sources["Provedores simulados<br/>(Provedor A em JSON,<br/>Provedor B em XML)"]
    payProviders["Gateways, antifraude e<br/>bancos simulados"]

    clients <-->|http| gateway
    gateway <-->|http| search & payments
    gateway -->|webhooks| payStrategies

    payments -->|"http (consulta)"| search
    payments <-->|"http (gateway do cartão e checkout)"| payStrategies

    search & payments <--> bus
    bus <--> fetchStrategies & payStrategies
    bus -->|"resultado dos fetchers"| fetcher

    fetchStrategies <-->|"http (seleção)"| fetcher
    fetchStrategies --> sources
    payStrategies --> payProviders
```

A consulta de débitos é **assíncrona**: a pesquisa devolve o protocolo na hora, sem esperar o provedor. O `frontend-web` acompanha o protocolo da consulta (a cada 2 s) e o status do pedido perguntando ao `api-gateway` de tempos em tempos (polling). Quem sai da página é avisado pela `debts-search-api`, que hoje só registra o aviso no log (e-mail e push são melhoria futura). Em melhorias futuras iremos implementar um banco real time como o firestore para acompanhamento de status.

Acesso a dados:

| Serviço | PostgreSQL | Redis |
|---|---|---|
| `api-gateway` | — | Lê e grava (rate limit) |
| `debts-search-api` | Lê e grava | Lê e grava (cache) |
| `payments-api` | Lê e grava | — |
| `fetcher-orchestrator-api` | Lê e grava | — |
| `payment-strategies` | — | — |
| `fetch-strategies` | — | — |
| `frontend-web` | — | — |

### Serviços

| Serviço | Papel | Detalhes |
|---|---|---|
| `frontend-web` | Telas para consultar, simular e pagar. Na tela inicial também dá para buscar uma consulta pelo **protocolo** ("Já tem um protocolo?"). Enquanto a busca está pendente, mostra a mensagem da API e o protocolo e consulta a cada 2 s. O cartão é tokenizado no próprio frontend, pelo SDK (simulado) do gateway que a `payments-api` indicar; o número do cartão não passa pelos nossos serviços. | [AGENTS.md](https://github.com/TicoSmartSolutions/frontend-web/blob/main/AGENTS.md) |
| `api-gateway` | Porta única das APIs. Cuida do rate limit, da validação básica e cria o `trace_id` de cada requisição (que vira o da jornada quando ela tem protocolo). Registra o log na entrada (`request_received`) e no fim (`request_completed`). | [AGENTS.md](https://github.com/TicoSmartSolutions/api-gateway/blob/main/AGENTS.md) |
| `debts-search-api` | Dona da consulta de débitos e do protocolo. Responde na hora, controla a entrega do resultado e registra o aviso de quem não o recebeu. | [AGENTS.md](https://github.com/TicoSmartSolutions/debts-search-api/blob/main/AGENTS.md) |
| `payments-api` | Dona do pedido, do pagamento e do status de cada item até a liquidação. | [AGENTS.md](https://github.com/TicoSmartSolutions/payments-api/blob/main/AGENTS.md) |
| `fetcher-orchestrator-api` | Decide qual fetcher executar e devolve o rate limit, o timeout (120 s na consulta de débitos, 3 s no boleto) e a política de retry. | [AGENTS.md](https://github.com/TicoSmartSolutions/fetcher-orchestrator-api/blob/main/AGENTS.md) |
| `fetch-strategies` | Executa os fetchers de consulta e de boleto nos provedores simulados. | [AGENTS.md](https://github.com/TicoSmartSolutions/fetch-strategies/blob/main/AGENTS.md) |
| `payment-strategies` | Executa antifraude, cobrança nos gateways e liquidação, com parceiros simulados. | [AGENTS.md](https://github.com/TicoSmartSolutions/payment-strategies/blob/main/AGENTS.md) |
| `infrastructure` | Sobe o ambiente local com Docker Compose: filas, bancos e provedores simulados (`mocks/`). | [AGENTS.md](https://github.com/TicoSmartSolutions/infrastructure/blob/main/AGENTS.md) |
| `vehicle-debts-common` | Biblioteca Python comum (não é um serviço): dinheiro, relógio, placa, logs e `trace_id`, portas e Adapters de mensageria, resiliência, contratos entre serviços, outbox, inbox e configuração em memória. | [AGENTS.md](https://github.com/TicoSmartSolutions/vehicle-debts-common/blob/main/AGENTS.md) |

**`vehicle-debts-common`.** A dependência é de mão única (serviços → biblioteca) e a biblioteca não conhece nenhum serviço. É dela que vêm os contratos (eventos e DTOs), para os serviços não divergirem. Os serviços a consomem sem registro de pacotes: localmente com `pip install -e ../vehicle-debts-common` e, no Docker, pelo contexto nomeado `common` (`additional_contexts` no Compose e `COPY --from=common` no `Dockerfile`). Por isso os repositórios precisam estar clonados lado a lado. Mudou um contrato? Atualize o modelo na biblioteca, o `README` dela e os serviços na mesma entrega; campo novo entra como opcional.

Propostas para depois (ver [Melhorias futuras](README.md#melhorias-futuras)): [`backoffice-api`](https://github.com/TicoSmartSolutions/backoffice-api/blob/main/AGENTS.md) (painel interno) e [`vehicle-service-api`](https://github.com/TicoSmartSolutions/vehicle-service-api/blob/main/AGENTS.md) (serviços do veículo, como o CRLV).

### Padrões comuns

Cada serviço descreve seus padrões no próprio `AGENTS.md`. Estes valem para todos:

| Problema | Padrão |
|---|---|
| Cada parceiro externo tem uma API diferente | **Adapter** atrás de um contrato, criado por **Factory** com registro |
| Timeout, retry, circuit breaker e log com `trace_id` em toda chamada externa | **Decorator** |
| Rotas finas, com um serviço por caso de uso | **Facade** |
| Mudanças de status disparam logs (e, no futuro, métricas) sem acoplar quem publica a quem reage | **Observer** |
| Gravar o status e publicar o evento sem perder nenhum dos dois | **Outbox** |
| Publicar, consumir e agendar mensagens sem depender do RabbitMQ no código | **Port + Adapter**: interfaces `MessageBus` (publicar e consumir) e `Scheduler` (entrega agendada). Uma **Factory** escolhe o Adapter pela variável `MESSAGE_BROKER`. Na primeira entrega o único broker real é o `rabbitmq` (existe também o `memory`, só para testes); o `pubsub` (Pub/Sub e Cloud Tasks) é melhoria futura. |
| Parâmetros de cálculo configuráveis, com valor padrão no código | **Proxy** (configuração do PostgreSQL em memória, com atualização periódica), que devolve o padrão quando não há configuração |

### Fluxos

Consulta de débitos:

```mermaid
sequenceDiagram
    autonumber
    actor C as Cliente
    participant G as api-gateway
    participant S as debts-search-api
    participant P as payments-api
    participant Q as RabbitMQ
    participant D as fetch-strategies
    participant F as fetcher-orchestrator-api
    participant X as Provedor simulado

    C->>G: Consultar placa
    G->>S: Consultar
    Note over S: A cada resposta, calcula os juros e o resumo na data de referência
    alt Placa no cache (25 min)
        S->>S: Cria um protocolo e marca o resultado como entregue
        S-->>G: 200 protocolo, débitos e resumo
    else Busca da placa em andamento
        S-->>G: 202 mesmo protocolo e "Sua consulta já está em andamento..."
    else Busca nova
        S->>S: Cria a busca e o protocolo
        S->>Q: debts.search.requested (outbox)
        S-->>G: 202 protocolo e "Em breve você será notificado..."
        Q->>D: Pedido de busca
        D->>F: Qual fetcher? (debt-search)
        F-->>D: Fetcher, timeout (120 s), rate limit e política de retry
        D->>X: Consulta (espera até 120 s)
        D->>Q: fetcher.results
        Note over D,F: Erro ou mais de 120 s: pede o próximo fetcher
        D->>D: Normaliza
        D->>Q: debts.search.completed
        Q->>S: Resultado
        S->>S: Grava e coloca no cache
    end
    G-->>C: 200 ou 202
    loop A cada 2 s, com a página aberta e o resultado pendente
        C->>G: Acompanhar o protocolo
        G->>S: Consultar o protocolo
        S-->>G: 202 protocolo e "Sua consulta já está em andamento..."
        G-->>C: 202 protocolo e mensagem
    end
    alt Página aberta quando o resultado chega
        C->>G: Acompanhar o protocolo
        G->>S: Consultar o protocolo
        S->>S: Marca o resultado como entregue
        S-->>G: 200 débitos e resumo
    else Usuário saiu da página
        S->>S: Varredura (a cada 2 s): sem entrega em 10 s, registra o log search_notification
    end
    Note over G,P: Em toda resposta 200 o gateway simula o pagamento
    G->>P: Simular (protocolo)
    P->>S: Consulta
    P-->>G: Opções de pagamento
    G-->>C: Protocolo, débitos, resumo e opções de pagamento
```

Em resumo: a pesquisa nunca espera o provedor. Quem pesquisa a placa de novo ou busca pelo protocolo recebe os débitos na hora, se já estiverem prontos. A busca que passa de 300 s termina em `ERRO` (502 no protocolo), mesmo que ninguém esteja acompanhando.

**Troca de provedor.** Na consulta de débitos, um provedor lento é **esperado** por até 120 s e a busca não muda de provedor nesse tempo (30 s de atraso no Provedor A: o resultado vem do A). O próximo provedor só é usado se o atual responder com erro, estiver fora (circuit breaker aberto) ou passar de 120 s. Erro transitório (503, rede) continua com 2 tentativas; **timeout não é repetido** na consulta de débitos, senão a espera dobraria. O boleto não muda: timeout de 3 s, retry e prazo de 30 s.

**Notificação.** Cada busca é notificada no máximo uma vez, só se o resultado final (sucesso ou falha) não foi entregue a ninguém, nem pelo protocolo nem pelo cache, em 10 s depois de terminar. Hoje a notificação é só o log `search_notification` (protocolo, placa mascarada, status e mensagem); e-mail e push são [melhoria futura](README.md#melhorias-futuras), pois o projeto não tem login nem contato do cliente.

Pagamento e liquidação:

```mermaid
sequenceDiagram
    autonumber
    actor C as Cliente
    participant P as payments-api
    participant K as payment-strategies (checkout)
    participant Q as RabbitMQ
    participant D as fetch-strategies
    participant L as payment-strategies (liquidação)

    C->>P: Opção escolhida e forma de pagamento (via api-gateway)
    Note over C,K: No cartão, o frontend pede antes à payments-api o gateway (escolhido pelo payment-strategies) e tokeniza o cartão no SDK dele
    P->>P: Valida a opção com a consulta e cria o pedido
    P->>K: Cobrar (chave de idempotência)
    K->>K: Antifraude e gateway
    K-->>P: Aprovado, recusado ou aguardando PIX
    P-->>C: Resultado
    Note over K,P: PIX confirma depois, por webhook (payment.status_changed), que entra na mesma jornada pelo external_reference da cobrança
    loop Cada item, um por vez no mesmo pedido
        P->>Q: bills.requested (família do fetcher, reconsulta quente e valor atualizado)
        Q->>D: Gera o boleto na mesma família de fetcher
        D->>Q: bills.completed
        Q->>P: Boleto
        P->>Q: settlement.requested (um por vez por protocolo)
        Q->>L: Liquidar o item
        L->>L: Verificações, escolha do banco e pagamento
        L->>Q: settlement.completed
        Q->>P: Liquidado, reagendar ou manual
    end
```

Os status de cada item na liquidação estão no [AGENTS.md da payments-api](https://github.com/TicoSmartSolutions/payments-api/blob/main/AGENTS.md).

**Cobrança sem dupla cobrança.** Cada tentativa de cobrança tem um `attempt_id` (a chave de idempotência do checkout). Se o checkout demora e o resultado fica desconhecido, a `payments-api` deixa a tentativa `PENDENTE` e **só reenvia se o cliente repetir o pedido** (o frontend repete só em erro de rede, com a mesma `Idempotency-Key`). No reenvio, o contrato do checkout leva `resend=true`: o `payment-strategies` consulta primeiro a cobrança pela chave. Se ela existe, devolve o resultado dela; se a consulta falha, responde `GATEWAY_UNAVAILABLE` com `reason=payment_outcome_unknown` e **sem** `next_gateway`, para nunca cobrar de novo às cegas. O custo: durante uma queda do gateway, o reenvio continua pendente.

**Liquidação de um item (`payment-strategies`).** O comando `settlement.requested` passa por uma cadeia de verificações, sempre nesta ordem: (1) **item já liquidado?** (consulta, em todos os bancos do plano, o pagamento pela chave `item_id`), (2) **horário bancário**, (3) **banco ativo e com saldo**. Os bancos que passam são tentados na ordem do plano do tipo de débito, em `config/banks.yaml`: `IPVA` em `bank-a` e depois `bank-b`; `MULTA` na ordem inversa. Resposta `409` do banco (fechado, desligado ou sem saldo) segue para o próximo banco; `422` (rejeição definitiva) vai para **manual**. Se o resultado de um pagamento é incerto (timeout, resposta ilegível), consulta-se o pagamento pela chave; se continua incerto, o resultado é `RESCHEDULE` com o motivo `payment_outcome_uncertain` e **nunca** se paga no plano B, para não pagar o item duas vezes.

### Filas e eventos

Cada nome abaixo é uma exchange do tipo `topic` no RabbitMQ. Cada consumidor tem a sua fila ligada à exchange. A configuração está no [AGENTS.md do infrastructure](https://github.com/TicoSmartSolutions/infrastructure/blob/main/AGENTS.md#ambiente-local-docker-compose).

Cada fila tem DLQ (fila de mensagens com erro, por dead-letter exchange). Ver e reprocessar as DLQs pelo backoffice é melhoria futura.

| Exchange | Publica | Consome | Observação |
|---|---|---|---|
| `debts.search.requested` | `debts-search-api` | `fetch-strategies` | |
| `debts.search.completed` | `fetch-strategies` | `debts-search-api` | Leva as respostas brutas dos provedores |
| `bills.requested` | `payments-api` | `fetch-strategies` | Leva a família do fetcher da consulta e pede a reconsulta quente. O débito leva `original_amount` e `updated_amount` (obrigatório): o boleto é pedido no valor atualizado. Provedor A: `debt.updated_amount` (JSON); Provedor B: `<updated_value>` (XML) |
| `bills.completed` | `fetch-strategies` | `payments-api` | Leva as respostas brutas dos provedores |
| `settlement.requested` | `payments-api` | `payment-strategies` | Distribuída por hash do protocolo (exchange `x-consistent-hash`) em 4 filas, cada uma com um consumidor ativo, para não liquidar dois itens do mesmo pedido ao mesmo tempo |
| `settlement.completed` | `payment-strategies` | `payments-api` | Liquidado, reagendar ou manual |
| `payment.status_changed` | `payment-strategies` | `payments-api` | Webhooks dos gateways simulados: PIX pago, chargeback |
| `fetcher.results` | `fetch-strategies` | `fetcher-orchestrator-api` | Alimenta o circuit breaker e os pesos |
| `payments.item.retry` | `payments-api` | `payments-api` | Interna e agendada: nova tentativa de boleto ou de liquidação |
| `payments.order.expiry` | `payments-api` | `payments-api` | Interna e agendada: expira o pedido sem pagamento em 30 min |
| `payments.attempt.reconcile` | `payments-api` | `payments-api` | Interna e agendada: confere no checkout, sem cobrar, a tentativa sem resposta (a partir de 60 s) |

Topologia (decisão 5): RabbitMQ 4.4 com filas `quorum` `<consumidor>.<exchange>`, `delivery-limit` 5 e uma `<fila>.dlq` por fila. A entrega agendada é nativa do RabbitMQ 4.4, pelo header `x-opt-delivery-time` (instante absoluto em milissegundos), **sem plugin**: o `delayed message exchange` foi arquivado e não carrega no RabbitMQ 4.3 em diante. A topologia é importada por um job do Compose (`rabbitmq-topology`), nunca pelo código dos serviços.

### Contratos

Os modelos estão em `vehicle-debts-common` (`contracts/`); os campos e valores abaixo são idênticos aos dele.

**Mensagens.** Envelope `{event_id, type, occurred_at, data}`; headers `traceparent` e `X-Protocol-Id` (este só quando há protocolo; quem consome entra na jornada com eles); chave de roteamento = `protocol_id`; dinheiro como texto. O `data` de cada evento é um modelo em `contracts/events.py`. Mensagem repetida (mesmo `event_id`) é ignorada pelo inbox do consumidor.

**HTTP público (via `api-gateway`).** Erro padrão: `{"erro": {"codigo", "mensagem"}, "trace_id", "protocolo"?}`. Toda resposta leva `X-Trace-Id` (o da jornada, quando há protocolo). Toda API expõe `GET /health`.

| Método e rota | Resposta |
|---|---|
| `POST /api/v1/consultas` (`{placa}`) | 200 `{protocolo, placa, debitos, resumo, pagamentos}` (placa em cache); 202 `{protocolo, mensagem}` (sem esperar o resultado); 400; 429; 502 (provedores indisponíveis) |
| `GET /api/v1/consultas/{protocolo}` | 200 (concluída, a qualquer momento); 202 `{protocolo, mensagem}` enquanto pendente; 404; 502 `PROVEDORES_INDISPONIVEIS` (falha ou prazo de 300 s vencido) |
| `GET /api/v1/consultas/{protocolo}/pagamentos` | 200 `{opcoes}`; 404; 409 se pendente ou vencida |
| `GET /api/v1/pagamentos/gateway-cartao` | 200 `{gateway}` |
| `POST /api/v1/pedidos` + `Idempotency-Key` (`{protocolo, opcao, pagamento}`) | 201 `Pedido`; 409 (débito em outro pedido ou consulta vencida); 422 |
| `POST /api/v1/pedidos/{id}/pagamentos` + `Idempotency-Key` (`pagamento`) | 200 `Pedido`; 409 se o estado não permite |
| `GET /api/v1/pedidos/{id}` | 200 `Pedido`; 404 |
| `POST /webhooks/{gateway}` (`X-Signature`, `X-Timestamp`) | 200; 401. O `external_reference` do corpo só é lido depois de conferir a assinatura; webhook sem ele continua aceito |

- `pagamento`: `{forma: "PIX"|"CARTAO_CREDITO", parcelas?, gateway?, token_cartao?}`; os três últimos são obrigatórios no cartão.
- `mensagem` do 202 (texto vindo da `debts-search-api`; o frontend não fixa nenhum deles): busca nova, "Em breve você será notificado quando seus débitos estiverem prontos."; busca já em andamento (nova consulta da placa ou `GET` do protocolo), "Sua consulta já está em andamento. Em breve você será notificado.".
- **Protocolo e placa pendente:** enquanto a busca da placa está pendente, nova consulta da mesma placa devolve o **mesmo protocolo**, sem chamar os provedores e sem evento novo. Depois de concluída ou com erro, cada consulta nova cria um protocolo novo. Com a placa em cache (25 min), o `POST` devolve 200 na hora; o protocolo devolve o resultado concluído a qualquer momento.
- `Pedido`: `{pedido_id, protocolo, placa, opcao, status, valor_total, pagamento: {forma, parcelas?, valor_parcela?, pix_copia_e_cola?, expira_em?}, proximo_gateway?, confirmando_pagamento, motivo?, itens: [{tipo, valor, vencimento, status, motivo?}]}`. `confirmando_pagamento` é `true` enquanto o resultado da última cobrança é desconhecido.
- `debitos[]` e `resumo`: exatamente os campos do [task.pdf](docs/task.pdf). `opcoes[]`: `{tipo, valor_base, pix: {total_com_desconto}, cartao_credito: {parcelas: [{quantidade, valor_parcela}]}}`.
- Só os caminhos acima são públicos: `/internal/*` e qualquer outra rota dão 404 no gateway.

**HTTP interno.** Entre serviços internos viaja também o `X-Protocol-Id`, só quando o cliente liga `propagate_protocol=True` na `build_http_client` (padrão desligado); chamada a parceiro leva só o `traceparent`, nunca o protocolo, porque ele dá acesso à placa e aos débitos. Quem chama uma API interna entra na jornada com o `X-Trace-Id` e o `X-Protocol-Id` da resposta (`join_from_response`). `debts-search-api`: `GET /internal/v1/consultas/{protocolo}` (débitos, fetcher, família e `provider_responded_at`). `fetcher-orchestrator-api`: `POST /internal/v1/fetchers/selection` (`{category, family?, tried}`; 200 com fetcher, timeout, rate limit e retry, ou 204). `checkout`: `GET /internal/v1/gateways/cartao?exclude=` e `POST /internal/v1/checkout` (`{order_id, protocol_id, attempt_id, amount, method, installments?, card_token?, gateway?, resend?}`, que responde `{status: APPROVED|DECLINED|PENDING_PIX|GATEWAY_UNAVAILABLE, gateway, gateway_payment_id?, pix_code?, expires_at?, next_gateway?, reason?}`); `GET /internal/v1/checkout/{attempt_id}?method=&gateway=` consulta a cobrança sem cobrar (mesma resposta, com `reason` `charge_not_found` ou `payment_outcome_unknown` quando não há cobrança confirmada).

**Estados.**

- Pedido: `AGUARDANDO_PAGAMENTO` → `RECUSADO` | `EXPIRADO` | `EM_LIQUIDACAO`; `EXPIRADO` → `EM_LIQUIDACAO` (PIX pago depois, débito livre) ou `PENDENCIA_MANUAL` (débito já em outro pedido); `EM_LIQUIDACAO` → `LIQUIDADO` | `PENDENCIA_MANUAL`. Chargeback grava `chargeback_at` e não muda o estado.
- Item: `PENDENTE` → `GERANDO_BOLETO` → `PRONTO` → `LIQUIDANDO` → `LIQUIDADO`; `GERANDO_BOLETO` e `LIQUIDANDO` podem ir para `AGENDADO` ou `MANUAL`; `AGENDADO` volta para `GERANDO_BOLETO` (sem boleto) ou `PRONTO` (com boleto).
- Consulta: `PENDENTE` → `CONCLUIDA` | `ERRO`.

**Valores padrão** (guardados em tabela de configuração do dono, com o padrão no código):

| Configuração | Padrão | Dono |
|---|---|---|
| Juros IPVA (por dia) / teto / juros MULTA (por dia) | 0,0033 / 0,20 / 0,01 | `debts-search-api` |
| TTL do cache da placa / prazo da busca | 1500 s / 300 s | `debts-search-api` |
| Tolerância da notificação / intervalo da varredura | 10 s / 2 s (constante no código) | `debts-search-api` |
| Validade da consulta (maior que o TTL) | 1800 s | `payments-api` |
| Desconto PIX / juros do cartão / máximo de parcelas | 0,05 / 0,025 / 12 | `payments-api` |
| Expiração do pedido | 30 min | `payments-api` |
| Tentativas de boleto e de liquidação / espera entre elas | 5 / 30 s, 2 min, 10 min, 30 min | `payments-api` |
| Provedor A / B: prioridade, peso, rate limit | 1 / 2, 1, 120 por minuto | `fetcher-orchestrator-api` |
| Timeout do provedor: consulta de débitos / boleto | 120 s / 3 s | `fetcher-orchestrator-api` |
| Tentativas / backoff base, máximo e jitter | 2 / 200 ms, 1 s, 100 ms (timeout não é repetido na consulta de débitos) | `fetcher-orchestrator-api` |
| Cliente HTTP dos provedores: timeout de segurança / conexão | 180 s / 5 s | `fetch-strategies` |
| Prazo do workflow: consulta de débitos / boleto | 150 s / 30 s | `fetch-strategies` |
| Prefetch do worker (`RABBITMQ_PREFETCH_COUNT`) | 50 | `infrastructure` (Compose) |
| Circuit breaker: falhas seguidas / aberto / sondas | 3 / 30 s / 1 | biblioteca comum |
| Rate limit por IP: API / webhooks | 120 / 600 por minuto | `api-gateway` (variável de ambiente) |
| Polling do frontend | 2 s | `frontend-web` |

Os prazos se encaixam: cliente HTTP (180 s) > chamada ao provedor (120 s); prazo do workflow (150 s) > 120 s, para o próximo provedor ainda poder ser tentado; prazo da busca (300 s) > pior caso de dois provedores lentos (cerca de 240 s). A configuração já gravada no banco **não** é sobrescrita pelos novos padrões (ver [Dados](#dados)).

### Decisões da primeira entrega

Decisões tomadas durante a implementação. O código é a fonte da verdade; se algo mudar, atualize esta tabela.

| # | Decisão |
|---|---|
| 1 | O código comum fica num repositório próprio, o `vehicle-debts-common`. |
| 2 | A simulação do cartão devolve todas as parcelas, de 1x ao máximo (12x). |
| 3 | O mesmo débito (placa, tipo, vencimento e valor original) não pode estar em dois pedidos ativos ou pagos (409). Pedidos `RECUSADO` e `EXPIRADO` liberam o débito. |
| 4 | `REFERENCE_DATE` fixa só a data de negócio (ver [Regras gerais](#requisitos-principais)). |
| 5 | RabbitMQ 4.4 com filas `quorum` e entrega agendada nativa (`x-opt-delivery-time`), sem o plugin `delayed message exchange`, arquivado e incompatível com o RabbitMQ 4.3+. |
| 6 | O frontend tokeniza o cartão direto no gateway, mas os mocks ficam na rede interna. Por isso um app só de tokenização, no mesmo container `mock-providers`, é publicado em `127.0.0.1:8091`; o resto segue interno, na `8090`. |
| 7 | Há fallback e plano B, então há dois parceiros de cada tipo: gateways `card-a`/`card-b` e `pix-a`/`pix-b`, antifraude `primary`/`secondary` e bancos `bank-a`/`bank-b`. |
| 8 | A saída de exemplo do PDF não bate com a fórmula do cartão; vale a fórmula (`valor_base × 1,025^n / n`). |
| 9 | Estados do pedido e do item como na seção [Contratos](#contratos). |
| 10 | Valores padrão de configuração como na tabela de [Contratos](#contratos). |
| 11 | Consulta sem cache devolve HTTP 202 na hora com `{protocolo, mensagem}` (a única mudança no corpo é o campo `mensagem`) e erro dos provedores vira 502. Enquanto a busca da placa está pendente, nova consulta devolve o mesmo protocolo. |
| 12 | Se a consulta dá certo e a simulação falha, a resposta é 200 com `pagamentos: null`; o app tenta de novo pelo `GET`. |
| 13 | Dinheiro no JSON público é número com até 2 casas (convertido só na borda, então pode aparecer `1800.0`); texto nos eventos e nas chamadas internas. |
| 14 | Os mocks devolvem os débitos do PDF para qualquer placa válida; `ZZZ0000` devolve lista vazia. |
| 15 | O próximo item do pedido só começa quando o atual fica `LIQUIDADO` ou `MANUAL`: `AGENDADO` segura a fila do pedido. |
| 16 | A pasta do worker é `apps/settlement_worker` (importável em Python); o serviço do Compose segue `settlement-worker`. |
| 17 | Criar o pedido e pagar é uma chamada só (`POST /api/v1/pedidos`); `POST /api/v1/pedidos/{id}/pagamentos` serve só para uma nova tentativa. |
| 18 | A consulta de débitos espera um provedor lento por até 120 s antes do fallback; timeout não é repetido nessa consulta, e o boleto mantém 3 s. |
| 19 | A notificação de quem saiu da página é decidida no servidor (resultado não entregue em 10 s) e hoje é só um log; e-mail e push dependem de login e contato (melhorias futuras). |
| 20 | O boleto é pedido e conferido no valor atualizado do item (`updated_amount`, com juros). Se o boleto sai com outro valor, o item vai para `MANUAL` (`bill_amount_changed`, log `bill_amount_mismatch` em WARNING) e não é liquidado. |
| 21 | As cobranças de PIX e de cartão levam `external_reference` = `<protocol_id>:<trace_id>`. O gateway devolve o valor no webhook, que entra na mesma jornada. Se o campo faltar, o webhook é aceito do mesmo jeito. |

### Limitações conhecidas

Registradas com honestidade; as melhorias estão em [Melhorias futuras](README.md#melhorias-futuras).

- **Outbox e inbox nunca são limpos:** as linhas publicadas ficam nas tabelas (`published_at`), que só crescem. A limpeza periódica é melhoria futura.
- **Rate limit por IP no Docker Desktop:** o gateway conta o IP do socket (nunca o `X-Forwarded-For`) e, no Docker Desktop, todo o tráfego do navegador pode chegar com o IP da ponte do Docker. Na prática o limite vale para a máquina inteira.
- **Pagamento sem resposta:** quando o checkout ou o gateway não responde, a tentativa fica `PENDENTE` e o `payments-api` consulta a cobrança, sem cobrar, até ter a resposta (a partir de 60 s, com intervalos de até 10 min). Enquanto isso o pedido não expira nem aceita outro pagamento. Se o gateway ficar fora por muito tempo, o pedido segue aguardando; conciliação manual e estorno dependem do backoffice (melhorias futuras).
- **Sondas do circuit breaker por réplica:** a reserva da sonda do estado meio aberto do orquestrador é por réplica; com N réplicas pode haver até N sondas.
- **Resposta sempre imediata:** nenhuma rota espera o resultado do provedor. A consulta responde 202 na hora e o app acompanha o protocolo a cada 2 s.
- **Protocolo compartilhado:** duas pessoas que pesquisam a mesma placa com a busca pendente recebem o mesmo protocolo. A busca é notificada uma vez e basta uma leitura para contar como entregue; se uma pessoa vê o resultado, a outra não é notificada. Aceito sem login; rever ao coletar e-mail ou push.
- **Busca lenta ou worker reiniciado:** se o worker reinicia no meio de uma busca, a reentrega recomeça e pode passar de 300 s; a busca vira `ERRO` e o usuário tenta de novo. Se o provedor erra perto dos 120 s e o retry demora outros 120 s, o prazo de 150 s passa e o próximo provedor não é tentado; a busca vira `ERRO` (caso raro).
- **Pagamento de protocolo antigo:** o protocolo devolve os débitos a qualquer momento, mas o pagamento continua limitado a 30 min depois da resposta do provedor.
- **Sem autenticação:** quem tem o protocolo ou o id do pedido vê os dados. O limite de requisições é só por IP.
- **Rate limit dos fetchers dividido por pod,** em memória (ver o [AGENTS.md do fetch-strategies](https://github.com/TicoSmartSolutions/fetch-strategies/blob/main/AGENTS.md#rate-limit)).

### Dados

| Banco | O que guarda |
|---|---|
| PostgreSQL | Único banco da primeira entrega. Cada API tem seu schema e não lê tabela de outra API. Guarda o protocolo idempotente (código que impede repetir a mesma operação), buscas, débitos, pedidos, itens, status, `trace_id` (em `search.protocols` há `id` e `trace_id`, um leva ao outro) e a tabela outbox (eventos a publicar); as respostas brutas dos provedores, em JSONB, ligadas à busca ou ao item; e as configurações (parâmetros de cálculo, prazo do cache, validade da consulta, configuração dos fetchers e estado do circuit breaker). Acesso pelo SQLAlchemy (ORM). |
| Redis | Usado somente como cache: resultado da consulta por placa, com prazo de validade (TTL) configurado no PostgreSQL, e o contador de rate limit do `api-gateway`. |

**Tabelas sem migrations:** na primeira entrega não há sistema de migrations. Cada API cria o próprio schema e as tabelas na subida, a partir dos modelos do SQLAlchemy (`create_all`), e grava a configuração padrão que faltar. Mudar uma tabela que já existe exige recriar o banco local. Migrations (ex.: Alembic) são melhoria futura.

**Atenção ao atualizar um ambiente local antigo:** a consulta assíncrona adicionou colunas (`delivered_at` e `notified_at`) e um índice na tabela de buscas, e mudou os padrões de configuração (cache 1500 s, prazo da busca 300 s, timeout de 120 s na consulta de débitos). O `create_all` não altera tabela existente e a configuração já gravada não é sobrescrita; sem recriar o banco, o serviço falha por coluna ausente e os valores antigos continuam. Recrie com `docker compose -f infrastructure/local/docker-compose.yml down -v`, que **apaga todos os dados locais** (banco e filas).

Os logs de negócio não são guardados em banco: vão só para a saída padrão, em JSON. Banco NoSQL para logs, GCS para arquivos grandes e BigQuery para histórico são melhorias futuras.

### Observabilidade

- **Um `trace_id` por jornada:** a jornada vai da consulta ao pagamento, aos boletos e à liquidação. O `trace_id` (código que acompanha o pedido em todos os serviços) é **só para desenvolvedores**. O **protocolo (`protocol_id`) é o identificador do usuário final**. São valores independentes, e um leva ao outro: as linhas de log trazem os dois e a tabela `search.protocols` tem `id` e `trace_id`. O código é próprio, sem biblioteca de tracing.
- **Como a jornada é formada:** o `trace_id` da jornada é o da requisição que criou o protocolo. As requisições e mensagens seguintes entram nele (`join_journey` e `join_from_response`, na `vehicle-debts-common`). Entre serviços, o `trace_id` vai no `traceparent` (padrão W3C) e o protocolo no `X-Protocol-Id` (só nas chamadas a APIs internas nossas; parceiros recebem o `traceparent`, nunca o protocolo); nas filas, os dois vão nos headers da mensagem no RabbitMQ. A borda pública (`api-gateway`) **ignora** o `traceparent` e o `X-Protocol-Id` que chegam de fora. Os webhooks dos gateways entram na jornada pelo `external_reference` da cobrança.
- **Antes de entrar na jornada:** as linhas de log têm um `trace_id` provisório, ligado à jornada pelo campo `request_trace_id`. Requisições sem protocolo (consulta do gateway de cartão, requisição rejeitada, rota desconhecida) mantêm o próprio `trace_id`.
- **Resposta vinda do cache:** abre uma jornada nova. O log `search_answered` traz `origin_protocol_id` e `origin_trace_id`, para seguir a busca original.
- **Log estruturado** em JSON, na saída padrão, com campos padrão: `trace_id`, `protocol_id`, `request_trace_id`, `fetcher`, `gateway`, `bank`, `attempt`. Filtrando os logs pelo `trace_id` ou pelo protocolo, dá para seguir toda a jornada: consulta, fetchers tentados, cobrança e liquidação. Dados pessoais e de cartão são mascarados (LGPD). O aviso de resultado não entregue é o log `search_notification` da `debts-search-api` (placa mascarada).
- **Melhoria futura:** traces com OpenTelemetry e Jaeger, métricas técnicas e de negócio e alertas (ver [Melhorias futuras](README.md#melhorias-futuras)). Por usar o `traceparent`, o OpenTelemetry aproveita o `trace_id` da jornada que já existe.

### Confiabilidade

- **Idempotência:** chave por protocolo e por item em toda chamada externa (`attempt_id` na cobrança, `item_id` na liquidação). Os consumidores ignoram mensagens repetidas. Dinheiro pago nunca é cobrado nem pago duas vezes: resultado incerto é consultado pela chave antes de qualquer nova tentativa.
- **Outbox:** o evento é gravado na mesma transação que o status e publicado depois, para nada se perder entre o banco e a fila. A entrega é *at-least-once*, então todo consumidor usa o **inbox** (grava o `event_id` na mesma transação do efeito). As linhas de outbox e inbox ainda não são apagadas (ver [Limitações conhecidas](#limitações-conhecidas)).
- **Retry em dois níveis:** retry curto no executor (segundos, com backoff e variação aleatória, dentro do prazo da operação) e reagendamento longo na API dona (ex.: próximo horário bancário), com entrega agendada pelo `Scheduler` (mensagem com atraso no RabbitMQ). Na consulta de débitos o timeout não é repetido (ver [Troca de provedor](#fluxos)).
- **Fallback com circuit breaker** em fetchers, gateways (só falha técnica) e bancos liquidantes.
- **Bulkhead:** checkout separado da liquidação e pool de conexões por parceiro.
- **Ordem e exclusividade:** a distribuição por hash do protocolo, com um consumidor ativo por fila, liquida um item por vez em cada pedido. Isso substitui o "esperar 10 segundos e reenviar".
- **Segredos** num arquivo `.env` fora do Git, com um `.env.example` versionado.

### Desempenho

- **Cache** da consulta no Redis (placa por 25 min) e reaproveitamento da busca em andamento para a mesma placa (a nova consulta recebe o mesmo protocolo).
- **Worker de consulta:** o `fetch-strategies` processa até 50 mensagens ao mesmo tempo (prefetch), para buscas lentas (até 120 s) não travarem a fila.
- **Configuração em memória** nas APIs e no orquestrador, com atualização periódica.
- **Fora do caminho do cliente:** os resultados dos fetchers vão por fila.

### A validar

Nenhum ponto em aberto no momento. Os pontos de cada serviço ficam no `AGENTS.md` dele.

### Relacionados

- [README.md](README.md): como rodar, decisões técnicas, trade-offs e melhorias futuras.
- [docs/task.pdf](docs/task.pdf): requisitos principais (teste técnico).
- [docs/debitos-veiculares.md](docs/debitos-veiculares.md): regras por UF, fontes, gateways e liquidação (referência para as melhorias futuras).
- [design-patterns.instructions.md](.github/instructions/design-patterns.instructions.md): guia de padrões de projeto.
- `AGENTS.md` de cada serviço: links na tabela [Serviços](#serviços).
