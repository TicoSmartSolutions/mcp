# Débitos veiculares

## Resumo

Plataforma para consultar e pagar débitos veiculares (IPVA e multas). O cliente informa a placa, vê os débitos com juros por atraso, simula o pagamento (PIX com desconto ou cartão em até 12x), escolhe o que pagar (tudo, só o IPVA ou só as multas) e paga. Depois, a empresa paga o órgão pelo cliente. Esse último passo é a **liquidação**.

É a solução do teste técnico descrito em [docs/task.pdf](docs/task.pdf). Os provedores de consulta e de pagamento (gateways, antifraude e bancos) são **simulados** (mocks): servem para rodar o fluxo completo, sem contrato nem custo com parceiros reais.

Este repositório (`mcp`) também guarda a organização de IA do projeto: a arquitetura global no [AGENTS.md](AGENTS.md) e os agentes, skills e instruções em [.github/](.github/).

> **Situação:** arquitetura **planejada**. Os repositórios dos serviços ainda estão vazios, então os passos de [Como rodar](#como-rodar) são os previstos.

## Serviços

| Repositório | Papel |
|---|---|
| `frontend-web` | Telas para consultar, simular e pagar (React). |
| `api-gateway` | Porta única das APIs. Junta a consulta e a simulação numa resposta só. |
| `debts-search-api` | Dona da consulta: protocolo, débitos e juros por atraso. |
| `payments-api` | Dona do pedido: simulação, cobrança e liquidação de cada débito. |
| `fetcher-orchestrator-api` | Escolhe o provedor de consulta e a política de retry, com fallback. |
| `fetch-strategies` | Executa a consulta e o boleto nos provedores simulados (Provedor A em JSON e Provedor B em XML). |
| `payment-strategies` | Executa o antifraude, a cobrança e a liquidação nos parceiros simulados. |
| `infrastructure` | Sobe tudo na máquina com Docker Compose. |

Os detalhes de cada um ficam no `AGENTS.md` do próprio repositório. O `backoffice-api` e a `vehicle-service-api` são propostas para depois (ver [Melhorias futuras](#melhorias-futuras)).

## Como rodar

Pré-requisitos: Git, Docker e Docker Compose.

1. Clone todos os repositórios lado a lado, na mesma pasta ou workspace.
2. Copie `infrastructure/local/.env.example` para `infrastructure/local/.env`.
3. Suba o ambiente com `docker compose -f infrastructure/local/docker-compose.yml up --build`. Sobem os serviços, o RabbitMQ, o PostgreSQL, o Redis e os provedores simulados. Na subida, cada API cria as próprias tabelas.
4. Consulte uma placa pelo `frontend-web` ou direto no `api-gateway`, com o corpo `{"placa": "ABC1234"}`.
5. Para ver o fallback, ligue no `.env` a falha simulada de um provedor (demora acima do timeout ou indisponibilidade) e consulte de novo.

Testes: cada repositório roda os seus testes automatizados. Os números do [task.pdf](docs/task.pdf) são os testes de aceitação, com a data fixa de 2024-05-10.

## Decisões técnicas

- **Entrada só com a placa**, como no teste: `{"placa": "ABC1234"}`.
- **APIs guardam o estado e executores só integram.** As APIs (`*-api`) são donas dos dados e decidem o próximo passo. Os executores (`*-strategies`) falam com os provedores e não guardam estado.
- **Cada provedor é um Adapter** registrado numa Factory. Um provedor novo é uma classe nova, sem mexer no resto.
- **Fallback entre provedores:** o `fetcher-orchestrator-api` devolve o próximo provedor quando um falha, com retry, timeout e circuit breaker (desliga por um tempo o provedor que está falhando).
- **Regras de negócio isoladas:** juros na `debts-search-api` e pagamento na `payments-api`, cada regra como uma Strategy.
- **Data de referência por relógio injetável**, nunca a data do sistema direto. Nos testes, 2024-05-10.
- **Dinheiro em decimal**, com 2 casas e arredondamento "meio para cima".
- **Filas com RabbitMQ**, outbox (grava o evento junto com o status, para não perder nenhum dos dois) e idempotência (processar de novo nunca cobra nem paga duas vezes).
- **Um banco só por enquanto:** PostgreSQL, com um schema por API, inclusive para configurações e respostas brutas dos provedores (em JSONB). O Redis é só cache e contador de rate limit.
- **SQLAlchemy como ORM**, sem migrations: cada API cria as tabelas na subida, a partir dos modelos.
- **Configuração com valor padrão:** taxas, desconto do PIX e parcelas ficam numa tabela de configuração. Sem configuração, valem os valores do teste.
- **Observabilidade:** logs estruturados em JSON, com o `trace_id` passando por HTTP (cabeçalho `traceparent`) e pelas filas. Traces, métricas e alertas ficam para depois.

### Padrões de projeto

| Padrão | Onde | Para quê |
|---|---|---|
| **Adapter** | `fetch-strategies` e `payment-strategies` | Cada provedor tem um formato; o Adapter traduz para o formato único. |
| **Factory** com registro | Provedores, gateways e bancos | Criar o Adapter pelo nome, sem `if` espalhado. |
| **Abstract Factory** | `fetch-strategies` | A consulta e o boleto de um débito vêm da mesma família de provedor. |
| **Strategy** | Juros (IPVA e multa), formas de pagamento (PIX e cartão) e opções (total, só IPVA, só multas) | Uma regra nova é uma classe nova. |
| **Decorator** | Toda chamada externa | Timeout, retry, circuit breaker e log com `trace_id` sem repetir código. |
| **Chain of Responsibility** | Escolha do provedor, antifraude, verificações da liquidação e middlewares do `api-gateway` | Etapas em sequência, cada uma podendo parar o fluxo. |
| **Template Method** | Fluxo de consulta e de boleto | Os passos são fixos; só o provedor muda. |
| **State** | Status da consulta, do pedido, de cada item e do circuit breaker | Só as transições permitidas acontecem. |
| **Observer** | Mudanças de status | Os logs reagem sem acoplar quem muda o status; no futuro, as métricas entram do mesmo jeito. |
| **Command** | Boleto e liquidação | Pedidos que podem ser enfileirados e reagendados. |
| **Facade** | Um serviço por caso de uso | Rotas finas. |
| **Proxy** | Cache da consulta e configuração em memória | Evitar ir ao banco ou ao provedor a cada pedido. |
| **Aggregator** | `api-gateway` | Juntar consulta e simulação numa resposta só. |
| **Port + Adapter** | Filas (`MessageBus`) e agendamento (`Scheduler`) | Trocar o RabbitMQ por Pub/Sub e Cloud Tasks sem mudar regra de negócio. |
| **Outbox** | APIs | Gravar o status e publicar o evento sem perder nenhum dos dois. |

## Trade-offs

| Escolha | Ganho | Custo |
|---|---|---|
| Vários serviços e filas, em vez de um serviço só | Mostra isolamento, extensibilidade e fallback como num sistema real | Mais peças para subir e entender; compensado por subir tudo com um comando |
| Consulta por fila, com protocolo e long polling (espera de alguns segundos pela resposta) | Provedor lento não trava a API | O app às vezes recebe só o protocolo e precisa acompanhar. Futuramente teremos um banco real time para isso. Ex (firestore) |
| Acompanhar o protocolo e o pedido perguntando de tempos em tempos (polling) | Sem serviços de terceiros | Mais chamadas e atraso de alguns segundos para ver o status novo. Futuramente teremos um banco real time para isso. Ex (firestore e push) |
| Tudo no PostgreSQL, inclusive respostas brutas em JSONB | Um banco só para subir, fazer backup e consultar | Tabelas crescem com respostas grandes; Futuramente essas respostas vão ficar em arquivos no GCS e armazenar o path em banco NoSQL junto com as configurações, o postgreSQL vai ficar somente com dados transacionais. |
| SQLAlchemy criando as tabelas na subida, sem migrations | Menos peças e nada para rodar antes de subir | Mudar uma tabela que já existe exige recriar o banco local. Futuramente teremos migrations com o Alembic. |
| Só logs com `trace_id`, sem OpenTelemetry, Jaeger nem métricas | Menos peças para subir | Seguir a jornada é filtrar logs, sem gráfico do trace, painel nem alerta. Está definido em melhorias futuras. |
| Só RabbitMQ, sem nuvem | Roda inteiro na máquina, sem conta no GCP | Não há ambiente de produção; as interfaces já permitem trocar por Pub/Sub. Melhorias futuras. |
| Provedores simulados | Fluxo completo, com falhas controladas, sem contrato nem custo | Não valida o comportamento real de DETRANs, gateways e bancos |
| Rate limit dos fetchers dividido por pod, em memória | Sem contador compartilhado nem chamada extra a cada consulta | Um pod pode desistir de um provedor com cota sobrando em outro pod, e o número de pods precisa ser informado. Futuramente teremos o rate limit compartilhado no Redis. |
| Mesmas regras para todo o país | Simples e fiel ao teste | Não trata as regras de cada estado separadamente. |
| Três opções de pagamento fixas | Fiel ao teste e sem regras de dependência entre débitos | O cliente não escolhe débito por débito |
| Sem autenticação | Fiel ao teste (não é necessária) | Quem tem o protocolo vê a consulta; o rate limit é só por IP. Melhorias futuras com autenticação usando Firebase Auth. |
| Cartão calculado pela fórmula do teste | Segue a regra escrita (2,5% ao mês, composto) | Os valores diferem da saída de exemplo do PDF (ex.: `TOTAL` em 6x dá 455,36, e o exemplo mostra 417,81), que não bate com nenhum modelo de juros de 2,5% |

## Melhorias futuras

Fora do escopo da primeira entrega.

### Produto

- **Autenticação no frontend:** cadastro e login pelo Firebase Authentication. O `api-gateway` confere o token de login, o protocolo e o pedido ficam ligados ao usuário e o rate limit passa a ser também por usuário.
- **PWA (site instalável no celular):** instalação com ícone na tela inicial, convite de instalação (Android e iPhone) e funcionamento básico sem internet.
- **Avisos em tempo real:** consulta pronta, pagamento confirmado e débito liquidado, pelo Firestore com o app aberto e por push (Firebase Cloud Messaging) com o app fechado. Substitui o polling.
- **E-mail** de avisos ao cliente (depende do login para ter o e-mail).
- **Escolha livre dos débitos**, além das três opções fixas, respeitando as regras de seleção de cada estado.
- **Backoffice** (`backoffice-api`): painel interno com login do time (SSO), linha do tempo do protocolo, fila manual, revisão manual do antifraude, estorno, liquidação manual, reprocessamento de item, reprocessamento das DLQs (filas de mensagens com erro), conciliação com gateways e bancos e edição das configurações. A proposta está no [AGENTS.md dele](https://github.com/TicoSmartSolutions/backoffice-api/blob/main/AGENTS.md).
- **Serviços do veículo** (ex.: CRLV), na `vehicle-service-api`. A proposta está no [AGENTS.md dela](https://github.com/TicoSmartSolutions/vehicle-service-api/blob/main/AGENTS.md). Antes de entrar, falta definir de onde vêm o valor do serviço e o fetcher que gera o boleto da taxa ao órgão, já que a busca nas fontes só roda depois do pagamento.
- **Pagamento combinado** (ex.: PIX + cartão ou vários cartões): o pedido teria várias partes de pagamento, e a falha de uma cancelaria ou estornaria as outras.

### Regras por estado

- **UF na entrada** (`{"placa": "ABC1234", "uf": "SP"}`), com fontes e regras de cada estado.
- **Regras de seleção por UF:** débitos exclusivos (ex.: IPVA à vista ou parcelado), dependências (ex.: licenciamento só depois das multas) e débitos ocultos.
- **Outros tipos de débito:** licenciamento, DPVAT, dívida ativa, taxas e multas federais (DNIT).
- **Exceções de liquidação:** código de barras que já vem na consulta (ex.: SC) e pagamento pelo RENAVAM, sem boleto (ex.: Banco do Brasil em MS).
- **Deploy por grupo de UFs**, para um estado com problema não derrubar os outros.

A referência dessas regras está em [docs/debitos-veiculares.md](docs/debitos-veiculares.md).

### Integrações reais

- **Fontes de consulta e de boleto:** DETRANs, SEFAZ, bancos, WDAPI e scrapers, com quebra de captcha, proxy residencial e enriquecimento dos dados do veículo.
- **Gateways de pagamento** (ex.: Getnet, Adyen, Mercado Pago), com tokenização do cartão no SDK real de cada um.
- **Antifraude** (ex.: Cybersource, Konduto), listas internas de bloqueio e revisão manual, com captura ou cancelamento do cartão após a decisão do time.
- **Bancos liquidantes**, com horário bancário, saldo e plano B reais.

### Dados

- **Banco NoSQL** (Firestore ou MongoDB) para os logs de negócio, que hoje não são guardados, e para configurações flexíveis.
- **Arquivos grandes no Cloud Storage (GCS):** as respostas brutas dos provedores viram arquivos JSON, e o PostgreSQL ou MongoDB guarda só o caminho (path) de cada arquivo.
- **BigQuery** com o histórico permanente dos eventos, para análise e conciliação.
- **Migrations** do banco (ex.: Alembic, que trabalha com o SQLAlchemy), para mudar as tabelas sem recriar o banco.

### Observabilidade

- **Traces com OpenTelemetry e Jaeger:** cada chamada HTTP e cada mensagem vira um trecho (span) do trace, para ver a jornada inteira num gráfico. Usa o `trace_id` que já passa pelo cabeçalho `traceparent`.
- **Métricas técnicas** por fetcher, gateway e banco: volume, taxa de erro e tempo de resposta.
- **Métricas de negócio:** sucesso da consulta, aprovação por gateway e forma de pagamento, decisões do antifraude, tempo até liquidar, itens por status e itens em manual.
- **Alertas** com metas de nível de serviço (SLO): queda de sucesso da consulta, circuit breaker aberto, nenhum fetcher disponível, DLQ com mensagens e item pendente de liquidação há muito tempo.
- **Frontend:** erros no Firebase Crashlytics para web (com o `trace_id` da última chamada), tempo de carregamento no Firebase Performance Monitoring e funil no Google Analytics for Firebase (consulta feita, simulação vista, pagamento iniciado e aprovado). O Crashlytics para web ainda está em prévia pública.

### Infraestrutura e entrega

- **Pub/Sub e Cloud Tasks** no lugar do RabbitMQ em produção, com novos Adapters de `MessageBus` e `Scheduler`.
- **Infraestrutura como código** com Terraform no GCP: Load Balancer com Cloud Armor, PostgreSQL gerenciado, Memorystore for Redis, Secret Manager e Firebase Hosting para o `frontend-web`.
- **Kubernetes no GKE:** um deploy por serviço, escalando pelo tamanho da fila, outra opção é o Cloud Run.
- **CI/CD no GitHub Actions:** testes e build a cada pull request e deploy a cada merge na `main`, com autenticação no GCP por Workload Identity Federation (sem chave guardada no GitHub). Falta definir quantos ambientes além de produção (ex.: homologação).
- **Rate limit compartilhado dos fetchers no Redis (Memorystore):** resolve a limitação da divisão fixa por pod do `fetch-strategies` (cota sobrando num pod enquanto outro desiste do provedor, e o número de pods mudando com o autoscaling).
  - Um balde de fichas (token bucket) por fetcher no Redis, que vale para todos os pods juntos, sem dividir por pod e sem precisar saber quantos pods existem.
  - Tirar fichas é uma operação atômica (script Lua no Redis): repõe as fichas pelo tempo que passou e tira as pedidas, de uma vez, sem dois pods pegarem a mesma ficha.
  - Para não ir ao Redis a cada chamada, o pod reserva um lote pequeno (ex.: 5 fichas) e usa em memória. Ficha não usada em poucos segundos é descartada, para não prender cota.
  - Exemplo com 120 chamadas por minuto e 4 pods: num pico só no pod 1, ele usa as 120 sozinho; com tráfego nos 4, eles dividem as mesmas 120. Nunca passa do limite.
  - Se o Redis cair, o pod volta para a divisão fixa em memória de hoje, com o número de pods lido do autoscaling do Kubernetes. Fica mais conservador, mas a consulta não para.
  - Custo: uma chamada ao Redis a cada lote (cerca de 1 ms na mesma região) e o `fetch-strategies` passa a depender do Redis.

## Relacionados

- [docs/task.pdf](docs/task.pdf): requisitos do teste técnico.
- [AGENTS.md](AGENTS.md): arquitetura global, eventos e regras comuns.
- [docs/debitos-veiculares.md](docs/debitos-veiculares.md): regras por estado, fontes, gateways e liquidação (referência para as melhorias futuras).
