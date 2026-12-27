---
name: FEAT-003 — Taxa de serviço com repasse de custos
overview: Ajuste de preço em payments-api e frontend-web (custos operacionais repassados mais 8% de taxa, mínimo de R$ 15,00, e PIX sem desconto) mais documentação, com 4 TODOs.
status: draft
todos:
  - id: T-01
    content: Custos e taxa no preço, no pedido e nos contratos (payments-api)
    agent: SoftwareEngineer
    repo: payments-api
    depends_on: []
    status: pending
  - id: T-02
    content: Mostrar a taxa de serviço nas telas (frontend-web)
    agent: SoftwareEngineer
    repo: frontend-web
    depends_on: []
    status: pending
  - id: T-03
    content: Documentação geral e skill de análise (mcp)
    agent: SoftwareEngineer
    repo: mcp
    depends_on: [T-01, T-02]
    status: pending
  - id: T-04
    content: Valores de demonstração e atualização do banco local (infrastructure)
    agent: SoftwareEngineer
    repo: infrastructure
    depends_on: [T-01]
    status: pending
---

# Plano de Desenvolvimento — FEAT-003 Taxa de serviço

## 1. Objetivo

Hoje a empresa não tem receita e perde dinheiro no PIX. No protocolo `15d29b20-c908-4f89-90c8-03c9b369f9c2`, entraram R$ 2.238,13 e saíram R$ 2.355,93 para o órgão, sem contar os custos da operação.

Resultado esperado: o cliente paga os débitos, os **custos operacionais** (gateway, antifraude, anti-captcha e fetchers) e uma **taxa de 8%** sobre a soma dos dois. O PIX deixa de ter desconto.

Critérios de sucesso:

- Opção `TOTAL` de R$ 2.355,93 no PIX: cliente paga R$ 2.547,63; custo estimado de R$ 2,99; taxa da empresa de R$ 188,71.
- Todo pedido novo grava a taxa e o custo estimado.
- O cliente vê o valor cobrado além dos débitos antes de pagar e no pedido.
- A liquidação continua pagando exatamente o valor atualizado de cada débito.

## 2. Contexto

| Item | Valor |
| --- | --- |
| Tipo | Ajuste de regra de negócio (preço) |
| Público impactado | Usuário final (paga mais) e empresa (passa a ter receita) |
| Repositórios | `payments-api`, `frontend-web`, `mcp`, `infrastructure` |
| Feature flag | Não se aplica. Taxa e custos são desligados zerando as chaves de `app_config`. |

## 3. Escopo

### Dentro do escopo

- Custos operacionais estimados e taxa de 8% no PIX e no cartão, na simulação, no pedido e na nova tentativa de pagamento.
- Desconto do PIX com padrão zero.
- Campo `taxa_servico` nos contratos de simulação e de pedido.
- Telas de consulta, pagamento e pedido mostrando a taxa.
- Documentação e valores de aceitação.

### Fora do escopo

- Custo real por pedido (medido nas chamadas a gateways, antifraude, captcha e fetchers) e relatório de margem líquida.
- Custo de antecipação: os juros de 2,5% ao mês do cartão já o cobrem (decisão do usuário).
- Custo das consultas que não viram compra.
- Estorno ou reembolso da taxa (o sistema não tem fluxo de estorno).
- Comissão de parceiros, tela de administração da configuração, validação jurídica.

## 4. Regras de Negócio

