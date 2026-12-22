# Agentes MCP

## Arquitetura

### Resumo

Plataforma para consultar, parcelar e pagar débitos veiculares (multas, IPVA, licenciamento etc.). O cliente consulta os débitos do veículo, escolhe o que pagar, paga a empresa (cartão ou PIX) e a empresa paga o órgão ou o banco por ele. Esse último passo é a **liquidação**.

Este documento trata só do que é comum a todos os serviços: como eles se comunicam, os eventos, os dados e as regras de observabilidade, confiabilidade e desempenho. O detalhe de cada serviço fica no `AGENTS.md` do próprio repositório (veja [Serviços](#serviços)).

Esta é a arquitetura **planejada**: os repositórios ainda estão vazios. As regras de cada estado, fonte e gateway estão em [docs/debitos-veiculares.md](docs/debitos-veiculares.md). Os padrões de projeto seguem [design-patterns.instructions.md](.github/instructions/design-patterns.instructions.md).

### Princípios

1. **As APIs guardam o estado e os executores só integram.** As APIs são donas dos dados e decidem o próximo passo. Os executores (`*-strategies`) falam com DETRANs, bancos e gateways, não guardam estado e não conversam entre si.
2. **Cada integração é um Adapter.** Uma nova fonte, gateway ou banco é uma classe nova registrada numa Factory, sem mexer no resto (princípio aberto/fechado).
3. **Trabalho demorado vai por fila, com idempotência.** Uma mensagem pode chegar mais de uma vez; processar de novo nunca pode cobrar ou pagar duas vezes.
4. **Toda chamada externa tem timeout, retry, circuit breaker, log, métrica e trace.** Esses cuidados são aplicados por Decorator, para nenhuma integração ficar sem eles.
5. **Dinheiro pago nunca some.** O pagamento do cliente não é desfeito quando a liquidação falha. Falha definitiva vai para a fila manual do backoffice, com o motivo.

### Requisitos principais

Os requisitos do teste técnico em [docs/task.pdf](docs/task.pdf) são a referência principal da implementação. O objetivo é **consultar e simular o pagamento de débitos veiculares** a partir da placa e da UF, usando vários provedores que devolvem os mesmos dados em formatos diferentes.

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
- **Explicação dos padrões** usados (Strategy, Adapter etc.) no README.

Regras gerais:

- **Entrada:** placa e UF, ex.: `{"placa": "ABC1234", "uf": "SP"}`. O teste usa só a placa, mas a UF é obrigatória porque define as fontes e as regras.
- **Data atual fixa nos testes:** 2024-05-10. O cálculo recebe a data de referência por um relógio injetável, nunca lê a data do sistema direto.
- **Dinheiro** em decimal (nunca ponto flutuante), com 2 casas e arredondamento "meio para cima" (ex.: 255,425 vira 255,43), como nos exemplos do PDF.
- **Configuração com valor padrão:** taxas de juros, desconto do PIX, juros e máximo de parcelas do cartão, rate limit e validade da consulta ficam no banco de documentos (Firestore em produção, MongoDB no ambiente local). Se não houver configuração, vale o valor padrão do código (os valores do teste).
- **Escopo da primeira entrega:** a arquitetura completa. O teste não exige banco, autenticação nem interface, mas a entrega roda todos os serviços localmente com Docker Compose (RabbitMQ, PostgreSQL, MongoDB, Redis etc.), simulando produção. Detalhes no [AGENTS.md do infrastructure](https://github.com/TicoSmartSolutions/infrastructure/blob/main/AGENTS.md).
- **Ambientes:** o código não depende de nenhum produto específico (ver [Padrões comuns](#padrões-comuns)).

  | Peça | Produção (GCP) | Local (Docker Compose) |
  |---|---|---|
  | Filas e eventos | Pub/Sub | RabbitMQ |
  | Entrega agendada | Cloud Tasks | Mensagem com atraso no RabbitMQ |
  | Banco de documentos | Firestore | MongoDB |
  | Arquivos (respostas brutas) | Cloud Storage (GCS) | Pasta local montada no container |
  | Avisos em tempo real e tokens de push do `frontend-web` | Firestore | Emulador do Firestore |
  | Push do `frontend-web` | Firebase Cloud Messaging (FCM) | Adapter que só registra o aviso no log |
  | Histórico de eventos | BigQuery | Emulador do BigQuery |
  | Infraestrutura | Terraform, GKE, Memorystore, Firebase Hosting e GitHub Actions | Docker Compose |
- **Entrega:** repositório Git com README contendo como rodar, decisões técnicas, trade-offs e melhorias futuras.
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
    clients["frontend-web<br/>(React + PWA)"]
    lb["Load Balancer<br/>+ Cloud Armor"]
    gateway["api-gateway"]

    subgraph apis["APIs (donas do estado)"]
        search["debts-search-api"]
        payments["payments-api"]
        vehicle["vehicle-service-api"]
        backoffice["backoffice-api"]
    end

    bus[["Pub/Sub<br/>comandos e eventos"]]

    subgraph workers["Executores (sem estado)"]
        fetchStrategies["fetch-strategies<br/>(1 pacote por UF)"]
        payStrategies["payment-strategies<br/>(antifraude, gateways,<br/>liquidação)"]
    end

    fetcher["fetcher-orchestrator-api"]
    sources["DETRAN, SEFAZ, bancos,<br/>WDAPI, captcha, enrichment"]
    payProviders["Gateways, antifraude,<br/>bancos liquidantes"]

    clients <-->|http| lb
    lb <-->|http| gateway
    gateway <-->|http| search & payments & vehicle & backoffice
    gateway -->|webhooks| payStrategies

    payments -->|"http (consulta)"| search
    payments <-->|"http (checkout, captura, cancelamento e estorno)"| payStrategies

    search & payments & vehicle <--> bus
    bus <--> fetchStrategies & payStrategies
    bus -->|"resultado dos fetchers"| fetcher

    fetchStrategies <-->|"http (seleção)"| fetcher
    fetchStrategies --> sources
    payStrategies --> payProviders
```

Chamadas HTTP internas que não aparecem no diagrama:

- O `backoffice-api` chama a `payments-api`, a `vehicle-service-api` e o `fetcher-orchestrator-api` para as ações internas (revisão manual do antifraude, estorno, liquidação manual, reprocessamento de serviço do veículo, configuração dos fetchers).
- A `payments-api` busca na `vehicle-service-api` os dados e o valor dos serviços do veículo (ex.: CRLV) e, se houver taxa a pagar ao órgão, a família do fetcher que gera o boleto dela. Todo pagamento passa pela `payments-api`, e toda busca é feita pelo `fetch-strategies` com o fetcher escolhido pelo `fetcher-orchestrator-api`.

Acesso a dados (no ambiente local, o Firestore vira MongoDB, o GCS vira uma pasta local e o BigQuery vira o emulador do BigQuery):

| Serviço | PostgreSQL | Firestore | Redis | GCS | BigQuery |
|---|---|---|---|---|---|
| `api-gateway` | — | — | Lê e grava (rate limit) | — | — |
| `debts-search-api` | Lê e grava | Lê e grava | Lê e grava (cache) | Grava (respostas brutas) | — |
| `payments-api` | Lê e grava | Lê e grava | — | Grava (respostas brutas do boleto) | — |
| `vehicle-service-api` | Lê e grava | Lê e grava | — | Grava (respostas brutas) | — |
| `backoffice-api` | Lê (réplica de leitura) | Lê e grava (configurações) | — | Lê | Lê |
| `fetcher-orchestrator-api` | — | Lê e grava | — | — | — |
| `payment-strategies` | — | Lê (configuração) | — | — | — |
| `fetch-strategies` | — | — | — | — | — |
| `frontend-web` | — | Lê os avisos e grava os tokens de push (só do próprio usuário) | — | — | — |
| Pub/Sub | — | — | — | — | Grava (eventos) |

### Serviços

| Serviço | Papel | Detalhes |
|---|---|---|
| `frontend-web` | Telas para consultar, simular e pagar, instalável no celular (PWA). O cartão é tokenizado no próprio frontend pelo gateway; o número do cartão não passa pelos nossos serviços. | [AGENTS.md](https://github.com/TicoSmartSolutions/frontend-web/blob/main/AGENTS.md) |
| Load Balancer + Cloud Armor | Distribui o tráfego e bloqueia ataques antes de chegarem aos serviços. | [infrastructure](https://github.com/TicoSmartSolutions/infrastructure/blob/main/AGENTS.md) |
| `api-gateway` | Porta única das APIs. Cuida de toda a segurança de entrada e cria o `trace_id`. | [AGENTS.md](https://github.com/TicoSmartSolutions/api-gateway/blob/main/AGENTS.md) |
| `debts-search-api` | Dona da consulta de débitos e do protocolo. | [AGENTS.md](https://github.com/TicoSmartSolutions/debts-search-api/blob/main/AGENTS.md) |
| `payments-api` | Dona do pedido, do pagamento e do status de cada item até a liquidação. | [AGENTS.md](https://github.com/TicoSmartSolutions/payments-api/blob/main/AGENTS.md) |
| `vehicle-service-api` | Outros serviços do veículo que não são consulta de débitos (ex.: CRLV). | [AGENTS.md](https://github.com/TicoSmartSolutions/vehicle-service-api/blob/main/AGENTS.md) |
| `backoffice-api` | Painel interno. Lê os dados, grava as configurações sem API dona e, para mudar pedidos, serviços do veículo ou fetchers, chama a API dona. | [AGENTS.md](https://github.com/TicoSmartSolutions/backoffice-api/blob/main/AGENTS.md) |
| `fetcher-orchestrator-api` | Decide qual fetcher executar e devolve o rate limit, o timeout e a política de retry. | [AGENTS.md](https://github.com/TicoSmartSolutions/fetcher-orchestrator-api/blob/main/AGENTS.md) |
| `fetch-strategies` | Executa os fetchers de consulta, de boleto e dos serviços do veículo (ex.: CRLV), com um pacote por UF. | [AGENTS.md](https://github.com/TicoSmartSolutions/fetch-strategies/blob/main/AGENTS.md) |
| `payment-strategies` | Executa antifraude, cobrança nos gateways e liquidação. | [AGENTS.md](https://github.com/TicoSmartSolutions/payment-strategies/blob/main/AGENTS.md) |
| `infrastructure` | Cria e configura a nuvem: rede, filas, bancos, segredos e observabilidade. | [AGENTS.md](https://github.com/TicoSmartSolutions/infrastructure/blob/main/AGENTS.md) |

### Padrões comuns

Cada serviço descreve seus padrões no próprio `AGENTS.md`. Estes valem para todos:

| Problema | Padrão |
|---|---|
| Cada parceiro externo tem uma API diferente | **Adapter** atrás de um contrato, criado por **Factory** com registro |
| Timeout, retry, circuit breaker, log, métrica e trace em toda chamada externa | **Decorator** |
| Rotas finas, com um serviço por caso de uso | **Facade** |
| Eventos disparam push, e-mail, métricas e auditoria sem acoplar quem publica a quem reage | **Observer** (pelo Pub/Sub) |
| Gravar o status e publicar o evento sem perder nenhum dos dois | **Outbox** |
| Usar Pub/Sub e Cloud Tasks em produção e RabbitMQ no ambiente local sem mudar o código | **Port + Adapter**: interfaces `MessageBus` (publicar e consumir) e `Scheduler` (entrega agendada). Uma **Factory** escolhe o Adapter pela variável `MESSAGE_BROKER` (`pubsub` ou `rabbitmq`). |
| Guardar arquivos no GCS em produção e numa pasta no ambiente local sem mudar o código | **Port + Adapter**: interface `FileStorage`. Uma **Factory** escolhe o Adapter pela variável `FILE_STORAGE` (`gcs` ou `local`). |
| Enviar push pelo FCM em produção e só registrar no log no ambiente local sem mudar o código | **Port + Adapter**: interface `PushSender`. Uma **Factory** escolhe o Adapter pela variável `PUSH_SENDER` (`fcm` ou `log`). |
| Usar Firestore em produção e MongoDB no ambiente local sem mudar o código | **Port + Adapter**: um repositório por coleção, atrás da interface `DocumentStore`. Uma **Factory** escolhe o Adapter pela variável `DOCUMENT_STORE` (`firestore` ou `mongodb`). As consultas usam só o que os dois suportam: busca por chave e filtros simples por campo, sem agregações. |
| Parâmetros de cálculo configuráveis, com valor padrão no código | **Proxy** (configuração do banco de documentos em memória, com atualização periódica), que devolve o padrão quando não há configuração |

### Fluxos

Consulta de débitos:

```mermaid
sequenceDiagram
    autonumber
    actor C as Cliente
    participant G as api-gateway
    participant S as debts-search-api
    participant P as payments-api
    participant Q as Pub/Sub
    participant D as fetch-strategies (UF)
    participant F as fetcher-orchestrator-api
    participant X as Fonte externa

    C->>G: Consultar placa e UF
    G->>S: Consultar
    S->>S: Cria o protocolo do usuário
    Note over S: A cada resposta, calcula os juros e o resumo na data de referência
    alt Consulta recente no cache
        S-->>G: Protocolo, débitos, resumo e regras de seleção
    else Sem cache
        S->>S: Liga o protocolo à busca em andamento ou cria uma nova
        S->>Q: debts.search.requested (só se a busca for nova)
        Note over S: Espera alguns segundos pelo resultado (long polling)
        S-->>G: Protocolo, se o resultado ainda não chegou
        G-->>C: Protocolo
        Q->>D: Pedido da UF
        D->>F: Qual fetcher? (debt-search)
        F-->>D: Fetcher, timeout, rate limit e política de retry
        D->>X: Consulta, com retry e captcha se for scraper
        D->>Q: fetcher.results
        Note over D,F: Se falhar, pede o próximo fetcher
        D->>D: Normaliza, junta DNIT e aplica as regras da UF
        D->>Q: debts.search.completed
        Q->>S: Resultado
        S->>S: Grava e coloca no cache
        S-->>C: Aviso em tempo real (Firestore) ou push (FCM) a cada protocolo ligado à busca
        C->>G: Acompanhar o protocolo
        G->>S: Resultado
        S-->>G: Débitos, resumo e regras de seleção
    end
    G->>P: Simular (protocolo)
    P->>S: Consulta e regras de seleção
    P-->>G: Opções de pagamento
    G-->>C: Protocolo, débitos, resumo, regras de seleção e opções de pagamento
```

Pagamento e liquidação:

```mermaid
sequenceDiagram
    autonumber
    actor C as Cliente
    participant P as payments-api
    participant K as payment-strategies (checkout)
    participant Q as Pub/Sub
    participant D as fetch-strategies
    participant L as payment-strategies (liquidação)

    C->>P: Itens escolhidos e forma de pagamento (via api-gateway)
    P->>P: Valida a seleção com as regras da consulta e cria o pedido
    P->>K: Cobrar (chave de idempotência)
    K->>K: Antifraude e gateway
    K-->>P: Aprovado, recusado, em revisão ou aguardando PIX
    P-->>C: Resultado
    Note over K,P: PIX confirma depois, por webhook (payment.status_changed)
    Note over P,K: Em revisão: o cartão fica só autorizado até o backoffice aprovar (captura) ou recusar (cancela)
    loop Cada item, na ordem das dependências
        opt Item sem boleto
            P->>Q: bills.requested (UF, família do fetcher e reconsulta quente)
            Q->>D: Gera o boleto na mesma família de fetcher
            D->>Q: bills.completed
            Q->>P: Boleto
        end
        P->>Q: settlement.requested (ordering key = protocolo)
        Q->>L: Liquidar o item
        L->>L: Verificações, escolha do banco e pagamento
        L->>Q: settlement.completed
        Q->>P: Liquidado, reagendar ou manual
    end
```

Os status de cada item na liquidação estão no [AGENTS.md da payments-api](https://github.com/TicoSmartSolutions/payments-api/blob/main/AGENTS.md).

### Filas e eventos

Os nomes abaixo valem nos dois ambientes: tópicos do Pub/Sub em produção e exchanges do RabbitMQ no ambiente local. A equivalência de cada peça está no [AGENTS.md do infrastructure](https://github.com/TicoSmartSolutions/infrastructure/blob/main/AGENTS.md#ambiente-local-docker-compose).

Cada assinatura tem DLQ (fila de mensagens com erro), visível no backoffice com opção de reprocessar.

| Tópico | Publica | Consome | Observação |
|---|---|---|---|
| `debts.search.requested` | `debts-search-api` | `fetch-strategies` | Uma assinatura por UF, filtrada pelo atributo `uf` |
| `debts.search.completed` | `fetch-strategies` | `debts-search-api` | |
| `bills.requested` | `payments-api` | `fetch-strategies` | Uma assinatura por UF; leva a família do fetcher (a da consulta ou, na taxa de um serviço do veículo, a informada pela `vehicle-service-api`) e pede a reconsulta quente |
| `bills.completed` | `fetch-strategies` | `payments-api` | |
| `settlement.requested` | `payments-api` | `payment-strategies` | Ordering key = protocolo, para não liquidar dois itens do mesmo pedido ao mesmo tempo |
| `settlement.completed` | `payment-strategies` | `payments-api` | Liquidado, reagendar ou manual |
| `payment.status_changed` | `payment-strategies` | `payments-api` | Webhooks dos gateways: PIX pago, chargeback |
| `fetcher.results` | `fetch-strategies` | `fetcher-orchestrator-api` | Alimenta o circuit breaker e os pesos |
| `vehicle.service.payment_confirmed` | `payments-api` | `vehicle-service-api` | Pagamento de um serviço do veículo confirmado e, se houver taxa ao órgão, taxa já liquidada; libera a execução |
| `vehicle.service.requested` | `vehicle-service-api` | `fetch-strategies` | Uma assinatura por UF; o atributo `service` indica o serviço (ex.: `crlv`) |
| `vehicle.service.completed` | `fetch-strategies` | `vehicle-service-api` | |

Todos os eventos também vão para o BigQuery por uma assinatura de exportação. No ambiente local, um consumidor lê todas as exchanges e grava os eventos no emulador do BigQuery.

### Dados

| Banco | O que guarda |
|---|---|
| PostgreSQL | Dados transacionais recentes (até 2 anos), com partições por mês. Cada API tem seu schema e não lê tabela de outra API. Guarda o protocolo idempotente (código que impede repetir a mesma operação) ligado ao usuário, pedidos, itens, status, `trace_id` e a tabela outbox (eventos a publicar). Tem réplica de leitura para o backoffice. |
| Firestore | Banco de documentos (MongoDB no ambiente local; os avisos em tempo real usam o emulador do Firestore). Guarda o caminho (path) das respostas brutas ligado ao protocolo; logs de negócio; feature flags; configuração dos fetchers (prioridade, peso, timeout, rate limit, retry) e estado do circuit breaker; prazo do cache (TTL) e validade da consulta para o checkout; parâmetros de cálculo (juros por tipo de débito, desconto do PIX, juros e máximo de parcelas do cartão); avisos e tokens de push do `frontend-web`, lidos em tempo real; rotas de gateway, listas internas de bloqueio do antifraude e regras de banco liquidante. |
| Cloud Storage (GCS) | Respostas brutas das fontes, um arquivo JSON por tentativa, em `raw/{id}/{fetcher}-{tentativa}.json` (pasta local no ambiente local). O `id` é o da busca na consulta (que pode servir a vários protocolos), o do item no boleto e o do pedido nos serviços do veículo. O banco de documentos guarda só o caminho, ligado a cada protocolo, então o limite de 1 MiB por documento do Firestore não afeta as respostas grandes. A expiração é por regra de ciclo de vida do bucket. |
| Redis | Usado somente como cache: resultado da consulta por placa e UF, com prazo de validade (TTL) configurado no Firestore, e o contador de rate limit do `api-gateway`. |
| BigQuery | Histórico permanente das transações e protocolos, para análise e conciliação. Recebe os eventos pela assinatura do Pub/Sub (no local, o emulador recebe pelo consumidor do RabbitMQ); as APIs não gravam direto nele. |

### Observabilidade

- **Trace de ponta a ponta:** OpenTelemetry em HTTP e nas filas (o `trace_id` vai nos atributos da mensagem no Pub/Sub e nos headers no RabbitMQ). Com o protocolo, dá para ver toda a jornada: consulta, fetchers tentados, cobrança e liquidação.
- **Log estruturado** em JSON, com campos padrão: `trace_id`, `protocol_id`, `uf`, `fetcher`, `gateway`, `bank`, `attempt`. Dados pessoais e de cartão são mascarados (LGPD).
- **Métricas técnicas** por fetcher, captcha, gateway e banco: volume, taxa de erro e tempo de resposta.
- **Métricas de negócio:** sucesso da consulta por UF, aprovação por gateway, tempo até liquidar, itens em manual e custo de captcha.
- **Alertas** com metas de nível de serviço (SLO): queda de sucesso da consulta numa UF, circuit breaker aberto, DLQ com mensagens e item pendente de liquidação há muito tempo.
- **Linha do tempo do protocolo** no backoffice, a partir dos eventos.

### Confiabilidade

- **Idempotência:** chave por protocolo e por item em toda chamada externa. Os consumidores ignoram mensagens repetidas.
- **Outbox:** o evento é gravado na mesma transação que o status e publicado depois, para nada se perder entre o banco e a fila.
- **Retry em dois níveis:** retry curto no executor (segundos, com backoff e variação aleatória, dentro do prazo da operação) e reagendamento longo na API dona (ex.: próximo horário bancário), com entrega agendada pelo `Scheduler` (Cloud Tasks em produção, mensagem com atraso no RabbitMQ no ambiente local).
- **Fallback com circuit breaker** em fetchers, captchas, gateways (só falha técnica) e bancos liquidantes.
- **Bulkhead:** deploys separados por grupo de UFs, checkout separado da liquidação e pool de conexões por parceiro.
- **Ordem e exclusividade:** a ordering key por protocolo evita liquidar itens do mesmo pedido ao mesmo tempo, e as dependências definem a ordem. Isso substitui o "esperar 10 segundos e reenviar".
- **Conciliação diária:** relatórios dos gateways contra os pedidos e extratos dos bancos contra as liquidações.
- **Segredos** no Secret Manager (em produção) e num arquivo `.env` fora do Git (no ambiente local).

### Desempenho

- **Cache** da consulta no Redis e reaproveitamento da busca em andamento para a mesma placa e UF (cada usuário recebe o seu protocolo).
- **Autoscaling** de cada deploy pelo tamanho da sua fila.
- **Configuração em memória** no orquestrador e nos executores, com atualização periódica.
- **Fora do caminho do cliente:** resultados dos fetchers e gravação no BigQuery vão por fila.

### A validar

- **Infraestrutura de produção e CI/CD:** as ferramentas estão definidas (Terraform, GKE, Firebase Hosting, Memorystore e GitHub Actions), mas os arquivos ficam para o fim. Detalhes no [AGENTS.md do infrastructure](https://github.com/TicoSmartSolutions/infrastructure/blob/main/AGENTS.md).

Os pontos de cada serviço ficam no `AGENTS.md` dele.

### Relacionados

- [docs/task.pdf](docs/task.pdf): requisitos principais (teste técnico).
- [docs/debitos-veiculares.md](docs/debitos-veiculares.md): regras de negócio por UF, fontes, gateways e liquidação.
- [design-patterns.instructions.md](.github/instructions/design-patterns.instructions.md): guia de padrões de projeto.
- `AGENTS.md` de cada serviço: links na tabela [Serviços](#serviços).
