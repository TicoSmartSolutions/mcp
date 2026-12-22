# Agentes MCP

## Arquitetura

Plataforma para consultar e pagar débitos veiculares. O usuário acessa pela web ou pelo app, o `api-gateway` protege a entrada, as APIs recebem os pedidos e o trabalho demorado segue por filas.

Esta é a arquitetura planejada. Cada serviço pode ter várias instâncias (1..N pods).

```mermaid
---
config:
  layout: dagre
---
flowchart LR
    web["Web Frontend"]
    app["App Frontend"]
    lb["Load Balancer<br/>+ Cloud Armor"]
    gateway["api-gateway"]

    subgraph apis["APIs"]
        payments["payments-api"]
        search["debts-search-api"]
        vehicle["vehicle-service-api"]
        backoffice["backoffice-api"]
    end

    subgraph queues["Filas (Pub/Sub)"]
        qPayments[["pubsub<br/>pagamentos"]]
        qSearch[["pubsub<br/>1 fila por estado"]]
        qVehicle[["pubsub<br/>1 fila por serviço"]]
    end

    subgraph workers["Executores"]
        payStrategies["payment-strategies"]
        detranStrategies["detran-strategies<br/>(SP, ..., MG - monorepo)"]
        others["Outros serviços<br/>(ex.: CRLV)"]
    end

    fetcher["fetcher-orchestrator-api"]

    subgraph data["Dados"]
        postgres[("PostgreSQL")]
        mongo[("MongoDB")]
        bigquery[("BigQuery")]
        redis[("Redis")]
    end

    web <-->|http| lb
    app <-->|http| lb
    lb <-->|http| gateway
    gateway <-->|http| payments & search & vehicle & backoffice

    payments <--> qPayments <--> payStrategies
    search <--> qSearch <--> detranStrategies
    vehicle <--> qVehicle <--> others

    payStrategies <-->|"http (reconsulta quente)"| detranStrategies
    detranStrategies <-->|"http (fetcher e resultado)"| fetcher

    payments <-.-> postgres
    payments <-.-> mongo
    payments <-.-> bigquery

    search <-.-> postgres
    search <-.-> mongo
    search <-.-> bigquery
    search <-.-> redis

    vehicle <-.-> postgres
    vehicle <-.-> mongo
    vehicle <-.-> bigquery

    backoffice <-.-> postgres
    backoffice <-.-> mongo
    backoffice <-.-> bigquery

    mongo <-.-> fetcher
```

Linha cheia é comunicação entre serviços. Linha pontilhada é acesso a dados.

### Entrada

| Componente | Responsabilidade |
|---|---|
| Web Frontend e App Frontend | Telas que o usuário usa para consultar e pagar. |
| Load Balancer + Cloud Armor | Distribui o tráfego e bloqueia ataques antes de chegarem aos serviços. |
| `api-gateway` | Porta única das APIs. Cuida de toda a segurança de entrada: autenticação, limite de requisições (rate limit) e regras de segurança. Encaminha o pedido para a API certa. |

### APIs

| Componente | Responsabilidade |
|---|---|
| `payments-api` | Tudo relacionado a pagamentos. |
| `debts-search-api` | Pesquisa de débitos veiculares. |
| `vehicle-service-api` | Outros serviços do veículo que não são consulta de débitos (ex.: CRLV, o documento anual do veículo). |
| `backoffice-api` | Fluxos internos da empresa: acompanhar a operação e o negócio pelo protocolo, conciliar o financeiro e facilitar estornos. |

### Executores

| Componente | Responsabilidade |
|---|---|
| `payment-strategies` | Executa os pagamentos recebidos pela fila. Pode pedir ao `detran-strategies` uma nova consulta do débito na hora (reconsulta quente). Se o pagamento falhar, envia para uma DLQ (fila de erros), visível imediatamente no backoffice. |
| `detran-strategies` | Somente executa, para cada estado, o fetcher escolhido pelo `fetcher-orchestrator-api`. Faz os retries seguindo a política recebida e informa ao orquestrador se deu certo ou falhou. |
| Outros serviços | Executam os demais serviços do veículo, cada um com sua própria fila. |

### `fetcher-orchestrator-api`

Decide qual fetcher (fornecedor ou robô de coleta) deve ser executado. Ele reúne o que antes eram três orquestradores: fetcher, captcha e enriquecimento.

Para escolher, considera:

- **Categoria** pedida: `debt-search`, `bills`, `data-enrichment` ou `captcha`.
- **Lista de prioridade** da categoria.
- **Circuit breaker**: deixa de fora, por um tempo, o fetcher que está falhando.

Junto com o fetcher escolhido, devolve o **rate limit** (quantas chamadas são permitidas), o **timeout** (tempo máximo de espera) e a **política de retry**: quantas novas tentativas fazer, com **exponential backoff** (espera cada vez maior entre elas).

O orquestrador não executa o fetcher. Ele define a política de retry, e o `detran-strategies` faz as tentativas e devolve o resultado, que alimenta o circuit breaker.

A lista de prioridade e o estado do circuit breaker ficam no MongoDB.

| Categoria | Para que serve | Exemplos de fetchers |
|---|---|---|
| `debt-search` | Buscar os débitos do veículo. | Detran, WDAPI, Bradesco, Scrapper, Sefaz, Banco do Brasil, Santander |
| `bills` | Buscar os boletos dos débitos. | Mesmos fetchers da consulta de debitos ou gera o boleto ou liquida se for um banco |
| `data-enrichment` | Completar os dados da placa antes da consulta e enriquecer os dados do veículo depois dela. | WDAPI Puxa Placa, WDAPI Nacional, DataCube, InfoCar, Senatran |
| `captcha` | Resolver o captcha nos robôs de coleta. | Anti-Captcha, 2Captcha, CapMonster, CapSolver, CaptchaAI |

### Filas e dados

| Componente | Responsabilidade |
|---|---|
| Pub/Sub | Filas que separam as APIs dos executores, para o trabalho demorado não travar o pedido do usuário. |
| PostgreSQL | Dados de transações recentes (até 2 anos). Guarda o protocolo idempotente (código que impede repetir a mesma operação), ligado ao usuário, com o status da consulta ou do pagamento e o `trace_id` (código para rastrear o pedido). Ao finalizar, o usuário é avisado por push e e-mail. |
| MongoDB | Dados que não são transações, como logs e JSONs ligados ao protocolo. Também guarda as feature flags (chaves que ligam e desligam funções) e, para o `fetcher-orchestrator-api`, a lista de prioridade e o estado do circuit breaker. |
| BigQuery | Histórico duradouro das transações e protocolos, para análise. |
| Redis | Usado somente como cache, com prazo de validade (TTL), na pesquisa de débitos. |