| ID | Regra | Fonte |
| --- | --- | --- |
| RN-1 | Custo operacional = antifraude + 1 fetcher de consulta e 1 captcha + (1 fetcher de boleto e 1 captcha) × quantidade de débitos da opção + tarifa do gateway (fixa + percentual sobre o total cobrado). | Usuário |
| RN-2 | `taxa = max(arredonda((valor_base + custo) × 0,08), 15,00)`, uma vez por pedido. | Usuário |
| RN-3 | `valor_com_taxa = valor_base + custo + taxa`. O que o cliente vê como "Taxa de serviço" é `custo + taxa`. | Usuário (custos repassados) |
| RN-4 | PIX: `total = arredonda(valor_com_taxa × (1 − pix.discount))`, com `pix.discount` padrão **0**. | Usuário |
| RN-5 | Cartão: `parcela = arredonda(valor_com_taxa × 1,025^n / n)` e `total = parcela × n`, inclusive em 1x. O percentual do gateway depende do número de parcelas (1x, 2 a 6, 7 ou mais). | Usuário e `methods.py` |
| RN-6 | Todos os valores de custo, taxa e mínimo ficam em `app_config`, com os padrões da seção 7.1. São estimativas, porque o preço é fechado antes de se saber o gateway usado, os fallbacks e os fetchers de boleto. | Usuário e código existente |
| RN-7 | Boleto e liquidação usam sempre o valor atualizado do item. Custo e taxa nunca entram no item. | Código existente e decisão 20 do `mcp/AGENTS.md` |
| RN-8 | A nova tentativa de pagamento recalcula custo, taxa e total com a configuração atual e a forma escolhida. | `pay_order.py` |
| RN-9 | O cliente vê a taxa antes de pagar e no pedido. | Transparência (Resolução CONTRAN 918/2022, art. 27) |

### Fórmula

O percentual do gateway incide sobre o total cobrado, que já inclui a própria tarifa e a taxa. Por isso o cálculo é feito "por dentro":

```
F = custos fixos (antifraude, fetchers, captchas e tarifa fixa do gateway)
p = percentual do gateway (0 no PIX)
f = 1,025^n no cartão (1 no PIX)

V = 1,08 × (valor_base + F) / (1 − 1,08 × p × f)
custo = arredonda(F + p × V × f)
se (valor_base + custo) × 0,08 < 15,00:
    V = (valor_base + F + 15,00) / (1 − p × f)
    custo = arredonda(F + p × V × f)
taxa = max(arredonda((valor_base + custo) × 0,08), 15,00)
valor_com_taxa = valor_base + custo + taxa
```

## 5. Requisitos Funcionais

| ID | Requisito | Regras | Repositório |
| --- | --- | --- | --- |
| RF-1 | `GET /api/v1/consultas/{protocolo}/pagamentos` devolve `taxa_servico` no PIX e em cada parcela do cartão. Os totais já a incluem. `valor_base` continua sendo só os débitos. | RN-1 a RN-5 | payments-api |
| RF-2 | `POST /api/v1/pedidos` e `POST /api/v1/pedidos/{id}/pagamentos` cobram o valor completo e gravam `orders.service_fee` e `orders.operational_cost` na mesma transação do total. | RN-1 a RN-5, RN-8 | payments-api |
| RF-3 | `Pedido` devolve `taxa_servico` (custo + taxa). `valor_total` a inclui e `itens[].valor` não muda. | RN-3, RN-7, RN-9 | payments-api |
| RF-4 | As telas mostram a taxa na simulação, no PIX, no cartão (conforme a parcela escolhida) e no pedido. Os textos "com desconto" saem. Com valor zero, a linha não aparece. | RN-9 | frontend-web |
| RF-5 | Custos e taxa podem ser mudados em `app_config` sem publicar código. | RN-6 | payments-api |

Formato de cada opção:

```json
{
  "tipo": "TOTAL",
  "valor_base": 2355.93,
  "pix": { "taxa_servico": 191.70, "total_com_desconto": 2547.63 },
  "cartao_credito": {
    "parcelas": [{ "quantidade": 6, "taxa_servico": 306.46, "valor_parcela": 514.59 }]
  }
}
```

`Pedido` ganha `"taxa_servico": 191.70` ao lado de `valor_total`.

Casos de aceitação (configuração padrão):

