# Backlog

## Resumo

> **Proposta.** Nada deste arquivo está implementado. São as features que ficaram fora da primeira entrega.

Cada item da seção [Melhorias futuras](README.md#melhorias-futuras) do README vira aqui uma feature, com descrição, história do usuário, critérios de pronto (Definition of Done) e como testar. A numeração começa em FEAT-003, porque a FEAT-001 e a FEAT-002 já foram entregues (ver [.github/plans](.github/plans)).

Os testes usam o ambiente local ([Como rodar](README.md#como-rodar) e [cenários de teste](https://github.com/TicoSmartSolutions/infrastructure/blob/main/README.md#testando-os-fluxos-no-frontend)). Itens que dependem de nuvem ou de parceiro real pedem também uma conta de testes.

## Definition of Done comum

Vale para todas as features, além dos critérios de cada uma:

- Testes automatizados novos passando, sem quebrar os que já existem.
- `AGENTS.md` e `README.md` dos repositórios alterados atualizados.
- Logs com `trace_id` e `protocol_id`, sem dados pessoais nem de cartão.
- Nenhum segredo no Git. Variável nova entra no `.env.example` com valor falso.
- O ambiente local continua subindo com um comando.

## Índice

| Feature | Resumo | Área | Depende de |
|---|---|---|---|
| FEAT-003 | Login de clientes | Produto | — |
| FEAT-004 | Site instalável no celular (PWA) | Produto | — |
| FEAT-005 | Avisos em tempo real e push | Produto | FEAT-003 |
| FEAT-006 | Avisos por e-mail | Produto | FEAT-003 |
| FEAT-007 | Escolha livre dos débitos | Produto | FEAT-016 (regras por estado) |
| FEAT-008 | Backoffice interno | Produto | — |
| FEAT-009 | Serviços do veículo (CRLV) | Produto | Definições em aberto |
| FEAT-010 | Pagamento combinado | Produto | — |
| FEAT-011 | Taxa de serviço | Taxa de serviço | — |
| FEAT-012 | Percentual do cartão por parcela | Taxa de serviço | FEAT-011 |
| FEAT-013 | Liquidação direta pelo fetcher | Liquidação | — |
| FEAT-014 | Cache da consulta com mais dados | Consulta | FEAT-015 |
| FEAT-015 | UF na consulta | Regras por estado | — |
| FEAT-016 | Regras de seleção por UF | Regras por estado | FEAT-015 |
| FEAT-017 | Novos tipos de débito | Regras por estado | FEAT-015 |
| FEAT-018 | Exceções de liquidação por estado | Regras por estado | FEAT-015 |
| FEAT-019 | Deploy por grupo de UFs | Regras por estado | FEAT-015, FEAT-035 |
| FEAT-020 | Fontes reais de consulta e boleto | Integrações reais | — |
| FEAT-021 | Gateways de pagamento reais | Integrações reais | — |
| FEAT-022 | Antifraude real e revisão manual | Integrações reais | FEAT-008 |
| FEAT-023 | Bancos liquidantes reais | Integrações reais | — |
| FEAT-024 | Banco NoSQL para logs e configurações | Dados | — |
| FEAT-025 | Respostas dos provedores no Cloud Storage | Dados | — |
| FEAT-026 | Histórico de eventos no BigQuery | Dados | — |
| FEAT-027 | Migrations do banco | Dados | — |
| FEAT-028 | Traces com OpenTelemetry e Jaeger | Observabilidade | — |
| FEAT-029 | Métricas técnicas | Observabilidade | — |
| FEAT-030 | Métricas de negócio | Observabilidade | — |
| FEAT-031 | Alertas e metas de serviço | Observabilidade | FEAT-029, FEAT-030 |
| FEAT-032 | Monitoramento do site | Observabilidade | — |
| FEAT-033 | Pub/Sub e Cloud Tasks | Infraestrutura | — |
| FEAT-034 | Infraestrutura como código | Infraestrutura | — |
| FEAT-035 | Deploy no GKE ou Cloud Run | Infraestrutura | FEAT-033, FEAT-034 |
| FEAT-036 | CI/CD no GitHub Actions | Infraestrutura | FEAT-034, FEAT-035 (para o deploy) |
| FEAT-037 | Rate limit dos fetchers no Redis | Infraestrutura | — |

## Produto

### FEAT-003 - Login de clientes

Cadastro e login pelo Firebase Authentication. O `api-gateway` confere o token de login. O protocolo e o pedido ficam ligados ao usuário. O limite de requisições passa a valer também por usuário. Isso ajuda a resolver dois problemas de hoje: quem tem o protocolo vê os dados, e um pedido não pago pode bloquear os débitos de outra pessoa.

**Em aberto:** a consulta continua permitida sem login?

**História:** Eu como cliente, quero criar uma conta e entrar no site, para que eu seja a única pessoa a ver minhas consultas e meus pedidos.

**Definition of Done**

- O site tem cadastro, login e saída da conta.
- O `api-gateway` recusa token inválido ou vencido (401).
- Protocolo e pedido gravam o usuário dono.
- Um usuário não consegue ver nem pagar o pedido de outro.
- O limite de requisições vale por IP e por usuário.

**Como testar**

1. Com o emulador de autenticação do Firebase, crie os usuários A e B.
2. Com A, consulte uma placa e crie um pedido.
3. Com B, tente abrir o protocolo e o pedido de A. O acesso deve ser negado.
4. Chame a API com um token vencido. A resposta deve ser 401.
5. Passe do limite de requisições com A. A resposta deve ser 429, e B deve continuar usando.

### FEAT-004 - Site instalável no celular (PWA)

O site passa a ser um PWA (site que se instala como um aplicativo). Tem ícone na tela inicial, convite de instalação no Android e no iPhone e funcionamento básico sem internet.

**História:** Eu como cliente, quero instalar o site no meu celular, para que eu o abra rápido, como um aplicativo.

**Definition of Done**

- O site tem manifesto, ícones e service worker (script que funciona em segundo plano).
- O convite de instalação aparece no Android. No iPhone, a tela explica como instalar.
- Sem internet, o site abre e mostra um aviso claro, sem tela em branco.
- Dados de débitos e de pagamento não ficam guardados no cache do aparelho.
- Uma versão nova do site chega a quem já instalou.

**Como testar**

1. Abra o site no Chrome do Android e instale pelo convite.
2. No iPhone, siga a instrução da tela e adicione à tela inicial.
3. Abra pelo ícone. O site deve abrir sem a barra do navegador.
4. Ative o modo avião e abra de novo. Deve aparecer o aviso de sem internet.
5. Publique uma mudança visível e reabra o app. A versão nova deve aparecer.

### FEAT-005 - Avisos em tempo real e push

O cliente é avisado quando a consulta fica pronta, o pagamento é confirmado e o débito é liquidado. Com o app aberto, a tela se atualiza pelo Firestore. Com o app fechado, chega um push (notificação no aparelho) pelo Firebase Cloud Messaging. Isso substitui o polling (perguntar de tempos em tempos). No iPhone, o push em sites exige o app instalado (FEAT-004).

**História:** Eu como cliente, quero ser avisado na hora sobre minha consulta e meu pagamento, para que eu não precise ficar com a página aberta esperando.

**Definition of Done**

- A tela se atualiza sozinha, sem polling, nos três eventos.
- O push chega com o app fechado, para quem deu permissão.
- Cada usuário só recebe os próprios avisos.
- Quem já viu o resultado na tela não recebe o push da consulta.
- O push entra como novo canal de notificação, sem mudar a regra atual.
- Se o aviso falhar, a consulta e o pagamento seguem normalmente.

**Como testar**

1. Simule um provedor lento (`MOCK_PROVIDER_A_FAILURE=slow`, `MOCK_PROVIDER_A_DELAY_MS=30000`).
2. Consulte com a tela aberta. O resultado deve aparecer sem chamadas repetidas na aba Rede do navegador.
3. Consulte outra placa e feche o app. O push deve chegar (use um projeto Firebase de testes).
4. Pague com PIX e feche o app. Devem chegar os avisos de pagamento confirmado e de débito liquidado.
5. Negue a permissão de notificação. O site deve funcionar normalmente.

### FEAT-006 - Avisos por e-mail

Envio dos avisos ao cliente por e-mail. Depende do login para ter o endereço. Entra como novo canal de notificação, no lugar do log, sem mudar o resto da consulta.

**História:** Eu como cliente, quero receber um e-mail quando minha consulta ficar pronta, para que eu saiba o resultado mesmo depois de sair do site.

**Definition of Done**

- O e-mail substitui o log `search_notification` como canal de aviso.
- Vale a regra atual: no máximo um aviso por busca, só se ninguém viu o resultado em 10 s.
- O e-mail traz o protocolo, a placa mascarada e o status.
- Falha no envio é tentada de novo e não trava a consulta.

**Como testar**

1. No ambiente local, use um servidor de e-mail falso para capturar as mensagens.
2. Entre na conta, consulte uma placa nova com o provedor lento e feche a aba.
3. Confira que chegou um único e-mail, com a placa mascarada.
4. Consulte outra placa e espere o resultado na tela. Nenhum e-mail deve sair.
5. Desligue o servidor de e-mail e repita o passo 2. Religue e confira o reenvio.

### FEAT-007 - Escolha livre dos débitos

Hoje há três opções fixas: total, só IPVA e só multas. O cliente passa a marcar os débitos que quer pagar, respeitando as regras de seleção de cada estado.

**História:** Eu como cliente, quero escolher quais débitos pagar, para que eu pague primeiro o que é mais urgente para mim.

**Definition of Done**

- A tela permite marcar e desmarcar cada débito.
- Total, PIX e parcelas são recalculados conforme a escolha.
- Combinações proibidas pelas regras do estado são bloqueadas, com explicação.
- O servidor valida a escolha, mesmo que a tela seja burlada.
- A regra de um débito em um só pedido continua valendo.

**Como testar**

1. Consulte uma placa e marque só um débito. Confira o total.
2. Marque os dois. O total deve ser R$ 2.355,93 antes de desconto ou juros.
3. Envie pela API um débito que não é da consulta. O pedido deve ser recusado.
4. Pague um débito e consulte de novo. Só o que sobrou pode ser pago.

### FEAT-008 - Backoffice interno

Painel interno (`backoffice-api`) com login do time por SSO (login único da empresa). Tem linha do tempo do protocolo, fila manual, revisão manual do antifraude, estorno, liquidação manual, reprocessamento de item e das DLQs (filas de mensagens com erro), conciliação com gateways e bancos e edição das configurações. A proposta está no [AGENTS.md do backoffice-api](https://github.com/TicoSmartSolutions/backoffice-api/blob/main/AGENTS.md). É uma feature grande e pode ser dividida no planejamento.

**História:** Eu como pessoa do time de operação, quero ver e resolver os pedidos com problema em um painel, para que eu atenda o cliente sem mexer no banco de dados.

**Definition of Done**

- Só o time entra, por SSO, com permissão por perfil.
- A linha do tempo mostra tudo o que aconteceu com um protocolo.
- A fila manual permite reprocessar, liquidar à mão ou estornar.
- A revisão do antifraude aprova ou recusa a compra.
- As DLQs podem ser vistas e reprocessadas.
- A conciliação mostra as diferenças com gateways e bancos.
- As configurações podem ser editadas sem publicar código.
- Toda ação fica registrada com quem fez, quando e por quê.
- Nenhuma ação permite cobrar ou pagar duas vezes.

**Como testar**

1. Pague um pedido com `MOCK_BANK_A_RESULT=definitive_error`. O IPVA deve aparecer na fila manual.
2. Volte o banco ao padrão e reprocesse o item pelo painel. Ele deve ficar quitado.
3. Peça duas vezes o mesmo reprocessamento. Só pode haver um pagamento.
4. Entre com um usuário sem permissão e tente estornar. O acesso deve ser negado.
5. Mude o desconto do PIX no painel e faça uma simulação nova.
6. Confira o registro de auditoria das ações.

### FEAT-009 - Serviços do veículo (CRLV)

Serviços do veículo, como o CRLV (documento anual do veículo), em uma API própria (`vehicle-service-api`). A proposta está no [AGENTS.md dela](https://github.com/TicoSmartSolutions/vehicle-service-api/blob/main/AGENTS.md).

**Em aberto (resolver antes de começar):** de onde vem o valor do serviço e qual fetcher gera o boleto da taxa ao órgão, já que a busca nas fontes só roda depois do pagamento.

**História:** Eu como cliente, quero pedir o CRLV no mesmo site em que pago os débitos, para que eu regularize o veículo em um só lugar.

**Definition of Done**

- As duas definições em aberto estão respondidas e documentadas.
- O cliente vê o preço, pede o serviço e paga.
- A taxa do órgão é paga uma única vez.
- O cliente acompanha o status até receber o documento.
- Falha depois do pagamento vai para pendência manual, sem perder o dinheiro.

**Como testar**

1. Com os provedores simulados, peça o CRLV de uma placa sem débitos e pague com PIX.
2. Acompanhe o status até o documento ficar disponível.
3. Force uma falha do provedor depois do pagamento. O pedido deve ficar em pendência.
4. Repita o envio do mesmo pedido. Não pode haver segunda cobrança.

### FEAT-010 - Pagamento combinado

Um pedido pago em várias partes, como PIX mais cartão, ou vários cartões. Se uma parte falhar, as outras são canceladas ou estornadas.

**História:** Eu como cliente, quero dividir o pagamento entre PIX e cartões, para que eu pague mesmo sem saldo ou limite em um só meio.

**Definition of Done**

- O cliente informa quanto vai em cada parte, e a soma bate com o total.
- A liquidação só começa com todas as partes confirmadas.
- A falha de uma parte cancela ou estorna as outras.
- Falha no estorno deixa o pedido em pendência manual.
- Nenhuma parte é cobrada duas vezes.

**Como testar**

1. Pague metade no PIX e metade no cartão. O pedido deve ficar quitado.
2. Repita com `MOCK_CARD_A_RESULT=decline`. O PIX já pago deve ser estornado e nada liquidado.
3. Envie partes que somam menos que o total. O pedido deve ser recusado.
4. Repita a chamada com a mesma `Idempotency-Key`. Não pode haver nova cobrança.

## Taxa de serviço

Os valores e a tabela de partida estão em [Taxa de serviço](README.md#taxa-de-serviço).

### FEAT-011 - Taxa de serviço

O cliente passa a pagar os débitos, os custos da operação e uma taxa da empresa de 8% sobre débitos e custos, com mínimo de R$ 15,00 por pedido. Na tela aparece uma linha só, "Taxa de serviço". O PIX deixa de ter desconto. Isso difere do [teste técnico](docs/task.pdf), que pede 5% de desconto, e precisa ficar documentado.

**Em aberto:** a taxa é devolvida em pendência manual ou contestação? O jurídico precisa validar a cobrança, o repasse dos custos e a Resolução Contran 918/2022. O contador precisa validar os impostos.

**História:** Eu como dono da empresa, quero cobrar uma taxa de serviço em cada pedido, para que eu cubra os custos e tenha lucro.

**Definition of Done**

- A taxa soma custos (gateway, antifraude, consulta, boletos e captchas) e a parte da empresa.
- O cliente vê a "Taxa de serviço" antes de pagar e no pedido.
- No PIX, total = débitos + taxa, sem desconto.
- O órgão recebe exatamente o valor atualizado de cada débito.
- O pedido grava a taxa e o custo estimado.
- Todos os valores são configuráveis, sem publicar código.
- As pendências jurídicas e contábeis estão resolvidas antes de ir para produção.

**Como testar**

1. Consulte uma placa e escolha PIX com os dois débitos. A taxa deve ser R$ 191,70 e o total R$ 2.547,63.
2. Escolha um débito de valor baixo, ajustando os valores de teste. A parte da empresa não pode ficar abaixo de R$ 15,00.
3. Pague e confira no banco a taxa e o custo gravados no pedido.
4. Confira que o valor pago ao banco liquidante é só o dos débitos.
5. Mude o percentual na configuração e simule de novo.

### FEAT-012 - Percentual do cartão por parcela

No cartão, o total passa a ser `(débitos + taxa fixa) × (1 + fee%)`, com um `fee%` para cada número de parcelas, inclusive à vista. O cálculo é "por dentro", como explicado em [Como calcular o fee% do cartão](README.md#como-calcular-o-fee-do-cartão). Ele substitui os juros fixos de 2,5% ao mês do teste técnico.

**Em aberto:** o `fee%` aparece para o cliente dentro da linha "Taxa de serviço"?

**História:** Eu como cliente, quero ver o total e o valor de cada parcela antes de escolher, para que eu decida em quantas vezes pagar.

**Definition of Done**

- O `fee%` cobre gateway, antecipação, reserva, impostos e a margem por parcela.
- Há um piso calculado para cada número de parcelas.
- Parcelamento abaixo do piso não é oferecido.
- Mudança em um custo recalcula o piso e o `fee%`.
- Cada opção mostra total e valor da parcela.
- Há um relatório mensal da margem estimada contra a real.
- A diferença para o teste técnico está documentada.

**Como testar**

1. Com os dois débitos, confira 1x = R$ 2.752,75 e 12x = R$ 3.210,01 (parcela de R$ 267,50).
2. Confira as outras parcelas contra a tabela do README.
3. Configure um `fee%` abaixo do piso. A opção não pode aparecer.
4. Aumente a taxa do gateway e confira o novo cálculo.

## Liquidação

### FEAT-013 - Liquidação direta pelo fetcher

Hoje o banco é escolhido pelo tipo de débito e todo débito passa por boleto. Passa a decidir o fetcher, ou seja, o provedor que fez a consulta. Se ele também liquida, paga direto, sem boleto. Se só devolve boleto, o boleto é pago por um banco da nossa preferência, com plano B. No ambiente simulado, o Provedor A liquida direto e o Provedor B devolve boleto. Ver [Liquidação pelo fetcher](README.md#liquidação-pelo-fetcher).

**Em aberto:** quais são os bancos de preferência do boleto e por quanto tempo esperar o banco do fetcher.

**História:** Eu como dono da empresa, quero que o provedor que fez a consulta pague o débito quando puder, para que eu economize o boleto e quite mais rápido.

**Definition of Done**

- Na liquidação direta, o banco é fixado na consulta e não muda.
- Se ele não puder pagar, o item é reagendado. Nunca vai para boleto nem para outro banco.
- Tentativas esgotadas, recusa definitiva ou banco não configurado levam à pendência manual.
- O valor pago é o atualizado e nenhum débito é pago duas vezes.
- Um provedor novo que liquide entra com Adapter e configuração, sem mudar o fluxo do pedido.

**Como testar**

1. Pague débitos vindos do Provedor A. Nenhum boleto deve ser gerado.
2. Com `MOCK_PROVIDER_A_FAILURE=unavailable`, faça outra consulta. O Provedor B deve gerar boleto.
3. Deixe o banco do fetcher fora do horário. O item fica "Agendado" e depois é pago pelo mesmo banco.
4. Force uma recusa definitiva. O item vai para "Análise manual".
5. Reenvie a mesma mensagem de liquidação. Só pode haver um pagamento.

## Consulta

### FEAT-014 - Cache da consulta com mais dados

Hoje o cache é só por placa. A chave passa a ser placa, RENAVAM (número de registro do veículo), UF e tipo de débito, mais o documento do proprietário (CPF ou CNPJ), se houver como obtê-lo. Ver [Cache da consulta](README.md#cache-da-consulta).

**Em aberto:** os dados são informados pelo cliente, vêm do cadastro ou de enriquecimento?

**História:** Eu como cliente, quero receber o resultado dos dados que informei, para que eu não veja débitos de outra combinação de veículo.

**Definition of Done**

- A chave do cache usa todos os dados da consulta.
- Cada tipo de débito tem o seu resultado guardado.
- A busca pendente usa a mesma chave do cache.
- O documento não fica legível na chave do cache nem nos logs (LGPD).

**Como testar**

1. Consulte a mesma placa duas vezes com os mesmos dados. A segunda deve vir do cache.
2. Mude a UF ou o RENAVAM. Deve haver nova busca.
3. Faça duas consultas pendentes com documentos diferentes. Os protocolos devem ser diferentes.
4. Procure o documento nas chaves do Redis e nos logs. Ele não pode aparecer.

## Regras por estado

A referência das regras está em [docs/debitos-veiculares.md](docs/debitos-veiculares.md).

### FEAT-015 - UF na consulta

A consulta passa a receber a UF junto com a placa (`{"placa": "ABC1234", "uf": "SP"}`) e usa as fontes e regras daquele estado.

**História:** Eu como cliente, quero informar o estado do meu veículo, para que eu veja os débitos e as regras certas.

**Definition of Done**

- Site e API recebem a UF e recusam valor inválido.
- Cada UF tem suas fontes e regras configuradas.
- Estado ainda não atendido gera uma mensagem clara.
- Um estado novo entra sem mudar o fluxo dos outros.

**Como testar**

1. Consulte com `uf: "SP"` e confira as fontes usadas nos logs.
2. Consulte com `uf: "XX"` ou sem UF. A resposta deve ser 400.
3. Consulte um estado não atendido e confira a mensagem.

### FEAT-016 - Regras de seleção por UF

Regras sobre o que pode ser pago junto em cada estado: débitos exclusivos (IPVA à vista ou parcelado), dependências (licenciamento só depois das multas) e débitos ocultos.

**História:** Eu como cliente, quero ver só as combinações permitidas no meu estado, para que eu não pague algo que o órgão vai recusar.

**Definition of Done**

- Exclusividades, dependências e débitos ocultos funcionam por UF.
- Cada regra é uma peça nova, sem `if` espalhado pelo código.
- Site e servidor aplicam a mesma regra, e o servidor tem a palavra final.
- A tela explica por que uma opção está bloqueada.

**Como testar**

1. Com dados de teste de um estado, tente marcar IPVA à vista e parcelado juntos.
2. Tente pagar o licenciamento com multa em aberto.
3. Envie a combinação proibida direto pela API. O pedido deve ser recusado.
4. Confira que débito oculto não aparece na tela.

### FEAT-017 - Novos tipos de débito

Além de IPVA e multa, o sistema passa a tratar licenciamento, DPVAT, dívida ativa, taxas e multas federais (DNIT).

**História:** Eu como cliente, quero ver todos os débitos do veículo, para que eu fique em dia sem procurar em outros sites.

**Definition of Done**

- Os novos tipos são consultados, mostrados, pagos e liquidados.
- Cada tipo tem sua regra de juros e seu plano de bancos.
- Um tipo desconhecido não quebra a consulta.
- IPVA e multa continuam com os mesmos valores.

**Como testar**

1. Configure os provedores simulados para devolver um débito de cada tipo.
2. Consulte e confira nomes, valores e juros.
3. Pague e confira a liquidação de cada um.
4. Devolva um tipo desconhecido e confira o log, sem erro na tela.

### FEAT-018 - Exceções de liquidação por estado

Alguns estados não seguem o fluxo de boleto. Em SC, o código de barras já vem na consulta. No Banco do Brasil, em MS, o pagamento é feito pelo RENAVAM, sem boleto.

**História:** Eu como cliente de um estado com regra própria, quero que meu débito seja pago do jeito que o órgão exige, para que eu o veja quitado.

**Definition of Done**

- Com código de barras na consulta, o boleto não é pedido de novo.
- O pagamento pelo RENAVAM funciona sem boleto.
- A exceção é escolhida por configuração da UF.
- Valor conferido e proteção contra pagamento em dobro continuam valendo.

**Como testar**

1. Simule uma consulta de SC com código de barras e pague. Não deve haver pedido de boleto.
2. Simule um débito de MS e pague. O pagamento deve usar o RENAVAM.
3. Envie um código de barras com valor diferente. O item vai para análise manual.

### FEAT-019 - Deploy por grupo de UFs

Os executores são publicados por grupo de estados, para um estado com problema não derrubar os outros.

**História:** Eu como pessoa do time de operação, quero isolar os estados em grupos, para que uma falha em um deles não pare os demais.

**Definition of Done**

- Cada grupo tem suas filas e instâncias próprias.
- A mensagem vai para o grupo certo pela UF.
- A configuração dos grupos está documentada.
- Um grupo pode ser publicado ou desligado sozinho.

**Como testar**

1. Suba dois grupos, com SP em um e MG em outro.
2. Pare o grupo de SP e consulte uma placa de MG. Deve funcionar.
3. Consulte uma placa de SP. A mensagem fica na fila e é processada quando o grupo volta, dentro do prazo da busca.

## Integrações reais

### FEAT-020 - Fontes reais de consulta e boleto

Troca os provedores simulados por DETRANs, SEFAZ, bancos, WDAPI e scrapers (robôs que leem sites), com quebra de captcha, proxy residencial e enriquecimento dos dados do veículo. Cada fonte é um Adapter novo. Pode ser dividida em uma entrega por fonte.

**História:** Eu como cliente, quero ver meus débitos reais, para que eu pague o que de fato devo.

**Definition of Done**

- Pelo menos uma fonte real funciona, da consulta ao boleto.
- Timeout, limite de chamadas, retry e circuit breaker são configurados por fonte.
- Os dados são convertidos para o formato único de débito.
- O uso de cada fonte foi validado pelo jurídico.
- Os mocks continuam disponíveis para testes.

**Como testar**

1. Com credenciais de teste, consulte veículos autorizados e compare com o site oficial.
2. Gere o boleto e confira valor, vencimento e código de barras.
3. Derrube a fonte (bloqueie o endereço) e confira o fallback.
4. Rode a suíte com respostas gravadas, sem chamar a fonte real.

### FEAT-021 - Gateways de pagamento reais

Integração com gateways como Getnet, Adyen ou Mercado Pago. O cartão é tokenizado (trocado por um código) no SDK real de cada um, e o número não passa pelos nossos serviços.

**História:** Eu como cliente, quero pagar com meu PIX ou cartão de verdade, para que eu quite meus débitos com segurança.

**Definition of Done**

- Pelo menos um gateway real para PIX e um para cartão.
- Webhooks com assinatura conferida.
- O número do cartão nunca chega aos nossos serviços nem aos logs.
- Resultado incerto é consultado antes de qualquer nova cobrança.
- Estorno e chargeback são recebidos e registrados.

**Como testar**

1. No ambiente de testes do gateway, pague com PIX e com cartão.
2. Use os cartões de recusa do gateway e confira a mensagem.
3. Envie um webhook com assinatura falsa. A resposta deve ser 401.
4. Corte a rede durante a cobrança e repita o pedido. Não pode haver cobrança dupla.

### FEAT-022 - Antifraude real e revisão manual

Integração com antifraude (ex.: Cybersource, Konduto), listas internas de bloqueio e revisão manual. No cartão, o valor é capturado ou cancelado após a decisão do time. Hoje a revisão sem resposta vira recusa.

**História:** Eu como dono da empresa, quero barrar compras suspeitas e revisar as duvidosas, para que eu reduza o prejuízo com fraude sem perder bons clientes.

**Definition of Done**

- O antifraude real decide aprovar, recusar ou revisar.
- As listas de bloqueio são editáveis no backoffice.
- Compra em revisão fica reservada no cartão, sem captura.
- A decisão do time captura ou cancela o valor.
- Há prazo máximo para a revisão, menor que o prazo da reserva do cartão.

**Como testar**

1. No ambiente de testes, envie compras de aprovação, recusa e revisão.
2. Inclua um CPF na lista de bloqueio e tente comprar.
3. Aprove uma revisão e confira a captura e a liquidação.
4. Recuse outra e confira o cancelamento.

### FEAT-023 - Bancos liquidantes reais

Troca os bancos simulados por bancos de verdade, com horário bancário, saldo e plano B reais.

**História:** Eu como cliente, quero que meu débito seja pago no órgão por um banco real, para que ele saia do meu nome.

**Definition of Done**

- Pelo menos dois bancos reais, para manter o plano B.
- O pagamento pode ser consultado pela chave do item.
- Horário, feriados e saldo são respeitados.
- Comprovante de pagamento guardado.
- Resultado incerto nunca vai para o plano B.

**Como testar**

1. No ambiente de testes do banco, liquide um boleto e confira o comprovante.
2. Simule fora do horário e saldo zerado e confira o plano B.
3. Corte a rede no meio do pagamento. O item é reagendado e consultado, sem pagar de novo.

## Dados

### FEAT-024 - Banco NoSQL para logs e configurações

Um banco NoSQL (Firestore ou MongoDB) para guardar os logs de negócio, que hoje não são guardados, e as configurações flexíveis. O PostgreSQL fica com os dados de transação.

**Em aberto:** Firestore ou MongoDB?

**História:** Eu como pessoa do time de suporte, quero consultar os logs de negócio antigos, para que eu explique ao cliente o que aconteceu.

**Definition of Done**

- Banco escolhido e disponível no ambiente local.
- Logs de negócio gravados sem atrasar o fluxo principal.
- Configurações lidas do novo banco, com o valor padrão do código como reserva.
- Prazo de guarda definido e sem dados pessoais abertos.
- Se o NoSQL cair, consulta e pagamento continuam.

**Como testar**

1. Faça uma consulta e um pagamento e busque os logs pelo protocolo.
2. Reinicie o ambiente. Os logs devem continuar lá.
3. Pare o NoSQL e repita o fluxo. Deve funcionar.
4. Mude uma configuração e confira o efeito.

### FEAT-025 - Respostas dos provedores no Cloud Storage

As respostas brutas dos provedores viram arquivos JSON no Cloud Storage (GCS). O banco guarda só o caminho de cada arquivo, para as tabelas pararem de crescer.

**História:** Eu como pessoa do time de operação, quero guardar as respostas grandes em arquivos, para que o banco fique menor e mais barato.

**Definition of Done**

- As respostas novas vão para o storage e o banco guarda o caminho.
- As respostas antigas são migradas ou continuam legíveis.
- Os arquivos têm acesso restrito e prazo de guarda.
- Falha no storage não perde a resposta.

**Como testar**

1. No ambiente local, use um emulador do GCS.
2. Faça uma consulta e confira o arquivo e o caminho no banco.
3. Abra o arquivo e compare com a resposta do provedor.
4. Pare o emulador, consulte de novo e confira que a resposta não se perde.

### FEAT-026 - Histórico de eventos no BigQuery

Histórico permanente dos eventos no BigQuery (banco para análise), para relatórios e conciliação.

**História:** Eu como gestor, quero analisar o histórico de pedidos e pagamentos, para que eu confira o dinheiro e decida com base em números.

**Definition of Done**

- Todos os eventos chegam ao BigQuery.
- Evento repetido não conta duas vezes nas consultas.
- Sem dados de cartão e com dados pessoais mascarados.
- Falha no envio não afeta consulta nem pagamento.
- Há uma consulta pronta de conciliação.

**Como testar**

1. Em um projeto GCP de testes, faça três pedidos.
2. Confira os eventos de cada um no BigQuery.
3. Reenvie um evento e confira que o total não muda.
4. Compare a soma dos pagamentos com o PostgreSQL.

### FEAT-027 - Migrations do banco

Migrations (scripts que mudam o banco sem apagar os dados), com Alembic. Hoje mudar uma tabela exige recriar o banco.

**História:** Eu como desenvolvedor, quero mudar tabelas sem recriar o banco, para que eu publique versões novas sem perder dados.

**Definition of Done**

- Cada API com banco tem suas migrations e uma versão inicial.
- As migrations rodam antes de a API subir.
- O `create_all` deixa de criar as tabelas.
- Mudanças de configuração padrão também são migradas.
- O passo para quem já tem banco local está documentado.

**Como testar**

1. Suba do zero e confira as tabelas.
2. Crie dados, adicione uma coluna por migration e suba de novo.
3. Confira que os dados continuam e a coluna existe.
4. Rode as migrations duas vezes. A segunda não pode mudar nada.

## Observabilidade

### FEAT-028 - Traces com OpenTelemetry e Jaeger

Cada chamada HTTP e cada mensagem vira um trecho (span) do trace, para ver a jornada inteira em um gráfico. Reaproveita o `trace_id` que já existe.

**História:** Eu como desenvolvedor, quero ver a jornada de um pedido em um gráfico, para que eu ache rápido onde ele ficou lento ou falhou.

**Definition of Done**

- Todos os serviços enviam spans para o Jaeger local.
- O `trace_id` do gráfico é o mesmo dos logs.
- A jornada passa pelas filas sem se partir.
- O protocolo não é enviado a parceiros.
- Jaeger fora do ar não afeta o sistema.

**Como testar**

1. Faça consulta, PIX e liquidação.
2. Copie o `X-Trace-Id` e abra no Jaeger. Devem aparecer todos os serviços.
3. Force uma falha de provedor e confira o span com erro.
4. Pare o Jaeger e repita o fluxo.

### FEAT-029 - Métricas técnicas

Volume, taxa de erro e tempo de resposta por fetcher, gateway e banco, e por rota do `api-gateway`, incluindo pedidos bloqueados pelo rate limit.

**História:** Eu como pessoa do time de operação, quero ver a saúde de cada parceiro, para que eu aja antes de o cliente reclamar.

**Definition of Done**

- Métricas expostas por todos os serviços.
- Painel com volume, erro e tempo de resposta.
- Sem protocolo, placa ou outro dado pessoal nas métricas.
- Painel disponível no ambiente local.

**Como testar**

1. Faça consultas e pagamentos e confira os números no painel.
2. Use `MOCK_PROVIDER_A_FAILURE=unavailable` e veja o erro do Provedor A subir.
3. Passe do limite de requisições e confira os bloqueios.

### FEAT-030 - Métricas de negócio

Sucesso da consulta, aprovação por gateway e forma de pagamento, decisões do antifraude, tempo até liquidar, itens por status e itens em manual.

**História:** Eu como gestor, quero acompanhar os indicadores do negócio, para que eu veja onde estamos perdendo venda.

**Definition of Done**

- Todos os indicadores acima aparecem em um painel.
- Os números batem com o banco de dados.
- As métricas reagem às mudanças de status já existentes (Observer), sem acoplar a regra.
- Cada indicador tem uma explicação simples.

**Como testar**

1. Faça um pedido aprovado, um recusado (`MOCK_CARD_A_RESULT=decline`) e um em manual.
2. Confira cada indicador no painel.
3. Compare os itens por status com uma consulta no banco.

### FEAT-031 - Alertas e metas de serviço

Alertas com metas de nível de serviço (SLO, o objetivo de funcionamento combinado): queda de sucesso da consulta, circuit breaker aberto, nenhum fetcher disponível, DLQ com mensagens e item esperando liquidação há muito tempo.

**História:** Eu como pessoa do time de operação, quero ser avisado quando algo sair do normal, para que eu resolva antes de afetar muitos clientes.

**Definition of Done**

- As metas e os limites de cada alerta estão definidos.
- Os cinco alertas disparam e se encerram sozinhos.
- O aviso chega a um canal do time, com o que fazer.
- Uma falha curta e isolada não gera alerta.

**Como testar**

1. Derrube os dois provedores e confira os alertas de fetcher e circuit breaker.
2. Publique uma mensagem inválida e confira o alerta de DLQ.
3. Deixe os bancos fora do horário além do limite e confira o alerta de item parado.
4. Volte ao normal e confira o encerramento.

### FEAT-032 - Monitoramento do site

Erros no Firebase Crashlytics para web (com o `trace_id` da última chamada), tempo de carregamento no Firebase Performance Monitoring e funil no Google Analytics for Firebase (consulta feita, simulação vista, pagamento iniciado e aprovado). O Crashlytics para web ainda está em prévia pública.

**História:** Eu como gestor de produto, quero saber onde o cliente desiste ou encontra erro, para que eu melhore o site.

**Definition of Done**

- Os erros chegam com o `trace_id`.
- Os quatro passos do funil são registrados.
- Nenhum evento leva placa, protocolo, CPF ou dado de cartão.
- O cliente é informado e consente com a coleta (LGPD).

**Como testar**

1. Em um projeto Firebase de testes, complete uma compra e confira o funil.
2. Force um erro na tela e confira o registro e o `trace_id`.
3. Recuse o consentimento e confira que nada é enviado.

## Infraestrutura e entrega

### FEAT-033 - Pub/Sub e Cloud Tasks

Novos Adapters de `MessageBus` (filas) e `Scheduler` (entrega agendada) para usar Pub/Sub e Cloud Tasks em produção, no lugar do RabbitMQ.

**História:** Eu como pessoa do time de operação, quero usar filas gerenciadas, para que eu não precise cuidar de um servidor de filas.

**Definition of Done**

- A troca é feita só pela variável `MESSAGE_BROKER`, sem mudar regra de negócio.
- Mensagem com erro vai para a fila de erro após 5 entregas.
- A liquidação continua um item por vez em cada pedido.
- Entrega agendada funciona para retry, expiração e conferência da cobrança.
- O RabbitMQ continua funcionando no ambiente local.

**Como testar**

1. Rode a jornada completa com o emulador do Pub/Sub e um projeto GCP de testes para o Cloud Tasks.
2. Envie a mesma mensagem duas vezes. O efeito deve ser um só.
3. Force um erro no consumidor e confira a fila de erro.
4. Confira um retry agendado e a expiração de um pedido.
5. Volte para `rabbitmq` e rode os testes.

### FEAT-034 - Infraestrutura como código

Terraform no GCP: Load Balancer com Cloud Armor (proteção contra ataques), PostgreSQL gerenciado, Memorystore for Redis, Secret Manager (cofre de segredos) e Firebase Hosting para o site.

**História:** Eu como desenvolvedor, quero criar o ambiente a partir de código, para que eu o recrie igual, sem cliques manuais.

**Definition of Done**

- Um comando cria o ambiente inteiro do zero.
- Segredos só no Secret Manager.
- Banco e Redis sem acesso pela internet.
- Só o `api-gateway` e o site ficam públicos.
- Backup do banco e custo estimado documentados.

**Como testar**

1. Rode `terraform plan` e depois `terraform apply` em um projeto de testes.
2. Rode `plan` de novo. Não pode haver mudança.
3. Tente acessar o banco pela internet. Deve falhar.
4. Destrua e recrie o ambiente.

### FEAT-035 - Deploy no GKE ou Cloud Run

Cada serviço tem seu deploy, com mais instâncias conforme o tamanho da fila. A opção principal é o GKE (Kubernetes do Google). A outra é o Cloud Run.

**Em aberto:** GKE ou Cloud Run?

**História:** Eu como pessoa do time de operação, quero que os serviços cresçam sozinhos nos picos, para que o cliente não sinta lentidão.

**Definition of Done**

- Um deploy por serviço, com verificação de saúde.
- Escala automática pelo tamanho da fila.
- Publicar versão nova não derruba o serviço.
- Voltar à versão anterior está documentado.

**Como testar**

1. Publique no ambiente de testes e rode a jornada completa.
2. Gere muitas consultas e veja as instâncias aumentarem e depois diminuírem.
3. Publique uma versão nova durante o teste, sem erro para o cliente.
4. Faça o retorno à versão anterior.

### FEAT-036 - CI/CD no GitHub Actions

Testes e build a cada pull request e deploy a cada merge na `main`. O acesso ao GCP usa Workload Identity Federation (sem chave guardada no GitHub).

**Em aberto:** quantos ambientes além de produção, como homologação?

**História:** Eu como desenvolvedor, quero testes e deploy automáticos, para que eu entregue com segurança e sem passos manuais.

**Definition of Done**

- Todo repositório tem seu pipeline.
- Pull request com teste quebrado não pode ser mesclado.
- Merge na `main` publica sozinho.
- Nenhuma chave do GCP guardada no GitHub.
- Mudança na biblioteca comum testa os serviços que a usam.

**Como testar**

1. Abra um pull request com um teste quebrado. O merge deve ser bloqueado.
2. Corrija, faça o merge e confira a versão publicada.
3. Procure chaves nos segredos do GitHub. Não pode haver chave do GCP.

### FEAT-037 - Rate limit dos fetchers no Redis

Hoje o limite de chamadas a cada provedor é dividido por pod (instância), em memória. Passa a ser um balde de fichas (token bucket) no Redis, único para todos os pods. Os detalhes estão em [Infraestrutura e entrega](README.md#infraestrutura-e-entrega).

**História:** Eu como pessoa do time de operação, quero um limite único por provedor para todas as instâncias, para que nenhuma cota seja desperdiçada nem ultrapassada.

**Definition of Done**

- O total de chamadas nunca passa do limite, com qualquer número de pods.
- Retirar fichas é uma operação atômica (script Lua).
- Cada pod reserva um lote pequeno (ex.: 5 fichas) e descarta o que não usar em poucos segundos.
- Sem Redis, volta à divisão em memória e a consulta continua.

**Como testar**

1. Suba 4 instâncias do `fetch-strategies` com limite de 120 chamadas por minuto.
2. Concentre o pico em uma instância. Ela deve conseguir usar as 120.
3. Distribua o pico entre as 4. O total não pode passar de 120.
4. Pare o Redis e confira que as consultas continuam, com limite mais conservador.

## Relacionados

- [README.md](README.md#melhorias-futuras): origem das features.
- [AGENTS.md](AGENTS.md): arquitetura global e regras comuns.
- [docs/debitos-veiculares.md](docs/debitos-veiculares.md): regras por estado, fontes, gateways e liquidação.
