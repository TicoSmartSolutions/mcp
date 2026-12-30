# Débitos veiculares

## Resumo

Plataforma para consultar e pagar débitos veiculares (IPVA e multas). O cliente informa a placa, vê os débitos com juros por atraso, simula o pagamento (PIX com desconto ou cartão em até 12x), escolhe o que pagar (tudo, só o IPVA ou só as multas) e paga. Depois, a empresa paga o órgão pelo cliente. Esse último passo é a **liquidação**.

É a solução do teste técnico descrito em [docs/task.pdf](docs/task.pdf). Os provedores de consulta e de pagamento (gateways, antifraude e bancos) são **simulados** (mocks): servem para rodar o fluxo completo, sem contrato nem custo com parceiros reais.

Este repositório (`mcp`) também guarda a organização de IA do projeto: a arquitetura global no [AGENTS.md](AGENTS.md) e os agentes, skills e instruções em [.github/](.github/).

> **Situação:** primeira entrega **implementada**. Todos os serviços existem e sobem juntos com um comando (veja [Como rodar](#como-rodar)). Os provedores externos são simulados. O que ficou de fora está em [Melhorias futuras](#melhorias-futuras) e as limitações conhecidas estão em [Limitações conhecidas](#limitações-conhecidas).

## Serviços

| Repositório | Papel |
|---|---|
| [frontend-web](https://github.com/TicoSmartSolutions/frontend-web) | Telas para consultar, simular e pagar (React). |
| [api-gateway](https://github.com/TicoSmartSolutions/api-gateway) | Porta única das APIs. Junta a consulta e a simulação numa resposta só. |
| [debts-search-api](https://github.com/TicoSmartSolutions/debts-search-api) | Dona da consulta: protocolo, débitos e juros por atraso. |
| [payments-api](https://github.com/TicoSmartSolutions/payments-api) | Dona do pedido: simulação, cobrança e liquidação de cada débito. |
| [fetcher-orchestrator-api](https://github.com/TicoSmartSolutions/fetcher-orchestrator-api) | Escolhe o provedor de consulta e a política de retry, com fallback. |
| [fetch-strategies](https://github.com/TicoSmartSolutions/fetch-strategies) | Executa a consulta e o boleto nos provedores simulados (Provedor A em JSON e Provedor B em XML). |
| [payment-strategies](https://github.com/TicoSmartSolutions/payment-strategies) | Executa o antifraude, a cobrança (`checkout`) e a liquidação (`settlement-worker`) nos parceiros simulados. |
| [infrastructure](https://github.com/TicoSmartSolutions/infrastructure) | Sobe tudo na máquina com Docker Compose e traz os provedores simulados (`mocks/`). |
| [vehicle-debts-common](https://github.com/TicoSmartSolutions/vehicle-debts-common) | Biblioteca Python comum, não é um serviço: dinheiro, relógio, placa, logs, mensageria, resiliência, contratos entre serviços e persistência (outbox, inbox e configuração). |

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

   A pesquisa **não espera** o provedor: se a placa não estiver no cache, a resposta é **202** na hora, com `{protocolo, mensagem}` ("Em breve você será notificado quando seus débitos estiverem prontos."). Consulte `GET /api/v1/consultas/{protocolo}` até vir 200 (o site faz isso sozinho, a cada 2 s). Enquanto a busca está pendente, o `GET` responde 202 com a mensagem "Sua consulta já está em andamento. Em breve você será notificado.". Se a placa estiver no cache (25 min depois da última busca), o `POST` já responde 200 com os débitos. Pesquisar de novo a mesma placa **enquanto a busca está pendente** devolve o **mesmo protocolo**, sem chamar os provedores outra vez. Na tela inicial do site também dá para buscar um protocolo que você já tem ("Já tem um protocolo?"). Os passos de cada fluxo na tela (consulta, PIX, cartão, antifraude e liquidação) estão no [README do infrastructure](https://github.com/TicoSmartSolutions/infrastructure/blob/main/README.md#testando-os-fluxos-no-frontend).

5. **Veja o fallback.** Em `infrastructure/local/.env`, troque `MOCK_PROVIDER_A_FAILURE` para `unavailable` ou `slow`, recrie só o mock com `docker compose -f infrastructure/local/docker-compose.yml up -d mock-providers` e consulte de novo (use uma placa nova ou espere o cache de 25 min):
   - `unavailable`: o Provedor A responde com erro e a resposta vem do Provedor B (com 2 tentativas no A antes).
   - `slow`: o Provedor A é **esperado por até 120 s** antes de a busca ir para o B. Por isso o atraso (`MOCK_PROVIDER_A_DELAY_MS`) precisa ser **maior que 120000** para haver troca, por exemplo `150000`: a busca fica 202 por cerca de 2 minutos e o resultado vem do Provedor B. Com um atraso menor, como `30000`, o Provedor A responde atrasado e o resultado vem **dele**, sem chamar o B. Timeout não é repetido na consulta de débitos.

   Os outros cenários (cartão recusado, banco fechado, PIX que não confirma) estão no mesmo README.

   **Notificação.** Feche a aba logo depois de consultar e espere o resultado ficar pronto. Cerca de 10 s depois, o log da `debts-search-api` traz o aviso `search_notification`, uma vez por busca: `docker compose -f infrastructure/local/docker-compose.yml logs debts-search-api | grep search_notification`. Hoje o aviso é só esse registro; e-mail e push ficam para o futuro.

6. **Siga uma jornada pelo `trace_id`.** Há um `trace_id` por jornada, da consulta ao pagamento, e ele é só para desenvolvedores. O protocolo é o código do usuário final. Os dois são valores diferentes, mas um leva ao outro: as linhas de log trazem os dois e a tabela `search.protocols` tem `id` e `trace_id`. Toda resposta traz o cabeçalho `X-Trace-Id`; os logs são JSON:

   ```bash
   docker compose -f infrastructure/local/docker-compose.yml logs --no-log-prefix | grep <trace_id>
   ```

   Aparecem a consulta, a simulação, o pedido, o webhook, o boleto e a liquidação. Linhas anteriores à entrada na jornada têm um `trace_id` provisório, ligado pelo campo `request_trace_id`. Uma resposta vinda do cache abre uma jornada nova e o log `search_answered` mostra `origin_protocol_id` e `origin_trace_id` da busca original. O `api-gateway` registra `request_received` na entrada e `request_completed` no fim.

7. **Pare** com `docker compose -f infrastructure/local/docker-compose.yml down` (mantém os dados) ou `down -v` (apaga o banco e as filas).

Atenção:

- Um débito só pode estar em um pedido ativo ou pago por vez (409 `DEBITO_JA_EM_PEDIDO`). Para repetir a demonstração, use **outra placa** (qualquer placa válida recebe os mesmos débitos; `ZZZ0000` devolve lista vazia) ou apague o volume com `down -v`.
- Mudar uma tabela exige recriar o volume do PostgreSQL (sem migrations). **Se você já subiu uma versão anterior**, recrie o banco local antes de subir a consulta assíncrona: ela adicionou colunas e índice na tabela de buscas e mudou valores padrão de configuração (cache de 25 min, prazo da busca de 300 s e timeout de 120 s na consulta de débitos). Sem isso, a `debts-search-api` falha por coluna ausente e os valores antigos continuam. Use `docker compose -f infrastructure/local/docker-compose.yml down -v`; isso **apaga os dados locais** (banco e filas).
- Se uma porta estiver ocupada, troque a variável `*_HOST_PORT` no `.env` (veja os comentários do `.env.example`).

Testes: cada repositório roda os seus testes automatizados (veja o `README.md` de cada um). Os números do [task.pdf](docs/task.pdf) são os testes de aceitação, com a data fixa de 2024-05-10. Os cenários de teste dos fluxos, para executar na tela, estão no [README.md do infrastructure](https://github.com/TicoSmartSolutions/infrastructure/blob/main/README.md#testando-os-fluxos-no-frontend).

## Decisões técnicas

- **Entrada só com a placa**, como no teste: `{"placa": "ABC1234"}`.
- **APIs guardam o estado e executores só integram.** As APIs (`*-api`) são donas dos dados e decidem o próximo passo. Os executores (`*-strategies`) falam com os provedores e não guardam estado.
- **Código comum numa biblioteca própria** (`vehicle-debts-common`), consumida sem registro de pacotes (contexto nomeado `common` no Docker). Os contratos entre serviços (eventos e DTOs) moram nela, para os serviços não divergirem.
- **Cada provedor é um Adapter** registrado numa Factory. Um provedor novo é uma classe nova, sem mexer no resto.
- **Consulta assíncrona com protocolo na hora:** a pesquisa devolve o protocolo e uma mensagem sem esperar o provedor, e o site consulta o protocolo a cada 2 s. Quem pesquisa de novo a mesma placa com a busca pendente recebe o mesmo protocolo. Placa em cache (25 min) responde na hora, e o protocolo devolve o resultado pronto a qualquer momento.
- **Boleto no valor atualizado:** o boleto é pedido com juros (`updated_amount`). Se o boleto sair com outro valor, o item vai para pendência manual e não é liquidado.
- **Provedor lento é esperado:** na consulta de débitos, o provedor tem até 120 s para responder antes de a busca ir para o próximo (timeout não é repetido; erro continua com retry e fallback). O boleto não muda (3 s). A busca que passa de 300 s termina em erro.
- **Notificação de quem saiu da página:** se ninguém recebeu o resultado em 10 s depois de ele ficar pronto, o servidor registra o aviso `search_notification` no log, uma vez por busca. E-mail e push ficam para depois (não há login nem contato do cliente).
- **Fallback entre provedores:** o `fetcher-orchestrator-api` devolve o próximo provedor quando um falha, com retry, timeout e circuit breaker (desliga por um tempo o provedor que está falhando).
- **Regras de negócio isoladas:** juros na `debts-search-api` e pagamento na `payments-api`, cada regra como uma Strategy.
- **Data de referência por relógio injetável**, nunca a data do sistema direto. No ambiente local vem de `REFERENCE_DATE` (`2024-05-10`); vale só para regra de negócio, enquanto prazos e agendamentos usam o relógio real.
- **Dinheiro em decimal**, com 2 casas e arredondamento "meio para cima"; nunca `float` no processamento. Na borda pública o valor vira número JSON, então pode aparecer `1800.0`.
- **Filas com RabbitMQ 4.4**, outbox (grava o evento junto com o status, para não perder nenhum dos dois) e idempotência (processar de novo nunca cobra nem paga duas vezes). A entrega agendada usa o recurso nativo do RabbitMQ 4.4 (header `x-opt-delivery-time`): o plugin de mensagens com atraso foi arquivado e não carrega nessa versão.
- **Um banco só por enquanto:** PostgreSQL, com um schema por API, inclusive para configurações e respostas brutas dos provedores (em JSONB). O Redis é só cache e contador de rate limit.
- **SQLAlchemy como ORM**, sem migrations: cada API cria as tabelas na subida, a partir dos modelos.
- **Configuração com valor padrão:** taxas, desconto do PIX e parcelas ficam numa tabela de configuração. Sem configuração, valem os valores do teste.
- **Observabilidade:** logs estruturados em JSON, com um `trace_id` por jornada passando por HTTP (cabeçalhos `traceparent` e `X-Protocol-Id`) e pelas filas. Traces, métricas e alertas ficam para depois.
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
| **Port + Adapter** | Filas (`MessageBus`), agendamento (`Scheduler`) e notificação (`NotificationChannel`) | Trocar o RabbitMQ por Pub/Sub e Cloud Tasks, ou o log por e-mail e push, sem mudar regra de negócio. |
| **Outbox** | APIs | Gravar o status e publicar o evento sem perder nenhum dos dois. |

## Trade-offs

| Escolha | Ganho | Custo |
|---|---|---|
| Vários serviços e filas, em vez de um serviço só | Mostra isolamento, extensibilidade e fallback como num sistema real | Mais peças para subir e entender; compensado por subir tudo com um comando |
| Consulta por fila, com protocolo devolvido na hora (sem esperar o provedor) | Provedor lento não trava a API e é esperado por até 120 s antes do fallback | A tela sempre precisa acompanhar o protocolo (a cada 2 s). Futuramente teremos um banco real time para isso. Ex (firestore) |
| Notificação só em log, decidida no servidor (resultado não entregue em 10 s) | Funciona com o navegador fechado e sem login nem dados de contato | O usuário não recebe o aviso de verdade. E-mail e push entram como novo canal, depois do login |
| Placas iguais com a busca pendente compartilham o protocolo | Uma busca só e sem chamar os provedores de novo | Se uma pessoa vê o resultado, a outra não é notificada (sem login não dá para separar) |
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
- **Resposta sempre imediata:** nenhuma rota espera o resultado do provedor. O site acompanha o protocolo a cada 2 s (várias abas do mesmo IP podem chegar ao limite de 120 requisições por minuto do gateway).
- **Aviso só em log:** o usuário que saiu da página não recebe e-mail nem push; o servidor só registra `search_notification`. O protocolo é compartilhado entre quem pesquisa a mesma placa com a busca pendente, então só uma leitura basta para a busca contar como entregue.
- **Busca muito lenta:** se o worker reinicia no meio da busca, ou se o provedor erra perto dos 120 s e o retry passa do prazo de 150 s, a busca vira erro e o usuário tenta de novo.
- **Pagar um protocolo antigo:** o protocolo mostra os débitos a qualquer momento, mas o pagamento só vale até 30 minutos depois da resposta do provedor.
- **Sem autenticação** na primeira entrega: quem tem o protocolo ou o id do pedido vê os dados.
- **Rate limit dos fetchers** dividido por pod, em memória (ver a melhoria futura de rate limit compartilhado).
- **Sem migrations:** mudar uma tabela exige recriar o volume do PostgreSQL.
- **Pedido não pago bloqueia os débitos:** um pedido aguardando pagamento reserva os débitos por 30 minutos. Como não há login, quem sabe a placa pode criar pedidos sem pagar e impedir o dono de pagar nesse período. A solução depende de autenticação (melhoria futura).
- **Banco liquidante inacessível:** se o sistema não consegue consultar um banco, não há como saber se ele já pagou o item. Para nunca pagar duas vezes, o item é reagendado (sem usar o plano B) e, esgotadas as tentativas, vai para `MANUAL`.

## Melhorias futuras

Fora do escopo da primeira entrega. Cada item está no [backlog.md](backlog.md) como uma feature, com história, Definition of Done e como testar.

### Produto

- **Autenticação no frontend:** cadastro e login pelo Firebase Authentication. O `api-gateway` confere o token de login, o protocolo e o pedido ficam ligados ao usuário e o rate limit passa a ser também por usuário.
- **PWA (site instalável no celular):** instalação com ícone na tela inicial, convite de instalação (Android e iPhone) e funcionamento básico sem internet.
- **Avisos em tempo real:** consulta pronta, pagamento confirmado e débito liquidado, pelo Firestore com o app aberto e por push (Firebase Cloud Messaging) com o app fechado. Substitui o polling. Hoje a notificação de consulta pronta só gera o log `search_notification`; o push entra como um novo canal de notificação.
- **E-mail** de avisos ao cliente (depende do login para ter o e-mail). Entra como novo canal, no lugar do log, sem mudar o resto da consulta.
- **Escolha livre dos débitos**, além das três opções fixas, respeitando as regras de seleção de cada estado.
- **Backoffice** (`backoffice-api`): painel interno com login do time (SSO), linha do tempo do protocolo, fila manual, revisão manual do antifraude, estorno, liquidação manual, reprocessamento de item, reprocessamento das DLQs (filas de mensagens com erro), conciliação com gateways e bancos e edição das configurações. A proposta está no [AGENTS.md dele](https://github.com/TicoSmartSolutions/backoffice-api/blob/main/AGENTS.md).
- **Serviços do veículo** (ex.: CRLV), na `vehicle-service-api`. A proposta está no [AGENTS.md dela](https://github.com/TicoSmartSolutions/vehicle-service-api/blob/main/AGENTS.md). Antes de entrar, falta definir de onde vêm o valor do serviço e o fetcher que gera o boleto da taxa ao órgão, já que a busca nas fontes só roda depois do pagamento.
- **Pagamento combinado** (ex.: PIX + cartão ou vários cartões): o pedido teria várias partes de pagamento, e a falha de uma cancelaria ou estornaria as outras.

### Taxa de serviço

**Proposta.** Hoje a empresa não tem receita e perde dinheiro no PIX: o cliente paga com 5% de desconto, mas o órgão recebe o valor cheio. A ideia é o cliente pagar os débitos, os custos da operação e uma taxa da empresa.

- **Taxa de serviço (`taxa_fixa` na fórmula do cartão):** vale para todos os pagamentos. É a soma dos custos com uma taxa da empresa de **8%** sobre débitos e custos, com mínimo de **R$ 15,00** por pedido.
- **Custos repassados:** gateway de pagamento, antifraude, consulta dos débitos, geração de cada boleto e captchas (o teste "não sou um robô" que as fontes exigem). No cartão, o percentual do gateway fica fora daqui e entra no `fee%`.
- **PIX:** total = débitos + taxa de serviço, **sem desconto**. O [task.pdf](docs/task.pdf) pede 5% de desconto, então a diferença precisa ficar documentada.
- **Cartão:** `total = (debitos + taxa_fixa) * (1 + fee%/100)`, com um `fee%` para cada quantidade de parcelas, inclusive à vista (1x). Veja [como calcular o `fee%`](#como-calcular-o-fee-do-cartão).
- **Para o cliente:** uma linha só, "Taxa de serviço" (custos + taxa), antes de pagar e no pedido. No cartão, cada opção mostra o total e o valor da parcela antes da escolha.
- **No pedido:** ficam gravados a taxa e o custo estimado, para conferir a margem depois.
- **Liquidação:** não muda. O órgão recebe exatamente o valor atualizado de cada débito.
- **Configuração:** todos os valores, inclusive a taxa por parcela, podem ser editados no backoffice, sem publicar código.

Valores de partida (preços públicos pesquisados em 28/12/2026; trocar pelos dos contratos reais):

| Item | Valor | Referência |
|---|---|---|
| Taxa da empresa | 8%, mínimo de R$ 15,00 | Decisão de negócio |
| Taxa por parcela no cartão (margem) | 1% do total pago, em cada quantidade de parcelas | Sugestão |
| Gateway no PIX | R$ 1,99 por cobrança | [Asaas](https://www.asaas.com/precos-e-taxas) |
| Gateway no cartão | R$ 0,49 por cobrança, mais 2,99% (à vista), 3,49% (2 a 6 parcelas) ou 3,99% (7 ou mais) | Asaas |
| Antecipação do cartão | 1,25% ao mês (à vista) e 1,70% ao mês (parcelado) | Asaas |
| Reserva para contestação e fraude | 1% do total pago | Estimativa. Uma operação saudável [fica abaixo de 0,65%](https://digitalmanager.guru/blog/taxa-de-chargeback) de contestações |
| Impostos sobre a receita da empresa | 16,33% (ISS de 5%, PIS/Cofins, IRPJ e CSLL no Lucro Presumido) | Estimativa, a validar com o contador |
| Antifraude | R$ 0,25 por pedido | [Stripe Radar](https://nacao.digital/blog/plataformas-antifraude/) |
| Consulta dos débitos | R$ 0,22 por pedido | [Infosimples](https://infosimples.com/consultas/precos/) |
| Geração de boleto | R$ 0,22 por débito | Infosimples |
| Captcha | R$ 0,03 cada (um na consulta e um em cada boleto) | [Anti-Captcha](https://solver-reviews.com/solvers/anti-captcha) |

Exemplo com os dois débitos (R$ 2.355,93), no PIX: custos de R$ 2,99 + taxa de R$ 188,71 = **R$ 191,70** de "Taxa de serviço", total de **R$ 2.547,63**.

#### Como calcular o fee% do cartão

A estratégia recomendada é o **cálculo "por dentro"**. O gateway, a antecipação e os impostos são cobrados sobre o que o cliente paga. Por isso, somar os percentuais ao preço não cobre o custo: é preciso dividir.

1. **Custo do cartão** (`custo`) = gateway + antecipação + reserva.
2. **Antecipação** = taxa ao mês × (1 − gateway) × prazo médio em meses. A empresa paga o órgão na hora, mas a parcela 1 só cai em 32 dias, a 2 em 64 e assim por diante. O prazo médio, em meses, é `32 × (parcelas + 1) ÷ 2 ÷ 30`.
3. **Piso** (não dá prejuízo) = `custo ÷ (1 − impostos − custo)`.
4. **`fee%`** = `(custo + margem) ÷ (1 − impostos − custo − margem)`. A margem é a **taxa por parcela**.

Nas contas, os percentuais entram como fração (3% = 0,03) e o resultado é multiplicado por 100.

Os juros fixos de 2,5% ao mês saem da conta, porque o custo real do prazo já está na antecipação. Somados só ao gateway, eles ficam abaixo do piso à vista (5,49% contra 6,74%) e encarecem demais o prazo longo (38,48% em 12x, antes da margem). O [task.pdf](docs/task.pdf) pede os 2,5%, então a diferença precisa ficar documentada.

Tabela de partida, com os dois débitos (R$ 2.355,93) e `taxa_fixa` de R$ 190,08:

| Parcelas | Piso | `fee%` | Total | Parcela | Lucro estimado |
|---|---|---|---|---|---|
| 1x | 6,74% | 8,12% | R$ 2.752,75 | R$ 2.752,75 | R$ 185,09 |
| 2x | 9,29% | 10,74% | R$ 2.819,46 | R$ 1.409,73 | R$ 185,74 |
| 3x | 10,56% | 12,04% | R$ 2.852,55 | R$ 950,85 | R$ 186,11 |
| 4x | 11,85% | 13,37% | R$ 2.886,42 | R$ 721,61 | R$ 186,49 |
| 5x | 13,17% | 14,73% | R$ 2.921,04 | R$ 584,21 | R$ 186,82 |
| 6x | 14,53% | 16,12% | R$ 2.956,43 | R$ 492,74 | R$ 187,12 |
| 7x | 16,67% | 18,32% | R$ 3.012,44 | R$ 430,35 | R$ 187,71 |
| 8x | 18,10% | 19,79% | R$ 3.049,87 | R$ 381,23 | R$ 188,00 |
| 9x | 19,57% | 21,30% | R$ 3.088,31 | R$ 343,15 | R$ 188,35 |
| 10x | 21,08% | 22,86% | R$ 3.128,03 | R$ 312,80 | R$ 188,92 |
| 11x | 22,62% | 24,45% | R$ 3.168,51 | R$ 288,05 | R$ 189,31 |
| 12x | 24,21% | 26,08% | R$ 3.210,01 | R$ 267,50 | R$ 189,68 |

Regras para manter o lucro:

- O sistema não oferece parcelamento com `fee%` abaixo do piso.
- Quando um custo muda (gateway, antecipação ou imposto), o piso e o `fee%` são recalculados.
- Todo mês, a margem estimada é comparada com a real (contestações, taxas e impostos pagos).

**Preço comparado ao mercado.** Em 12x, o total fica 36,3% acima dos débitos. A imprensa registrou em janeiro de 2026 [28,55% em uma simulação da Zapay](https://quatrorodas.abril.com.br/noticias/ipva-2026-parcelamento-cartao-juros/) e [até 37% no mercado](https://garagem360.com.br/ipva-2026-parcelar-em-12-vezes-no-cartao-vale-a-pena-veja-o-custo-dos-juros/). Estamos no topo da faixa. Para ficar mais barato, o caminho é reduzir a taxa da empresa: com 5% em vez de 8%, o 12x cai para 32,5% e o lucro para cerca de R$ 130 por pedido.

**O que a conta não garante.** Uma compra contestada no cartão pode custar o valor inteiro, porque o débito já foi pago. A reserva de 1% cobre isso só na média. A antecipação também depende de análise de crédito do gateway; sem ela, a empresa precisa de capital de giro.

No cartão, falta decidir se o `fee%` aparece para o cliente dentro da linha "Taxa de serviço".

Falta decidir se a taxa é devolvida quando um débito cai em pendência manual ou o cliente contesta a compra no cartão. Antes de produção, o jurídico precisa validar a cobrança da taxa, o repasse dos custos e o parcelamento de débitos. Para multas e débitos do veículo, a [Resolução Contran 918/2022](https://www.gov.br/transportes/pt-br/assuntos/transito/conteudo-contran/resolucoes/Resolucao9182022.pdf/@@display-file/file) (art. 27) exige empresa credenciada pelo órgão nacional de trânsito, autorizada por uma credenciadora supervisionada pelo Banco Central, e que mostre os custos de cada forma de pagamento antes da escolha.

### Liquidação pelo fetcher

**Proposta.** Hoje o banco que paga o órgão é escolhido pelo tipo do débito, e todo débito passa por boleto. Na prática, quem deve decidir é o fetcher (o provedor que fez a consulta):

- **Fetcher que consulta e liquida** (normalmente um banco, como Banco do Brasil, Bradesco ou Rendimento): ele paga o débito direto, **sem boleto**.
- **Fetcher que só devolve boleto:** o sistema gera o boleto no mesmo provedor e paga com um banco da nossa preferência, com plano B (como hoje).

Regras da liquidação direta:

- O banco é fixado na consulta e não muda.
- Se ele não puder pagar (fechado, sem saldo, desligado ou fora do ar), o item é reagendado e espera o **mesmo banco**. Nunca vai para boleto nem para outro banco.
- Esgotadas as tentativas, se o banco recusar de vez ou se não estiver configurado, o item vai para pendência manual.
- O valor pago é sempre o atualizado, e nenhum débito é pago duas vezes.

No ambiente simulado, o Provedor A passaria a consultar e liquidar direto, e o Provedor B continuaria devolvendo boleto. Um provedor novo que liquide entra com um Adapter próprio e configuração, sem mudar o fluxo do pedido. Falta confirmar os bancos de preferência do boleto e por quanto tempo esperar o banco do fetcher.

### Cache da consulta

**Proposta.** Hoje o cache é só por placa: quem pesquisa a mesma placa nos 25 minutos seguintes recebe o mesmo resultado. Isso deixa de valer quando a consulta depender de mais dados. A chave do cache passará a ser:

- **placa + RENAVAM** (número de registro do veículo) **+ UF + tipo de débito** (ex.: IPVA ou multa);
- mais o **documento do proprietário** (CPF ou CNPJ), se houver uma forma de obtê-lo, por exemplo no cadastro ou no enriquecimento dos dados.

O que muda junto:

- A consulta precisa ter esses dados, informados na entrada ou obtidos no cadastro ou no enriquecimento, pois hoje ela só recebe a placa (ver [Regras por estado](#regras-por-estado)).
- Cada tipo de débito passa a ter o seu resultado guardado, em vez de um só com todos.
- A busca pendente, que hoje é compartilhada por placa, deve usar a mesma chave. Assim, dados diferentes não recebem o mesmo protocolo.

Por ser um dado pessoal, protegido pela LGPD (lei de proteção de dados pessoais), o documento não deve ficar legível na chave do cache nem nos logs.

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

- **Traces com OpenTelemetry e Jaeger:** cada chamada HTTP e cada mensagem vira um trecho (span) do trace, para ver a jornada inteira num gráfico. Usa o `trace_id` da jornada que já passa pelo cabeçalho `traceparent`.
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
- [backlog.md](backlog.md): features das melhorias futuras.
- [docs/debitos-veiculares.md](docs/debitos-veiculares.md): regras por estado, fontes, gateways e liquidação (referência para as melhorias futuras).