| Opção | Débitos | Valor base | PIX: taxa / total | 1x: taxa / total | 6x: taxa / parcela (total) | 12x: taxa / parcela (total) |
| --- | --- | --- | --- | --- | --- | --- |
| `TOTAL` | 2 | 2355,93 | 191,70 / 2547,63 | 277,24 / 2699,00 | 306,46 / 514,59 (3087,54) | 346,72 / 302,90 (3634,80) |
| `SOMENTE_IPVA` | 1 | 1800,00 | 146,96 / 1946,96 | 211,93 / 2062,23 | 234,26 / 393,19 (2359,14) | 265,01 / 231,43 (2777,16) |
| `SOMENTE_MULTAS` | 1 | 555,93 | 47,43 / 603,36 | 66,41 / 637,90 | 73,32 / 121,62 (729,72) | 82,84 / 71,59 (859,08) |

Caso do mínimo (valor base 100,00, 1 débito): PIX 17,74 / 117,74; 1x 19,92 / 122,92.

## 6. Requisitos Não Funcionais

| ID | Categoria | Requisito |
| --- | --- | --- |
| RNF-1 | Segurança | Custo e taxa são calculados só no servidor. O cliente não envia valores. A separação entre custo e margem não vai na resposta pública. |
| RNF-2 | Integridade | Dinheiro em `Decimal`, 2 casas, meio para cima. Configuração que torne o divisor da fórmula menor ou igual a zero é recusada com erro claro. |
| RNF-3 | Consistência | Simulação e cobrança usam a mesma regra, num único lugar. O total mostrado é o total cobrado. |
| RNF-4 | Compatibilidade | Os campos novos só acrescentam. `total_com_desconto` mantém o nome. O `api-gateway` não muda, porque repassa o corpo como veio. |
| RNF-5 | Observabilidade | Os logs de pedido e de tentativa trazem taxa e custo, sem dado pessoal. |
| RNF-6 | Manutenibilidade | Uma forma de pagamento nova informa o próprio custo de gateway sem alterar as existentes. |

## 7. Dependências e Pré-requisitos

- **Ordem entre repositórios**: `payments-api` é publicada antes do `frontend-web`. A biblioteca comum não muda.
- **Serviços externos e secrets**: nenhum. Os preços abaixo são só referência; não há integração nova.
- **Infraestrutura**: reconstruir as imagens de `payments-api` e `frontend-web`.
- **Dados / migrações / backfill**: o projeto não tem migrações. O `create_all` não altera tabela existente e a configuração já gravada não é sobrescrita. No banco local, antes do QA:

  ```sql
  ALTER TABLE payments.orders ADD COLUMN IF NOT EXISTS service_fee numeric(12,2) NOT NULL DEFAULT 0;
  ALTER TABLE payments.orders ADD COLUMN IF NOT EXISTS operational_cost numeric(12,2) NOT NULL DEFAULT 0;
  UPDATE payments.app_config SET value = '"0"', updated_at = now() WHERE key = 'pix.discount';
  ```

  As chaves novas são criadas sozinhas quando a `payments-api` sobe. O script preserva os dados.
- **Decisões de negócio pendentes**: itens 10 e 11 da seção 8. Não bloqueiam o ambiente local.

### 7.1 Valores padrão dos custos e da taxa

Preços públicos pesquisados em 27/12/2026. Trocar pelos valores dos contratos reais quando existirem.

