# Débitos veiculares

## Resumo

Plataforma para consultar e pagar débitos veiculares (IPVA e multas). O cliente informa a placa, vê os débitos com juros por atraso, simula o pagamento (PIX com desconto ou cartão em até 12x), escolhe o que pagar (tudo, só o IPVA ou só as multas) e paga. Depois, a empresa paga o órgão pelo cliente. Esse último passo é a **liquidação**.

É a solução do teste técnico descrito em [docs/task.pdf](docs/task.pdf). Os provedores de consulta e de pagamento (gateways, antifraude e bancos) são **simulados** (mocks): servem para rodar o fluxo completo, sem contrato nem custo com parceiros reais.

Este repositório (`mcp`) também guarda a organização de IA do projeto: a arquitetura global no [AGENTS.md](AGENTS.md) e os agentes, skills e instruções em [.github/](.github/).

> **Situação:** primeira entrega **implementada**. Todos os serviços existem e sobem juntos com um comando (veja [Como rodar](#como-rodar)). Os provedores externos são simulados. O que ficou de fora está em [Melhorias futuras](#melhorias-futuras) e as limitações conhecidas estão em [Limitações conhecidas](#limitações-conhecidas).

## Serviços

| Repositório | Papel |
|---|---|
| `frontend-web` | Telas para consultar, simular e pagar (React). |
| `api-gateway` | Porta única das APIs. Junta a consulta e a simulação numa resposta só. |
| `debts-search-api` | Dona da consulta: protocolo, débitos e juros por atraso. |
| `payments-api` | Dona do pedido: simulação, cobrança e liquidação de cada débito. |
| `fetcher-orchestrator-api` | Escolhe o provedor de consulta e a política de retry, com fallback. |
| `fetch-strategies` | Executa a consulta e o boleto nos provedores simulados (Provedor A em JSON e Provedor B em XML). |
| `payment-strategies` | Executa o antifraude, a cobrança (`checkout`) e a liquidação (`settlement-worker`) nos parceiros simulados. |
| `infrastructure` | Sobe tudo na máquina com Docker Compose e traz os provedores simulados (`mocks/`). |
| `vehicle-debts-common` | Biblioteca Python comum, não é um serviço: dinheiro, relógio, placa, logs, mensageria, resiliência, contratos entre serviços e persistência (outbox, inbox e configuração). |

Os detalhes de cada um ficam no `AGENTS.md` e no `README.md` do próprio repositório. O `backoffice-api` e a `vehicle-service-api` são propostas para depois (ver [Melhorias futuras](#melhorias-futuras)).

## Como rodar

Pré-requisitos: Git, Docker com Compose v2 (testado com Docker Desktop e Compose 5.x) e BuildKit (padrão). Sem Python nem Node na máquina: tudo roda em containers.

1. **Clone todos os repositórios lado a lado**, na mesma pasta ou workspace, **inclusive o `vehicle-debts-common`**. O Compose usa os repositórios vizinhos como contexto de build; sem a biblioteca comum ao lado, o build dos serviços Python falha.

   ```text
   workspace/
   ├── api-gateway/
   ├── debts-search-api/
   ├── fetch-strategies/
   ├── fetcher-orchestrator-api/
   ├── frontend-web/
   ├── infrastructure/
   ├── payment-strategies/
   ├── payments-api/
   └── vehicle-debts-common/
   ```

2. **Copie o `.env`** (só na primeira vez; os segredos do exemplo são falsos e servem só para uso local):

   ```bash
   cp -n infrastructure/local/.env.example infrastructure/local/.env
   ```

3. **Suba tudo** com um comando:

   ```bash
   docker compose -f infrastructure/local/docker-compose.yml up -d --build --wait
   ```

   O primeiro build leva alguns minutos; depois, cerca de 35 s. O `--wait` só termina quando tudo está saudável. Sobem os serviços, o RabbitMQ, o PostgreSQL, o Redis e os provedores simulados. Cada API cria o próprio schema, as tabelas e a configuração padrão, e um job importa a topologia das filas: não há passo manual. (Dentro de `infrastructure/`, os mesmos comandos valem com o caminho `local/...`.)

4. **Use** (tudo publicado só em `127.0.0.1`):

   | O quê | Endereço |
   |---|---|
   | Site (`frontend-web`) | <http://localhost:5173> |
   | API pública (`api-gateway`) | <http://localhost:8000> |
   | Tokenização do cartão (simulada, chamada pelo navegador) | <http://localhost:8091> |
   | Tela do RabbitMQ (usuário e senha no `.env`) | <http://localhost:15672> |

   Para consultar direto na API, use a placa no corpo (com `REFERENCE_DATE=2024-05-10`, do `.env.example`, a resposta traz os números do [task.pdf](docs/task.pdf): IPVA 1500,00 → 1800,00 e MULTA 300,50 → 555,93):

   ```bash
   curl -s -X POST localhost:8000/api/v1/consultas -H 'Content-Type: application/json' -d '{"placa":"ABC1234"}'
   ```

   Se a busca demorar, a resposta é 202 com o `protocolo`; consulte `GET /api/v1/consultas/{protocolo}` até vir 200 (o site faz isso sozinho). Os passos de pedido com PIX e cartão, com `curl`, estão no [README do infrastructure](https://github.com/TicoSmartSolutions/infrastructure/blob/main/README.md#testar-os-fluxos-com-curl).

5. **Veja o fallback.** Em `infrastructure/local/.env`, troque `MOCK_PROVIDER_A_FAILURE` para `unavailable` (ou `slow`), recrie só o mock com `docker compose -f infrastructure/local/docker-compose.yml up -d mock-providers` e consulte de novo: a resposta vem do Provedor B. Com `slow`, o `POST` devolve 202 depois de cerca de 5 s e o resultado chega em cerca de 6,5 s (3 s de timeout × 2 tentativas, depois o fallback). Os outros cenários (cartão recusado, banco fechado, PIX que não confirma) estão no mesmo README.

6. **Siga uma jornada pelo `trace_id`.** Toda resposta traz o cabeçalho `X-Trace-Id`; os logs são JSON:

   ```bash
   docker compose -f infrastructure/local/docker-compose.yml logs --no-log-prefix | grep <trace_id>
   ```

7. **Pare** com `docker compose -f infrastructure/local/docker-compose.yml down` (mantém os dados) ou `down -v` (apaga o banco e as filas).

Atenção:

- Um débito só pode estar em um pedido ativo ou pago por vez (409 `DEBITO_JA_EM_PEDIDO`). Para repetir a demonstração, use **outra placa** (qualquer placa válida recebe os mesmos débitos; `ZZZ0000` devolve lista vazia) ou apague o volume com `down -v`.
- Mudar uma tabela exige recriar o volume do PostgreSQL (sem migrations).
- Se uma porta estiver ocupada, troque a variável `*_HOST_PORT` no `.env` (veja os comentários do `.env.example`).

Testes: cada repositório roda os seus testes automatizados (veja o `README.md` de cada um). Os números do [task.pdf](docs/task.pdf) são os testes de aceitação, com a data fixa de 2024-05-10.

## Decisões técnicas

- **Entrada só com a placa**, como no teste: `{"placa": "ABC1234"}`.
- **APIs guardam o estado e executores só integram.** As APIs (`*-api`) são donas dos dados e decidem o próximo passo. Os executores (`*-strategies`) falam com os provedores e não guardam estado.
- **Código comum numa biblioteca própria** (`vehicle-debts-common`), consumida sem registro de pacotes (contexto nomeado `common` no Docker). Os contratos entre serviços (eventos e DTOs) moram nela, para os serviços não divergirem.
- **Cada provedor é um Adapter** registrado numa Factory. Um provedor novo é uma classe nova, sem mexer no resto.
- **Fallback entre provedores:** o `fetcher-orchestrator-api` devolve o próximo provedor quando um falha, com retry, timeout e circuit breaker (desliga por um tempo o provedor que está falhando).
- **Regras de negócio isoladas:** juros na `debts-search-api` e pagamento na `payments-api`, cada regra como uma Strategy.
- **Data de referência por relógio injetável**, nunca a data do sistema direto. No ambiente local vem de `REFERENCE_DATE` (`2024-05-10`); vale só para regra de negócio, enquanto prazos e agendamentos usam o relógio real.
- **Dinheiro em decimal**, com 2 casas e arredondamento "meio para cima"; nunca `float` no processamento. Na borda pública o valor vira número JSON, então pode aparecer `1800.0`.
- **Filas com RabbitMQ 4.4**, outbox (grava o evento junto com o status, para não perder nenhum dos dois) e idempotência (processar de novo nunca cobra nem paga duas vezes). A entrega agendada usa o recurso nativo do RabbitMQ 4.4 (header `x-opt-delivery-time`): o plugin de mensagens com atraso foi arquivado e não carrega nessa versão.
- **Um banco só por enquanto:** PostgreSQL, com um schema por API, inclusive para configurações e respostas brutas dos provedores (em JSONB). O Redis é só cache e contador de rate limit.
- **SQLAlchemy como ORM**, sem migrations: cada API cria as tabelas na subida, a partir dos modelos.
- **Configuração com valor padrão:** taxas, desconto do PIX e parcelas ficam numa tabela de configuração. Sem configuração, valem os valores do teste.
- **Observabilidade:** logs estruturados em JSON, com o `trace_id` passando por HTTP (cabeçalho `traceparent`) e pelas filas. Traces, métricas e alertas ficam para depois.
- **Dois parceiros simulados de cada tipo**, para mostrar o fallback e o plano B: gateways `card-a`/`card-b` e `pix-a`/`pix-b`, antifraude `primary`/`secondary` e bancos `bank-a`/`bank-b`.
- **Tokenização do cartão fora da rede interna:** o navegador tokeniza direto no gateway (o número do cartão nunca passa pelos nossos serviços). Por isso só a tokenização é publicada, na porta 8091 em `127.0.0.1`; os demais mocks ficam internos.
- **Uma chamada para criar o pedido e pagar** (`POST /api/v1/pedidos`); `POST /api/v1/pedidos/{id}/pagamentos` serve só para uma nova tentativa (por exemplo, em outro gateway de cartão).
- **Um item por vez em cada pedido:** o próximo débito só começa quando o atual fica liquidado ou em manual; um item agendado (por exemplo, banco fechado) segura a fila do pedido.
- **Um débito, um pedido:** o mesmo débito não pode estar em dois pedidos ativos ou pagos (409).
- **Nunca cobrar nem pagar duas vezes:** na cobrança, a tentativa tem chave de idempotência; se o resultado é desconhecido, o gateway é consultado antes de qualquer nova cobrança e, se a consulta falha, nada é cobrado de novo (`payment_outcome_unknown`). Na liquidação, o item é consultado pela chave em todos os bancos, e um resultado incerto **nunca** vai para o plano B: o item é reagendado.
- **Liquidação com plano B por tipo de débito** (`config/banks.yaml`): IPVA tenta o `bank-a` e depois o `bank-b`; MULTA, o contrário. Resposta 409 do banco (fechado, desligado ou sem saldo) passa ao próximo banco; 422 (rejeição definitiva) vai para manual.
- **Dinheiro pago nunca some:** falha definitiva de liquidação deixa o item em manual, com o motivo, sem desfazer o pagamento do cliente.

Os contratos (HTTP, eventos, estados e valores padrão) e a tabela completa de decisões estão no [AGENTS.md](AGENTS.md#contratos).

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
| Reenvio da cobrança só consulta o gateway; nunca cobra de novo às cegas | Nunca há cobrança dupla, mesmo com timeout | Durante uma queda do gateway, o reenvio fica pendente até o gateway voltar |
| Resultado incerto na liquidação é reagendado, nunca vai para o plano B | Nunca se paga o mesmo débito em dois bancos | A liquidação pode demorar mais (espera de 1 minuto ou mais) |
| Um item por vez em cada pedido, com o item agendado segurando a fila | Ordem simples e sem corrida entre itens do mesmo pedido | Um banco fechado atrasa os débitos seguintes do mesmo pedido |
| Dinheiro decimal por dentro e número JSON na borda pública | Nenhuma conta com `float`; o formato do PDF é preservado | O número pode perder o zero final (`1800.0`, `300.5`) |
| Tokenização do cartão publicada em `127.0.0.1:8091`, fora da rede interna | O número do cartão nunca passa pelos nossos serviços | Um segundo ponto de entrada no ambiente local (só para a tokenização simulada) |
| Entrega agendada nativa do RabbitMQ 4.4, sem plugin | Menos peças; o plugin antigo não funciona mais | Prende o ambiente local ao RabbitMQ 4.4+ (o `Scheduler` é uma porta, então outro broker troca o Adapter) |

## Limitações conhecidas

Pontos que a primeira entrega não resolve, registrados com honestidade:

- **Outbox e inbox nunca são limpos:** as linhas já publicadas e processadas ficam nas tabelas e só crescem. A limpeza periódica é melhoria futura.
- **Rate limit por IP no Docker Desktop:** o gateway usa o IP da conexão (não confia no `X-Forwarded-For`) e, no Docker Desktop, todo o tráfego do navegador pode chegar com o mesmo IP da ponte do Docker. Na prática o limite (120 por minuto) vale para a máquina inteira; aumente `RATE_LIMIT_PER_MINUTE` se precisar.
- **Pagamento sem resposta:** quando o gateway não responde, o pedido fica em confirmação e o sistema consulta a cobrança, sem cobrar de novo, até ter a resposta. Enquanto isso o pedido não expira nem aceita outro pagamento. Conciliação manual e estorno ficam para o backoffice.
- **Circuit breaker do orquestrador:** a reserva da sonda do estado "meio aberto" é por réplica; com N réplicas pode haver até N sondas ao mesmo tempo.
- **Long polling só na consulta** do `debts-search-api` (`POST`); o resto é polling, a cada 2 s no site.
- **Sem autenticação** na primeira entrega: quem tem o protocolo ou o id do pedido vê os dados.
- **Rate limit dos fetchers** dividido por pod, em memória (ver a melhoria futura de rate limit compartilhado).
- **Sem migrations:** mudar uma tabela exige recriar o volume do PostgreSQL.
- **Pedido não pago bloqueia os débitos:** um pedido aguardando pagamento reserva os débitos por 30 minutos. Como não há login, quem sabe a placa pode criar pedidos sem pagar e impedir o dono de pagar nesse período. A solução depende de autenticação (melhoria futura).
- **Banco liquidante inacessível:** se o sistema não consegue consultar um banco, não há como saber se ele já pagou o item. Para nunca pagar duas vezes, o item é reagendado (sem usar o plano B) e, esgotadas as tentativas, vai para `MANUAL`.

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
