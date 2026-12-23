# Débitos veiculares

> **Referência para melhorias futuras:** a primeira entrega usa só a placa, os débitos de IPVA e multa com as regras do [task.pdf](task.pdf) para todo o país, e provedores simulados (mocks). As fontes, regras por estado, gateways, antifraude e bancos descritos aqui servem de base para quando as integrações reais entrarem (ver [Melhorias futuras](../README.md#melhorias-futuras)).

Guia sobre debitos veículares no Brasil

## Conceitos (1 minuto)

| Termo | O que significa |
|-------|-----------------|
| **Fetcher** | Fonte que consulta e/ou gera boleto dos débitos (DETRAN, banco parceiro, WDAPI, etc.), Temos o nome do fetcher a prioridade (se 4 fetchers de SP tiver prioridade 1 distribui 25% das requisições para cada), timeout, rate limit (100requests/s) |
| **Consulta** | Listar os débitos do veículo |
| **Boleto do débito** | Gerar o boleto/código de barras do DETRAN ou órgão — diferente do checkout (cartão/PIX do cliente). Em geral via `POST /bills` no microserviço da UF; o boleto precisa ser do **mesmo fetcher** (ou mesma família de ids) da consulta |
| **Fetcher de boleto** | Subconjunto dos fetchers que **gera/puxa** o boleto dos débitos consultados. Consulta-only (ex.: AutoRadar em quase todos os estados) **não** emite boleto |
| **Enrichment** | Completar dados do veículo (dono, restrições, licenciamento) |
| **depends_on** | Só pode pagar este débito depois de pagar outros |
| **distinct** | Não dá para selecionar estes débitos juntos (ex.: IPVA à vista e parcelado do mesmo ano) |
| **unwanted_debt** | Débito ocultado / removido da lista (não aparece para o cliente) |

### Como ler as “Regras” abaixo (bem simples)

Na prática, as regras de seleção/pagamento fazem só três coisas:

1. **Exclusivos** — se escolher A, não pode escolher B ao mesmo tempo (ex.: IPVA à vista **ou** parcelado do mesmo ano).
2. **Ordem / dependência** — para pagar A, precisa pagar B antes (ex.: parcela 2 só depois da parcela 1; licenciamento só depois das multas).
3. **Esconder** — algum débito some da lista em certas condições.

---

## Tipos de débito (vocabulário)

| Nome | O que é |
|------|---------|
| **Multa** | Infração de trânsito estadual |
| **Multa RENAINF** | Multa de outro estado (sistema nacional) — destaque em SP |
| **IPVA** | Imposto do veículo (à vista / cota única ou parcelado) |
| **Licenciamento** | Taxa anual para circular / emitir CRLV |
| **DPVAT / seguro** | Seguro obrigatório (quando ainda cobrado no estado) |
| **Dívida ativa** | Débito inscrito em dívida ativa (comum BA, MA, PI, SP) |
| **Taxa de transferência** | Custo de transferência de propriedade (SP) |
| **Serviços / taxas** | Bombeiros, CRLV avulso, honorários, etc. |

---

# Parte 1 — Por estado (consulta e pagamento de débitos)

Para cada UF: **fetchers** (consulta), **boleto** (quem gera/puxa o código de barras), **o que retornam**, **regras de seleção/pagamento**, **enrichment** relevante.

---

### AC — Acre

| | |
|--|--|
| **Fetchers** | DETRAN AC |
| **Boleto** | DETRAN AC — caminho único de consulta e `/bills` |
| **Tipos** | Multa, IPVA, Licenciamento, DPVAT |
| **Uso** | Consulta e boleto; confirmação de pagamento |
| **Regras** | • IPVA **à vista** e **parcelado** do **mesmo ano** são exclusivos (não dá para escolher os dois) |
| **Enrichment** | Restrições via Senatran  |

---

### AL — Alagoas

| | |
|--|--|
| **Fetchers** | DETRAN AL; SEFAZ AL (IPVA) |
| **Boleto** | DETRAN AL  — `/bills` → (IPVA via SEFAZ) |
| **Tipos** | Multa, IPVA, Licenciamento, DPVAT |
| **Uso** | Consulta e boleto |
| **Regras** | • Licenciamento depende de **outros licenciamentos**<br>• Licenciamento depende de **todas as multas** |
| **Enrichment** | Restrições via Senatran |

---

### AM — Amazonas

| | |
|--|--|
| **Fetchers** | DETRAN AM |
| **Boleto** | DETRAN AM — caminho único de consulta e `/bills` |
| **Tipos** | Multa, IPVA, Licenciamento, DPVAT, Serviços/taxas |
| **Uso** | Consulta e boleto; débitos não-IPVA podem compartilhar boleto |
| **Regras** | • IPVA à vista × parcelado do **ano atual** são exclusivos<br>• IPVA parcelado **não pode** ser selecionado junto com licenciamento, multas ou serviços<br>• Parcelas de IPVA do ano atual em **ordem** (precisa da anterior)<br>• Licenciamento, multa e serviço dependem uns dos outros **e** do IPVA à vista |
| **Enrichment** | Restrições via Senatran  |

---

### AP — Amapá

| | |
|--|--|
| **Fetchers** | WDAPI |
| **Boleto** | WDAPI — `/bills`  |
| **Tipos** | Débitos veiculares via parceiro WDAPI |
| **Uso** | Consulta e Boleto |
| **Regras** | • IPVA à vista × parcelado do **mesmo ano** são exclusivos<br>• Parcelas de IPVA em **ordem** (cadeia) |
| **Enrichment** | Restrições via Senatran  |

---

### BA — Bahia

| | |
|--|--|
| **Fetchers** | Bradesco; SEFAZ; Reddish (scraper); DNIT (multas federais) |
| **Boleto** | Tipicamente **Bradesco**. SEFAZ e Reddish são sobretudo **consulta**;  |
| **Tipos** | Multa, IPVA, Licenciamento; **Dívida ativa** (via scraper, em cenários específicos) |
| **Uso** | Consulta em várias fontes; boleto tipicamente via Bradesco |
| **Regras** | • IPVA à vista de um ano depende dos IPVAs à vista de **anos anteriores**<br>• Licenciamento depende de: licenciamentos de anos anteriores, IPVAs à vista até aquele ano e **multas**<br>• Dívida ativa: o **débito principal** e o **honorário** do mesmo ano dependem um do outro |
| **Enrichment** | N/A |

---

### CE — Ceará

| | |
|--|--|
| **Fetchers** | DETRAN CE + SEFAZ (IPVA) |
| **Boleto** | DETRAN CE + SEFAZ (IPVA) — caminho único; `/bills`  |
| **Tipos** | Multa, IPVA, Licenciamento, DPVAT/seguro, Serviços (ex.: CRLV) |
| **Uso** | Consulta e boleto; DPVAT/CRLV podem entrar no documento do licenciamento |
| **Regras** | • IPVA à vista × parcelado do mesmo ano são exclusivos<br>• Parcelas de IPVA em ordem<br>• Licenciamento, serviços e seguro dependem uns dos outros **e** das multas |
| **Enrichment** | Restrições Senatran; |

---

### DF — Distrito Federal

| | |
|--|--|
| **Fetchers** | Débito Direto; WDAPI; DETRAN/scraper; AutoRadar; SEFAZ DF |
| **Boleto** | `WDAPI`, `DebitoDireto`, `DetranScrapper`, `Detran` (SEFAZ IPVA). **AutoRadar** é **consulta-only**.  |
| **Tipos** | Multa, IPVA, Licenciamento, DPVAT/seguro; extras SEFAZ (tributos além do DETRAN clássico) |
| **Uso** | Consulta e Boleto |
| **Regras** | • IPVA à vista × parcelado do mesmo ano são exclusivos<br>• Licenciamento do **ano atual** depende de IPVA à vista e multas com vencimento até a data do licenciamento<br>• Licenciamento do ano atual **não pode** ir junto com IPVA parcelado<br>• Parcelas de IPVA em ordem |
| **Enrichment** | N/A |

---

### ES — Espírito Santo

| | |
|--|--|
| **Fetchers** | DETRAN ES; AutoRadar (consulta) |
| **Boleto** | DETRAN ES — `/bills`. **AutoRadar** é **consulta-only** |
| **Tipos** | Multa, IPVA (à vista e parcelado), Licenciamento, DPVAT |
| **Uso** | Consulta e boleto; confirmação de pagamento |
| **Regras** | • IPVA à vista × parcelado do **mesmo ano** são exclusivos<br>• Parcelas de IPVA em ordem<br>• Licenciamento depende dos débitos marcados como do **exercício** |
| **Enrichment** | N/A |

---

### GO — Goiás

| | |
|--|--|
| **Fetchers** | DETRAN GO |
| **Boleto** | DETRAN GO  — `/bills`  |
| **Tipos** | Multa, IPVA, Licenciamento, DPVAT |
| **Uso** | Consulta e boleto; há janela horária em que a consulta pode ser bloqueada |
| **Regras** | • IPVA à vista × parcelado do **mesmo ano** são exclusivos |
| **Enrichment** | Licenciamento com módulo próprio |

---

### MA — Maranhão

| | |
|--|--|
| **Fetchers** | DETRAN MA; SEFAZ MA |
| **Boleto** | `Detran`, `SefazMA` — `/bills`  |
| **Tipos** | Multa, IPVA (inclui variantes como TAP), Licenciamento; **Dívida ativa**  |
| **Uso** | Consulta e Boleto |
| **Regras** | • IPVA à vista × parcelado do mesmo ano são exclusivos<br>• Licenciamento depende de **todas as multas** |
| **Enrichment** | N/A |

---

### MG — Minas Gerais

| | |
|--|--|
| **Fetchers** | Santander; Bradesco; Scraper DETRAN; APPMG; AutoRadar; WDAPI/DNIT (parcial) |
| **Boleto** | `DetranScrapper`, `Detran` (APPMG), `Santander`. **AutoRadar** é **consulta-only**.  |
| **Tipos** | Multa, IPVA, Licenciamento, DPVAT; dívida ativa em alguns cenários |
| **Uso** | Cadeia com fallback entre bancos e scraper |
| **Regras** | • IPVA à vista × parcelado do mesmo ano são exclusivos<br>• Parcelas de IPVA em ordem |
| **Enrichment** | Restrições (InfoCar/CheckTudo);  |

---

### MS — Mato Grosso do Sul

| | |
|--|--|
| **Fetchers** | DETRAN MS; Banco do Brasil |
| **Boleto** | **DETRAN MS** — `/bills`. **BB** consulta e liquida por **renavam sem guia** — não gera boleto/guia |
| **Tipos** | Multa, IPVA, Licenciamento, DPVAT |
| **Uso** | Consulta e boleto (DETRAN); BB é caminho de liquidação por renavam |
| **Regras** | • Comportamento esperado no produto: IPVA à vista × parcelado exclusivos; parcelas em cadeia; licenciamento e multa se relacionam |
| **Enrichment** | N/A |

---

### MT — Mato Grosso

| | |
|--|--|
| **Fetchers** | DetranNet; DETRAN; WDAPI; AutoRadar |
| **Boleto** | `DetranNet, `Detran`, `WDApi`. **AutoRadar** é **consulta-only**  |
| **Tipos** | Multa, IPVA, Licenciamento, DPVAT |
| **Uso** | Consulta e boleto; múltiplas fontes com preferência DetranNet |
| **Regras** | • Licenciamentos dependem **uns dos outros** |
| **Enrichment** | Restrições Senatran;  |

---

### PA — Pará

| | |
|--|--|
| **Fetchers** | WDAPI; caminho Crediário/DETRAN |
| **Boleto** | `WDAPI` + caminho Crediário/DETRAN — `/bills` |
| **Tipos** | Multa, IPVA, Licenciamento, DPVAT, Serviços |
| **Uso** | Consulta e boleto via WDAPI |
| **Regras** | • **Todos** os débitos dependem uns dos outros (na prática, seleção conjunta) |
| **Enrichment** | Restrições via Senatran |

---

### PB — Paraíba

| | |
|--|--|
| **Fetchers** | DETRAN PB |
| **Boleto** | DETRAN + `WDAPI` |
| **Tipos** | Multa, Licenciamento, DPVAT, IPVA, Serviços/taxa bombeiros |
| **Uso** | Consulta e boleto; CPF/CNPJ costuma ser obrigatório |
| **Regras** | • IPVA à vista × parcelado do mesmo ano são exclusivos<br>• Parcelas de IPVA em ordem<br>• Taxas, licenciamento e serviços dependem uns dos outros **e** das multas (não do IPVA)<br>• Multas dependem **umas das outras** |
| **Enrichment** | Restrições Senatran;  |

---

### PE — Pernambuco

| | |
|--|--|
| **Fetchers** | DETRAN PE |
| **Boleto** | `Detran` — caminho único de consulta e `/bills` |
| **Tipos** | Multa, IPVA, Licenciamento, Serviços (bombeiros) |
| **Uso** | Consulta e boleto; documento do proprietário obrigatório |
| **Regras** | • Comportamento esperado no produto: IPVA à vista × parcelado exclusivos; cotas em cadeia; |
| **Enrichment** | N/A |

---

### PI — Piauí

| | |
|--|--|
| **Fetchers** | SEFAZ + Banco do Brasil |
| **Boleto** | **SEFAZ** (IPVA) — `/bills`. Lado **BB** de `SefazBB` é parcial (multas/licenciamento) e **não** é o gerador de boleto de IPVA |
| **Tipos** | IPVA (à vista/parcelado); Multa; Licenciamento; **Dívida ativa** (+ honorários/serviços) |
| **Uso** | IPVA via SEFAZ; BB parcial (multas/licenciamento); boleto de IPVA é o foco SEFAZ |
| **Regras** | • IPVA à vista × parcelado do mesmo ano são exclusivos<br>• Parcelas de IPVA em ordem<br>• Dívida ativa e serviços do **mesmo ano** dependem um do outro |
| **Enrichment** | Restrições via Senatran |

---

### PR — Paraná

| | |
|--|--|
| **Fetchers** | DETRAN; WDAPI; Bradesco; Rendimento; AutoRadar (consulta) |
| **Boleto** | `Detran`, `DetranBradesco`, `WdApi`. **Rendimento** e **AutoRadar** são **consulta-only** |
| **Tipos** | Multa, IPVA (à vista e parcelado), Licenciamento, DPVAT; dívida ativa / IPVA TAP nas regras |
| **Uso padrão** | Consulta e Boleto |
| **Regras** | • IPVA à vista × parcelado do mesmo ano são exclusivos<br>• Parcelas de IPVA em ordem<br>• IPVA à vista de um ano depende dos IPVAs à vista de **anos anteriores**<br>• Licenciamento depende de: **multas**, IPVAs (à vista/parcelado/TAP), **dívida ativa** e outros licenciamentos |
| **Enrichment** | N/A |

---

### RJ — Rio de Janeiro

| | |
|--|--|
| **Fetchers** | Scraper (SEFAZ IPVA + Bradesco); AutoRadar; WDAPI |
| **Boleto** | Scrapers nativos / BrowserAPI no `/bills` (SEFAZ IPVA + Bradesco multas/licenciamento).  |
| **Tipos** | Multa, IPVA, Licenciamento |
| **Uso** | Consulta e boleto; documento do proprietário costuma ser obrigatório |
| **Regras** | • IPVA à vista × parcelado do mesmo ano são exclusivos<br>• Parcelas de IPVA em ordem<br>• Licenciamento depende do IPVA (à vista se existir; senão, parcelado) até o ano do licenciamento<br>• Licenciamento também depende de **multas vencidas** e de licenciamentos de **anos anteriores** |
| **Enrichment** | N/A |

---

### RN — Rio Grande do Norte

| | |
|--|--|
| **Fetchers** | DETRAN RN |
| **Boleto** | DETRAN RN — caminho único de consulta e `/bills` |
| **Tipos** | Multa, IPVA, Licenciamento, DPVAT |
| **Uso** | Consulta e boleto |
| **Regras** | • IPVA à vista × parcelado do mesmo ano são exclusivos<br>• Parcelas de IPVA em ordem |
| **Enrichment** | Restrições via Senatran |

---

### RO — Rondônia

| | |
|--|--|
| **Fetchers** | DETRAN RO; SEFIN (IPVA) |
| **Boleto** | `Detran`, `SefinScrapper` |
| **Tipos** | Multa, IPVA, Licenciamento, DPVAT, Serviços |
| **Uso** | Consulta e boleto;  |
| **Regras** | • Sem regras |
| **Enrichment** | — |

---

### RR — Roraima

| | |
|--|--|
| **Fetchers** | DETRAN RR |
| **Boleto** | DETRAN RR — caminho único de consulta e `/bills` |
| **Tipos** | Multa, IPVA, Licenciamento, DPVAT |
| **Uso** | Consulta e boleto; confirmação de pagamento |
| **Regras** | • IPVA à vista × parcelado do **mesmo ano** são exclusivos |
| **Enrichment** | Restrições via Senatran |

---

### RS — Rio Grande do Sul

| | |
|--|--|
| **Fetchers** | DETRAN RS; Banco do Brasil; WDAPI |
| **Boleto** | `DetranRS`; `BB` e `WDAPI` (bills via serviço WDAPI de boletos) |
| **Tipos** | Multa, IPVA, Licenciamento, DPVAT |
| **Uso** | Consulta e boleto com fallback entre fontes |
| **Regras** | • IPVA à vista × parcelado do mesmo ano são exclusivos<br>• Parcelas de IPVA em ordem<br>• Licenciamento depende do IPVA (à vista se existir; senão, parcelado)<br>• Licenciamento também depende de certas **multas vencidas** e de licenciamentos de anos anteriores |
| **Enrichment** | N/A |

---

### SC — Santa Catarina

| | |
|--|--|
| **Fetchers** | Rendimento; Banco do Brasil |
| **Boleto** | `Rendimento` — **código de barras já vem no `/debts`**; `/bills` no SC é caminho de **pagamento/liquidação**, não emissão de guia |
| **Tipos** | Multa, IPVA, Licenciamento |
| **Uso** | Consulta e boleto; fluxo principal via Rendimento |
| **Regras** | • IPVA à vista × parcelado do mesmo ano são exclusivos<br>• Parcelas de IPVA em ordem |
| **Enrichment** | N/A |

---

### SE — Sergipe

| | |
|--|--|
| **Fetchers de débitos** | N/A |
| **Boleto** | **Não há**  |
| **Regras** | • Sem Regras |
| **Enrichment** | N/A |

---

### SP — São Paulo

| | |
|--|--|
| **Fetchers** | Daycoval; Rendimento; Bradesco; Banco do Brasil; SEFAZ; IPVA PIX; DataCube; AutoRadar |
| **Boleto** | **Só** `Daycoval`e `PagueVeloz`. **Consulta-only** (não emitem boleto): `Rendimento`, `RendimentoTickets`, `SpiderSP`, `AutoRadar`, `Bradesco`, `BB`, `Sefaz`, `Datacube`.  |
| **Tipos** | Multa, **Multa RENAINF**, IPVA, Licenciamento, Taxa de transferência; Dívida ativa em alguns cenários |
| **Uso** | Maior variedade de fontes; escolha depende de placa, canal e disponibilidade |
| **Regras** | • IPVA à vista × parcelado do **ano atual** (e também de **ano futuro**) são exclusivos<br>• Há diferença entre IPVA à vista **com desconto** e **sem desconto** (não misturam)<br>• Parcelas de IPVA do ano atual em ordem<br>• Licenciamento do ano atual depende do IPVA à vista (com lógica de desconto)<br>• Licenciamento de anos anteriores depende de IPVA vencido (parcelado ou à vista) e de **multas vencidas**<br>• Licenciamento de **ano futuro** depende de IPVA à vista futuro e multa vencida; em alguns casos some da lista se não houver IPVA daquele ano<br>• Se existir **taxa de transferência**: licenciamento e taxa dependem um do outro (e de multas / IPVAs ligados) |
| **Enrichment** | N/A |

---

### TO — Tocantins

| | |
|--|--|
| **Fetchers** | DETRAN/spider; Banco do Brasil (via WDAPI) para IPVA |
| **Boleto** | Spider DETRAN (não-IPVA); WDAPI. `BB` / `WDApi` **não** são usados em `/bills` |
| **Tipos** | Multa, IPVA, Licenciamento, Serviços |
| **Uso** | IPVA via BB; demais débitos via DETRAN/WDAPI; documento obrigatório |
| **Regras** | • Débitos que **não são IPVA** (multa, licenciamento, serviços etc.) dependem **uns dos outros**<br>• Na prática, não-IPVA costumam andar juntos no mesmo boleto |
| **Enrichment** | Restrições via Senatran |

---

### Federal (fora de UF)

| | |
|--|--|
| **Fetchers** | DNIT (e correlatos) |
| **Boleto** | `Dnit` — `/bills`  |
| **Tipos** | Multas federais / nacionais |
| **Uso** | Complementa estados que embutem DNIT (ex.: SP, DF, RJ, BA, MG) |

---

## Enrichment de veículo (visão geral)

Não é “fetcher de débito”, mas responde *“de onde vêm os dados do carro?”*

| Fontes principais | Observação |
|-------------------|------------|
| WDAPI (puxa placa / nacional), Valido Cadastro, MTIX, DataCube, InfoCar, CheckTudo, Senatran | Quase todos os estados: placa + RENAVAM; CE/MT pedem chassi; PB/PE/RJ pedem documento. Restrições: estados “próprios” (SP, PR, SC, MG, RJ, ES, MS, PE) ou Senatran (lista do Norte/Nordeste + SE, etc.) |

---

## Anticaptchas (quebra de captcha nos scrapers)

Scrapers que batem em DETRAN/SEFAZ/banco parceiro pede o tipo de captcha (e, às vezes, um provedor preferido); o orquestrador tenta provedores com circuit breaker e fallback.

### Provedores disponíveis hoje

| Provedor | ID no orquestrador | Tipos que resolve | Papel típico |
|----------|--------------------|-------------------|--------------|
| **Anti-Captcha** | `anticaptcha` | hCaptcha, imagem/texto, Cloudflare, reCAPTCHA v2/v3/Enterprise | Preferido no **reCAPTCHA v3 Enterprise** (Bradesco RJ); cobre a maioria dos tipos |
| **CapSolver** | `capsolver` | reCAPTCHA v2, imagem/texto, reCAPTCHA v3 Enterprise | Fallback forte no v3 Enterprise (antes do CapMonster) |
| **CapMonster** | `capmonster` | hCaptcha, imagem/texto, Cloudflare, reCAPTCHA v2/Enterprise/v3 Enterprise | Preferido no **hCaptcha da SEFAZ AL**;  |
| **2Captcha** | `twocaptcha` | hCaptcha, imagem/texto, Cloudflare, reCAPTCHA v2/v3/Enterprise | Preferido na **imagem da SEFAZ RJ (IPVA)**; último recurso no v3 Enterprise |
| **CaptchaAI** | `captchaai` | hCaptcha, imagem/texto, reCAPTCHA v2 | Fallback em imagem/hCaptcha/v2 quando os outros falham |

**Ordem de fallback no reCAPTCHA v3 Enterprise** (após o preferido do caller): Anti-Captcha → CapSolver → CapMonster → 2Captcha.

### Onde o captcha aparece na consulta de débitos

| UF / fluxo | Tipo de captcha | Preferência explícita | Observação |
|------------|-----------------|------------------------|------------|
| **AL** — SEFAZ (IPVA) | hCaptcha | CapMonster | Via orchestrator |
| **PR** — SEFAZ / DETRAN | reCAPTCHA v2 | — (default do orchestrator) | |
| **RJ** — Bradesco DETRAN | reCAPTCHA v3 Enterprise e/ou imagem | Anti-Captcha no Enterprise (com A/B e fallback) | Caso mais sensível a qualidade do token |
| **RJ** — SEFAZ (IPVA) | Imagem → texto | 2Captcha | |
| **RO** — SEFIN (IPVA) | Imagem → texto | — (default do orchestrator) | |
| **TO** — DETRAN spider | reCAPTCHA v2 | — (default do orchestrator) | |

**Regra de bolso:** consulta com scraper HTML → quase sempre passa pelo captcha orchestrator. Fontes tipo WDAPI/banco API costumam **não** depender desses anticaptchas.

---

# Parte 2 — Pagamento do pedido (checkout)

Aqui é o **pagamento do cliente** na plataforma (cartão, PIX, boleto de cobrança), não o boleto do DETRAN.

## Gateways (o que cada um faz hoje)

| Gateway | O que faz | Como é usado hoje |
|---------|-----------|-------------------|
| **Getnet** | Adquirente de cartão | Principal caminho de **crédito**; também **wallet** (Google/Apple Pay) |
| **Adyen** | Adquirente internacional | **Crédito**, **PIX** e **boleto** |
| **Mercado Pago** | Conta / adquirente | **Crédito**, **PIX**, **boleto**, assinaturas e combinações (ex.: PIX + cartão) |
| **Cielo** | Adquirente de cartão | **Crédito** em rotas/estados específicos |
| **Santander PIX** | Emissor de PIX | Pagamento via **PIX** |
| **Bradesco PIX** | Emissor de PIX | **PIX**  e também proxy  |
| **PagSeguro** | Adquirente | **Crédito** (usado em alguns ambientes/rotas) |
| **Koin** | Crédito / boleto parcelado | **Boleto parcelado** |
| **Stark Bank** | Banking / PIX | **PIX** em fluxo de **assinatura** |
| **PayPal** | Carteira digital | Fluxos de pagamento ligados a crédito/carteira |
| **Ticketlog** | Benefício / frota | **Voucher** / frota |
| **Asaas** | Conta digital | Mais **repasse/oficina** do que checkout do consumidor final |
| **Transfeera / Rendimento** | Banking | Liquidação  |

> A escolha entre gateways no dia a dia depende de loja, bandeira, valor, tipo de pagamento e regras internas — o cliente final só vê o meio (cartão, PIX, boleto…).

---

## Formas de pagamento (negócio)

| Forma | Em uma frase |
|-------|----------------|
| **Cartão de crédito** | Mais usado; pode parcelar |
| **Cartão de débito** | Disponível no catálogo |
| **PIX** | Instantâneo; vários bancos/adquirentes atrás |
| **Boleto** | Cobrança tradicional |
| **Boleto parcelado** | Via Koin |
| **Wallet** | Google Pay / Apple Pay |
| **Voucher** | Benefício / frota |
| **Combinações** | Ex.: PIX + cartão, vários cartões, assinatura |


---

# Parte 3 — Antifraude

| Serviço | O que faz  |
|---------|----------------------|
| **Cybersource** | Análise de risco do pedido; padrão forte em produção e em wallet |
| **Konduto** | Alternativa / segunda opinião quando o primeiro motor pede revisão |
| **Riskified** | Pode ser ligado por configuração |
| **ClearSale** | Análise de fraude  |
| **Listas internas** | Bloqueio por cartão, e-mail, telefone, documento, placa |


---

# Parte 4 - Resiliencia a Falha

Em uma frase: **não dependem de uma fonte só** — se um fetcher ou um provedor de captcha cai, o sistema tenta outro.

### Fetchers (consulta de débitos)

Cada UF tem **várias fontes** (DETRAN, bancos, WDAPI, scrapers, etc.). A resiliência vem de:

1. **Vários fetchers por estado** — se o DETRAN falha, pode cair em banco/WDAPI/outro scraper (ex.: MG, RS, SP).
2. **Prioridade + balanceamento** — fetchers com a mesma prioridade dividem o tráfego (ex.: 4 com prioridade 1 → ~25% cada). Isso evita concentrar tudo em um único parceiro.
3. **Timeout e rate limit** — se um fetcher demora ou satura, a requisição não fica presa para sempre; outra rota pode assumir.

**Regra de bolso:** scrape HTML é mais frágil; APIs de banco/WDAPI costumam ser o “plano B” mais estável.

### Captchas (só nos scrapers)

1. **Vários provedores** — Anti-Captcha, CapSolver, CapMonster, 2Captcha, CaptchaAI.
2. **Fallback em cadeia** — se o preferido falha, tenta o próximo (no reCAPTCHA v3 Enterprise: Anti-Captcha → CapSolver → CapMonster → 2Captcha).
3. **Circuit breaker** — provedor ruim é “desligado” temporariamente para não gastar tempo/crédito nele.
4. **Quality gate (RJ/Bradesco)** — token rejeitado pelo site reduz o peso daquele provedor; há A/B por peso entre provedores, ou seja, em vez de mandar 100% das requisições para um provedor, o sistema sorteia qual provedor pedir o token, com chances desiguais..
5. **Proxy Residencial** — para evitar bloqueios usamos proxies residencias para consultar os sites.

Fontes tipo WDAPI/API de banco **não passam** por esse caminho de captcha — outra camada de resiliência: menos dependência de anticaptcha.

---

### Em resumo

| Se falhar… | O que acontece |
|------------|----------------|
| Um fetcher | Outro da mesma UF (prioridade/fallback) |
| Um anticaptcha | Próximo provedor no orchestrator |
| Muitos scrapers | Fontes API (banco/WDAPI) ainda cobrem parte dos estados |

Não é “nunca falha” — é **não colocar todos os ovos em um DETRAN ou em um CapMonster**.

---

## Parte 5 - Do débito na tela até o DETRAN/banco receber o dinheiro

### Visão em uma frase

O cliente **consulta** o que o veículo deve → **escolhe** o que pagar → **paga a Empresa** → a empresa **paga o órgão/banco** em nome do cliente (isso é a liquidação).

São duas coisas diferentes: o pagamento do cliente na loja, e o pagamento da empresa para o DETRAN/banco.

### 1) Consulta dos débitos

**Quem inicia:** o cliente (app/site), informando placa/Renavam e estado.

**O que acontece:**
1. O pedido de consulta chega no “cérebro” do negócio.
2. Esse cérebro escolhe **qual fonte** usar naquele estado (DETRAN, banco parceiro, WDAPI, etc.).
3. A fonte devolve a lista: multas, IPVA, licenciamento, etc.
4. A plataforma aplica **regras de negócio** do estado:
   - o que não pode ser escolhido junto (ex.: IPVA à vista e parcelado do mesmo ano);
   - o que depende de outro (ex.: licenciamento só depois das multas);
   - o que some da lista em certos casos.

**Se der erro na consulta:**
- tenta outra fonte do mesmo estado;
- se for site com captcha, tenta outro provedor de captcha;
- se nenhuma fonte responde bem, a consulta falha e o cliente vê erro / “tente de novo” — **ainda não há cobrança nem liquidação**.

### 2) Escolha e checkout

**Quem inicia:** o cliente, selecionando débitos e forma de pagamento (cartão, PIX, boleto da loja…).

**O que acontece:**
1. A plataforma monta o pedido com valor e itens.
2. Passa por **antifraude** (análise de risco).
3. Envia o pagamento para o **gateway** (quem processa cartão/PIX/boleto da loja).
4. Se aprovado, o pedido fica “pago pelo cliente”.

**Se der erro aqui:**
- antifraude rejeita → pedido não segue;
- gateway recusa cartão/PIX → cliente tenta de novo ou outro meio;
- **nada é liquidado no DETRAN** — a empresa só liquida depois que o dinheiro do cliente está confirmado.

### 3) Depois do pagamento: preparar a liquidação

Aqui a empresa precisa **pagar o débito de verdade** no órgão/banco.

Há dois caminhos típicos:

#### A) Já temos o boleto/código do DETRAN
Segue direto para liquidação.

#### B) Ainda precisamos gerar o boleto
1. Um serviço de geração pede o boleto na fonte do estado.
2. Com o boleto em mãos, dispara a liquidação.
3. Se a geração falhar de forma recuperável (fora do horário, instabilidade), **agenda nova tentativa** e tenta de novo depois.
4. Se esgotar as chances, o item fica para **trato manual** (time operacional/financeiro no Backoffice).

Enquanto isso, o status do item no painel mostra se está gerando, agendado ou aguardando liquidação.

### 4) Liquidação (pagar o DETRAN/banco)

**Quem inicia:** a própria plataforma, depois do pagamento do cliente (em geral com um pequeno atraso / fila).

**O que acontece, em ordem de negócio:**

1. **Escolhe o banco liquidador**
   Conforme estado, tipo de débito (boleto vs débito direto), origem da consulta e regras configuradas. Se o banco preferido estiver indisponível, pode cair em um **plano B**.

2. **Respeita horário bancário**
   Fora do horário ou em feriado → **agenda** para o próximo horário útil. Não é falha definitiva.

3. **Checa saldo / banco ativo**
   Sem saldo ou banco desligado → agenda nova tentativa (e pode alertar o time).

4. **Evita pagar duas vezes o mesmo pedido**
   Se outro item do mesmo protocolo já está sendo liquidado, essa mensagem **espera um pouco e tenta de novo** (é o papel da DLQ na prática: “segurar 10 segundos e reenviar”).
   Isso pode repetir por vários minutos.

5. **Executa o pagamento no banco parceiro**
   O banco confirma se o boleto/débito foi pago.

6. **Atualiza o pedido**
   Sucesso → item marcado como liquidado; comprovante quando o banco devolve.
   Depois disso, a parte contábil/ERP pode ser notificada (conciliação).

### 5) O que acontece se der erro na liquidação

| Situação | O que o negócio faz |
|----------|---------------------|
| Fora do horário / feriado | Agenda e tenta depois |
| Banco sem saldo / indisponível | Agenda; pode tentar outro banco (fallback) |
| Outro item do mesmo pedido ainda liquidando | Espera e retenta (não trava a fila inteira) |
| Erro recuperável conhecido | Retenta ou agenda |
| Erro definitivo / esgotou tentativas | Vai para **liquidação manual** no painel; grava o motivo; time trata |
| Em SP/BA, falha em licenciamento/transferência | Itens que dependiam desse também podem ir para manual |
| Já estava liquidado | Não mexe de novo (idempotência de negócio) |

**Importante para o cliente:**
o fato de a liquidação falhar **não desfaz** automaticamente o pagamento que ele já fez na loja. O dinheiro do cliente está com a empresa; o que ficou pendente é a empresa quitar o órgão. Por isso existe a fila de liquidação manual e o acompanhamento operacional.

### 6) Fluxo completo (quem chama quem, em linguagem de negócio)

```text
Cliente
  → Consulta débitos (fonte do estado)
  → Escolhe o que pagar
  → Checkout (antifraude + gateway)
       │
       ├─ Falhou → para aqui (cliente/loja)
       │
       └─ Sucesso no pagamento
            → Se falta boleto: gera boleto (com retentativa/agenda)
            → Envia para liquidação
                 → Escolhe banco / horário / saldo
                 → Paga no banco parceiro
                      │
                      ├─ Sucesso → item liquidado (+ comprovante/contábil)
                      ├─ Recuperável → agenda / retenta / outro banco
                      └─ Esgotou → liquidação manual (time operacional)
```

### 7) Papéis

| Papel | Responsabilidade |
|-------|------------------|
| **Cliente** | Consulta, escolhe, paga |
| **Consulta de débitos** | Busca o que o veículo deve e aplica regras do estado |
| **Checkout + antifraude + gateway** | Garante que o cliente pagou |
| **Geração de boleto** | Obtém o boleto do órgão quando ainda não temos |
| **Orquestração de liquidação** | Decide banco, horário, retentativa, fallback |
| **Executor nos bancos** | Efetivamente paga o débito |
| **Painel operacional (Backoffice)** | Visibilidade e liquidação manual quando a automática falha |
| **Contábil** | Registra/conciliia o que foi liquidado |

### Regra de bolso

1. **Consulta** = descobrir a dívida.
2. **Checkout** = cliente paga a Empresa.
3. **Liquidação** = Empresa paga o DETRAN/banco.
4. Falha temporária → **espera e tenta de novo**.
5. Falha definitiva → **humano resolve**, sem “sumir” com o pedido pago.