| Chave | Padrão | O que é | Referência |
| --- | --- | --- | --- |
| `service_fee.rate` | 0,08 | Taxa da empresa | Usuário |
| `service_fee.minimum` | 15,00 | Taxa mínima por pedido | Usuário |
| `pix.gateway_fixed` | 1,99 | Gateway no PIX, por cobrança | [Asaas](https://www.asaas.com/precos-e-taxas), sem a promoção de 3 meses |
| `card.gateway_fixed` | 0,49 | Gateway no cartão, por cobrança | Asaas |
| `card.gateway_rate_single` | 0,0299 | Gateway no cartão à vista | Asaas |
| `card.gateway_rate_short` | 0,0349 | Gateway em 2 a 6 parcelas | Asaas |
| `card.gateway_rate_long` | 0,0399 | Gateway em 7 parcelas ou mais | Asaas |
| `cost.antifraud` | 0,25 | Análise antifraude | [Stripe Radar](https://nacao.digital/blog/plataformas-antifraude/) (ClearSale e Konduto só sob consulta) |
| `cost.debt_search` | 0,22 | Fetcher da consulta | [Infosimples](https://infosimples.com/consultas/precos/), primeira faixa |
| `cost.bill_issue` | 0,22 | Fetcher de cada boleto | Infosimples |
| `cost.captcha` | 0,03 | Um captcha resolvido | [Anti-Captcha](https://solver-reviews.com/solvers/anti-captcha), reCAPTCHA Enterprise a US$ 5 por mil, dólar a R$ 5,68 |

Antecipação (Asaas: 1,25% ao mês) fica coberta pelos juros de 2,5% ao mês. O pagamento de boletos com o saldo da conta é gratuito na Asaas.

## 8. Decisões e Ambiguidades

| # | Categoria | Questão | Resolução recomendada | Status |
| --- | --- | --- | --- | --- |
| 1 | Preço | Modelo de receita | Taxa de serviço no PIX e no cartão, sem desconto no PIX | confirmada |
| 2 | Preço | Base e valor da taxa | 8% sobre débitos + custos, mínimo de R$ 15,00 | confirmada |
| 3 | Preço | Custos operacionais | Repassados ao cliente, além da taxa | confirmada |
| 4 | Preço | Valores dos custos | Preços de mercado, configuráveis | confirmada |
| 5 | Preço | Antecipação | Coberta pelos juros do cartão | confirmada |
| 6 | Contrato | A taxa muda conforme a forma e as parcelas | `taxa_servico` dentro de `pix` e de cada parcela | proposta |
| 7 | Transparência | Mostrar custo e margem separados ao cliente | Não: uma linha só, "Taxa de serviço" | proposta |
| 8 | Requisito | O `task.pdf` pede 5% de desconto no PIX | Os novos valores viram o padrão do código e a diferença fica documentada | confirmada |
| 9 | Contrato | Nome `total_com_desconto` sem desconto | Manter (vem do `task.pdf`) | proposta |
| 10 | Negócio | Devolver a taxa em `PENDENCIA_MANUAL` ou chargeback | Decisão da empresa; hoje não há estorno | aberta |
| 11 | Jurídico | Credenciamento para parcelar débitos e regras para cobrar taxa e repasse | Validar com o jurídico antes de produção | aberta |

## 9. Arquitetura e Fluxo

```mermaid
sequenceDiagram
    participant F as frontend-web
    participant G as api-gateway
    participant P as payments-api
    participant C as checkout
    F->>G: simular (protocolo)
    G->>P: GET /consultas/{protocolo}/pagamentos
    P->>P: cada forma calcula custo + taxa
    P-->>F: opcoes[] com taxa_servico e totais
    F->>G: POST /pedidos (opção, forma, parcelas)
    G->>P: criar pedido
    P->>P: PaymentPricer: total, taxa e custo
    P->>C: cobrar total
    P-->>F: Pedido com valor_total e taxa_servico
    Note over P: Boleto e liquidação seguem o valor de cada item
```

### Design de código

| Componente | Camada / Repositório | Responsabilidade | Padrão / Princípio | Justificativa | Referência existente |
| --- | --- | --- | --- | --- | --- |
| `app/domain/costs.py` (`CostRules`, `GatewayFee`, `compose_price`) | domínio / payments-api | Somar os custos e aplicar a fórmula da seção 4 | Funções puras e objetos de valor | Cálculo único, testável sem banco | `app/domain/methods.py` |
| `PaymentMethodStrategy.quote` | domínio / payments-api | Passos comuns do preço; cada forma informa tarifa do gateway, fator de juros e total | Template Method sobre a Strategy existente | Os passos são iguais e só a tarifa e os juros variam | `METHOD_REGISTRY` |
| `Quote(total, installment_amount, service_fee, operational_cost)` | domínio / payments-api | Resultado de um preço | Objeto de valor | Total, taxa e custo saem da mesma leitura | `Installment` |
| `PaymentPricer.price` | serviço / payments-api | Devolver o `Quote` da forma escolhida | Facade existente | Sem classe nova | `app/services/pricing.py` |
| `Order.service_fee`, `Order.operational_cost` | persistência / payments-api | Registrar margem e custo estimado | — | Conferir a margem depois | `app/models.py` |
| `TaxaServicoAviso` | componente / frontend-web | Mostrar a taxa nos formulários | Composição | Usado por PIX e cartão | `features/pagamento/` |

Ponto de extensão: uma forma de pagamento nova é uma Strategy com a própria tarifa. Um custo novo entra em `CostRules`, sem mexer nas formas. Quando o custo real for medido, ele substitui a estimativa nesse mesmo objeto.

## 10. Riscos

| Risco | Impacto | Mitigação |
| --- | --- | --- |
| Custo estimado menor que o real (fallback, retry, nova tentativa, adicional de DETRAN) | Margem um pouco menor | Valores configuráveis; a taxa de 8% é muito maior que o custo fixo |
| Consultas sem compra não são repassadas (cerca de R$ 0,25 cada) | Custo sai da margem | Acompanhar a conversão |
| Franquia mínima de R$ 100/mês no fetcher de terceiros | Custo por pedido maior com pouco volume | Acompanhar o volume |
| Banco local sem as colunas novas | Erro 500 nos pedidos | Rodar o script da seção 7 antes do QA |
| `pix.discount = 0,05` continuar gravado | Desconto permanece | O mesmo script atualiza a linha |
| Preço maior reduzir a conversão | Menos pedidos | Taxa configurável |
| Regras legais sobre taxa e repasse | Impedimento em produção | Decisão 11 |

## 11. TODOs

| ID | Título | Agente | Repositório | Depende de | Onda | Requisitos |
| --- | --- | --- | --- | --- | --- | --- |
| T-01 | Custos e taxa no preço, no pedido e nos contratos | SoftwareEngineer | payments-api | — | 1 | RN-1 a RN-9, RF-1, RF-2, RF-3, RF-5, RNF-1 a RNF-6 |
| T-02 | Taxa nas telas | SoftwareEngineer | frontend-web | — | 1 | RN-9, RF-4 |
| T-03 | Documentação geral e skill de análise | SoftwareEngineer | mcp | T-01, T-02 | 2 | RN-1 a RN-9 |
| T-04 | Valores de demonstração e banco local | SoftwareEngineer | infrastructure | T-01 | 2 | RN-6, RF-5 |

### T-01 — Custos e taxa no preço, no pedido e nos contratos

- **Agente**: SoftwareEngineer
- **Repositório**: `payments-api`
- **Depende de**: —
- **Requisitos cobertos**: RN-1 a RN-9, RF-1, RF-2, RF-3, RF-5, RNF-1 a RNF-6
- **Arquivos**: criar `app/domain/costs.py` · modificar `app/domain/methods.py`, `app/config.py`, `app/services/{pricing,simulation,create_order,pay_order}.py`, `app/routes/{simulation,order_schemas}.py`, `app/models.py`, `AGENTS.md`, `README.md` e os testes existentes em `tests/`
- **Descrição**:
  - `costs.py`: `GatewayFee(fixed, rate)`, `CostRules` (antifraude, consulta, boleto, captcha; `fixed_cost(debt_count)`) e `compose_price(base_amount, fixed_cost, gateway_rate, interest_factor, fee_rate, fee_minimum)` com a fórmula da seção 4. Divisor menor ou igual a zero gera erro explícito.
  - `methods.py`: `PaymentRules` recebe as regras de custo, taxa e tarifas de gateway. A base `PaymentMethodStrategy` ganha `quote(base_amount, debt_count, rules, installments)`; PIX e cartão implementam só a tarifa, o fator de juros e o total. `simulate` passa a receber `debt_count` e a devolver a taxa do PIX e de cada parcela. Atualizar a docstring com as fórmulas.
  - `config.py`: criar as chaves da seção 7.1 com `decimal_key` (percentuais entre 0 e 0,2; valores a partir de 0), mudar o padrão de `pix.discount` para 0 e incluir tudo em `CONFIG_KEYS` e `load_payment_rules`.
  - `pricing.py`: `price(base_amount, debt_count, payment, protocol_id)` devolve o `Quote`.
  - `create_order.py`: `debt_count` é a quantidade de débitos da opção; gravar total, `service_fee` e `operational_cost` do mesmo `Quote`. `pay_order.py`: o mesmo, com `len(order.items)` (conferir que os itens estão carregados).
  - `models.py`: `Order.service_fee` e `Order.operational_cost`, `_MONEY`, padrão 0.
  - Rotas: `PixOut.taxa_servico`, `InstallmentOut.taxa_servico` e `PedidoOut.taxa_servico` (soma das duas colunas), todos `PublicMoney`.
  - Acrescentar `service_fee` e `operational_cost` ao `extra` dos logs de tentativa e de pedido criados.
  - Atualizar os testes existentes para os valores da seção 5. Testes novos ficam para o `test-planner`.
  - `AGENTS.md` ("Configuração" e "Simulação de pagamento": fórmulas, tabela, contratos, diferença em relação ao `task.pdf`) e `README.md` (chaves).
- **Design**: cálculo em funções puras; Template Method sobre a Strategy existente; sem classe por tipo de custo. Reutilizar `METHOD_REGISTRY`, `ConfigProxy` e `quantize_money`. Não alterar itens, boleto nem liquidação.
- **Critérios de aceite**:
  - [ ] Os casos da seção 5, inclusive o do mínimo, batem na simulação e na cobrança.
  - [ ] Com taxa, mínimo, custos e tarifas zerados, o preço é o de antes sem desconto.
  - [ ] Pedido e nova tentativa gravam taxa e custo; os itens continuam com o valor atualizado.
  - [ ] Código segue `code.instructions.md`, `quality.instructions.md` e o design definido (`design-patterns.instructions.md`).
- **Validação**: `.venv/bin/ruff check . && .venv/bin/ruff format --check . && .venv/bin/python -c "import app.main"` e `.venv/bin/pytest -q` com `PAYMENTS_TEST_DATABASE_URL` (passos no `README.md`, fila de testes com banco).

### T-02 — Taxa nas telas

- **Agente**: SoftwareEngineer
- **Repositório**: `frontend-web`
- **Depende de**: —
- **Requisitos cobertos**: RN-9, RF-4
- **Arquivos**: criar `src/features/pagamento/TaxaServicoAviso.tsx` · modificar `src/api/types.ts`, `src/features/consulta/OpcoesPagamento.tsx`, `src/features/pagamento/{PixForm,CardForm}.tsx`, `src/pages/{PagamentoPage,PedidoPage}.tsx`, `cypress/fixtures/{consulta,pedido-pix,pedido-cartao}.json`, as asserções de valor em `cypress/e2e/{consulta,pagamento,pedido}.cy.js` e `AGENTS.md`
- **Descrição**:
  - Tipos: `taxa_servico: number` no PIX, em cada parcela e no `Pedido`.
  - Simulação: mostrar "Débitos", "Taxa de serviço" do PIX (`data-testid="taxa-servico"`) e trocar "PIX com desconto" por "PIX". Avisar que as parcelas incluem a taxa e os juros.
  - `PixForm`: "Total no PIX:" e a taxa. `CardForm`: a taxa da parcela escolhida, atualizada ao trocar a quantidade.
  - `PagamentoPage`: o detalhe da opção mostra o valor dos débitos.
  - `PedidoPage`: linha "Taxa de serviço" (`data-testid="pedido-taxa-servico"`) antes de "Valor total".
  - Só mostrar a taxa quando for maior que zero.
  - Fixtures com os valores da seção 5 (PIX `TOTAL` 2547,63; cartão 6x de 514,59, total 3087,54).
- **Design**: `TaxaServicoAviso` só apresenta o valor recebido. O frontend não calcula taxa. Sem padrão adicional.
- **Critérios de aceite**:
  - [ ] A taxa aparece na simulação, no pagamento (PIX e cartão) e no pedido.
  - [ ] Nenhum texto promete desconto.
  - [ ] Código segue `code.instructions.md`, `quality.instructions.md` e o design definido (`design-patterns.instructions.md`).
- **Validação**: `npm run lint && npm run build && npm run test:e2e`

### T-03 — Documentação geral e skill de análise

- **Agente**: SoftwareEngineer
- **Repositório**: `mcp`
- **Depende de**: T-01, T-02
- **Requisitos cobertos**: RN-1 a RN-9
- **Arquivos**: modificar `AGENTS.md`, `README.md`, `.github/skills/protocol-analysis/SKILL.md`
- **Descrição**: registrar a regra, a fórmula, os contratos, os valores padrão com as fontes e uma decisão nova sobre a diferença em relação ao `task.pdf`; corrigir os textos "PIX com desconto" e "valem os valores do teste"; incluir `service_fee` e `operational_cost` na consulta SQL de pedidos da skill. Não alterar `docs/task.pdf`.
- **Design**: sem código.
- **Critérios de aceite**:
  - [ ] Nenhum documento afirma que o padrão do PIX é 5% de desconto.
  - [ ] Contratos e valores iguais aos implementados.
- **Validação**: conferência por busca de "desconto" e de `valor_total`.

### T-04 — Valores de demonstração e banco local

- **Agente**: SoftwareEngineer
- **Repositório**: `infrastructure`
- **Depende de**: T-01
- **Requisitos cobertos**: RN-6, RF-5
- **Arquivos**: modificar `README.md`
- **Descrição**: atualizar os valores de demonstração (`TOTAL` 2355,93, PIX 2547,63, taxa 191,70) e acrescentar na solução de problemas o script SQL da seção 7.
- **Design**: sem código.
- **Critérios de aceite**:
  - [ ] Os exemplos de `curl` mostram os valores novos.
- **Validação**: conferência por busca de `2238`.

## 12. Plano de Execução

| Onda | TODOs | Paralelizável | Observação |
| --- | --- | --- | --- |
| 1 | T-01, T-02 | sim | Só o T-01 usa banco de testes |
| 2 | T-03, T-04 | sim | Depois, aplicar o script SQL e reconstruir `payments-api` e `frontend-web` |

## 13. Validação

- **Lint / build**: comandos de T-01 e T-02.
- **Revisão de código**: `FEAT-003_taxa-de-servico.review.plan.md` (skill `code-review-planner`).
- **Testes backend**: `FEAT-003_taxa-de-servico.test.plan.md` (skill `test-planner`), suítes com banco em fila.
- **Testes E2E**: `FEAT-003_taxa-de-servico.e2e.plan.md` (skill `e2e-test-planner`).
- **QA local**: `FEAT-003_taxa-de-servico.qa.plan.md` (skill `qa-planner`).
- **Pós-deploy**: conferir nos logs taxa e custo dos pedidos novos e comparar com as faturas dos fornecedores.

## 14. Definition of Done

- [ ] Todos os TODOs concluídos.
- [ ] Planos de revisão, testes, E2E e QA concluídos, sem pendências.
- [ ] Todos os RN/RF/RNF atendidos.
- [ ] Testes novos e existentes passando; lint sem erros.
- [ ] Código segue `code.instructions.md`, `quality.instructions.md` e o design da seção 9.
- [ ] Strings i18n: não se aplica (o projeto não tem catálogos).
- [ ] Script SQL aplicado no banco local.
- [ ] Documentação atualizada.
- [ ] Um pedido `TOTAL` no PIX cobra R$ 2.547,63, grava taxa de R$ 188,71 e custo de R$ 2,99, com liquidação de R$ 2.355,93.

## 15. Rastreabilidade

| Requisito | TODOs |
| --- | --- |
| RN-1 a RN-5 | T-01, T-03 |
| RN-6 | T-01, T-03, T-04 |
| RN-7, RN-8 | T-01, T-03 |
| RN-9 | T-01, T-02, T-03 |
| RF-1, RF-2, RF-3 | T-01 |
| RF-4 | T-02 |
| RF-5 | T-01, T-04 |
| RNF-1 a RNF-6 | T-01 |
