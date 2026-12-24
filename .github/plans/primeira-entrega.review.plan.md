---
name: Primeira entrega — Revisão de código
overview: Revisão da feature nos 9 repositórios; 5 achados de segurança e 17 de qualidade, agrupados em 9 TODOs.
status: done
todos:
  - id: R-01
    content: Gateway - cabeçalho inválido não pode abrir o circuit breaker
    agent: SoftwareEngineer
    repo: api-gateway
    category: Segurança
    severity: High
    depends_on: []
    status: done
  - id: R-02
    content: Checkout e bancos - resultado incerto e consulta de cobrança sem cobrar
    agent: SoftwareEngineer
    repo: payment-strategies
    category: Qualidade
    severity: High
    depends_on: []
    status: done
  - id: R-03
    content: Biblioteca - dados pessoais em erros de banco e caractere NUL
    agent: SoftwareEngineer
    repo: vehicle-debts-common
    category: Segurança
    severity: High
    depends_on: []
    status: done
  - id: R-04
    content: Rate limit por parceiro respeita a cota
    agent: SoftwareEngineer
    repo: fetch-strategies
    category: Qualidade
    severity: Medium
    depends_on: []
    status: done
  - id: R-05
    content: Corrida entre duas consultas com busca vencida
    agent: SoftwareEngineer
    repo: debts-search-api
    category: Qualidade
    severity: Low
    depends_on: []
    status: done
  - id: R-06
    content: Reconciliação de cobranças incertas e reenvio seguro
    agent: SoftwareEngineer
    repo: payments-api
    category: Qualidade
    severity: Critical
    depends_on: [R-02]
    status: done
  - id: R-07
    content: Frontend - pagar novamente, reenvio e nova consulta
    agent: SoftwareEngineer
    repo: frontend-web
    category: Qualidade
    severity: High
    depends_on: [R-06]
    status: done
  - id: R-08
    content: Dependências Python travadas com hashes
    agent: SoftwareEngineer
    repo: todos os Python
    category: Segurança
    severity: Low
    depends_on: [R-01, R-02, R-03, R-04, R-05, R-06]
    status: done
  - id: R-09
    content: Registrar limitações aceitas
    agent: orquestrador
    repo: mcp
    category: Segurança
    severity: Medium
    depends_on: []
    status: done
---

# Revisão de Código — Primeira entrega

## 1. Escopo revisado

Modo feature, plano de referência [primeira-entrega.plan.md](primeira-entrega.plan.md). Árvore de trabalho (branch `main`, sem commit) dos repositórios `api-gateway`, `debts-search-api`, `fetch-strategies`, `fetcher-orchestrator-api`, `frontend-web`, `infrastructure`, `payment-strategies`, `payments-api` e `vehicle-debts-common`.

## 2. Resumo

| Categoria | Critical | High | Medium | Low |
| --- | --- | --- | --- | --- |
| Segurança | 0 | 2 | 3 | 1 |
| Qualidade | 1 | 6 | 7 | 2 |

Os itens repetidos entre as duas revisões (reenvio marcado como não cobrado; reenvio em pedido expirado) contam uma vez, em Segurança.

## 3. TODOs

### R-01 — Gateway: cabeçalho inválido abre o circuit breaker
- **Agente** / **Repositório** / **Categoria** / **Severidade**: SoftwareEngineer / api-gateway / Segurança / High
- **Local**: `app/proxy.py` (cabeçalhos repassados e chamada com circuit breaker)
- **Problema e impacto**: um cabeçalho repassado com byte não ASCII (`Accept: \xe9`) gera `UnicodeEncodeError` dentro do breaker, que conta a exceção como falha da API. **Cenário de exploração**: três pedidos abrem o breaker por 30 s para todos os clientes, inclusive nos webhooks.
- **Correção sugerida**: recusar o cabeçalho com 400 antes do breaker e contar como falha só timeout e erro de transporte.
- **Critérios de aceite**: - [ ] pedido com cabeçalho não ASCII responde 400 e não conta no breaker - [ ] teste de regressão (plano de testes)
- **Validação**: `ruff check . && ruff format --check .` e `curl` do cenário

### R-02 — Checkout e bancos: resultado incerto
- **Agente** / **Repositório** / **Categoria** / **Severidade**: SoftwareEngineer / payment-strategies / Qualidade / High
- **Local**: `core/partner_client.py`, `settlement/banks/http_bank.py`, `gateways/methods/base.py`, `gateways/facade.py`, `apps/checkout/`
- **Problema e impacto**:
  1. Resposta 2xx ilegível é tratada como "não cobrou": o cartão vai para o outro gateway (cobrança dupla); o banco vai para o plano B (pagamento duplo).
  2. O pagamento ao banco é repetido e só o último erro conta: um timeout seguido de 503 leva ao plano B.
  3. Numa primeira tentativa, uma consulta prévia com timeout ou 500 impede o antifraude, a cobrança e o fallback.
  4. Falta uma operação que consulte uma cobrança sem cobrar (usada por R-06).
- **Correção sugerida**: marcar 2xx ilegível como resultado incerto; enviar o `POST` do banco uma única vez; consultar a cobrança antes só quando `resend=true`; criar `GET /internal/v1/checkout/{attempt_id}?method=&gateway=`, que devolve a resposta da cobrança existente, `payment_outcome_unknown` se não der para saber ou `GATEWAY_UNAVAILABLE` com `reason=charge_not_found`.
- **Critérios de aceite**: - [ ] nenhum fallback nem plano B depois de 2xx ilegível ou de uma tentativa incerta - [ ] primeira tentativa mantém o fallback - [ ] a consulta nunca cobra nem chama o antifraude
- **Validação**: `ruff`, `python -c "import apps.checkout.main"`

### R-03 — Biblioteca: dados em erros de banco e caractere NUL
- **Agente** / **Repositório** / **Categoria** / **Severidade**: SoftwareEngineer / vehicle-debts-common / Segurança / High
- **Local**: `db.py` (`create_async_engine`), contrato da resposta bruta
- **Problema e impacto**: exceções do SQLAlchemy incluem os parâmetros, então placa e corpo do provedor vão para o log (RNF-4). Um `\u0000` na resposta bruta é recusado pelo JSONB e descarta a consulta inteira. **Cenário de exploração**: um erro de banco expõe a placa completa a quem lê os logs.
- **Correção sugerida**: `hide_parameters=True`; sanitizar o NUL no contrato da resposta bruta.
- **Critérios de aceite**: - [ ] erro de banco não mostra parâmetros - [ ] resposta com NUL é gravada - [ ] teste de regressão
- **Validação**: `ruff check . && ruff format --check .`

### R-04 — Rate limit por parceiro
- **Agente** / **Repositório** / **Categoria** / **Severidade**: SoftwareEngineer / fetch-strategies / Qualidade / Medium
- **Local**: `core/resilience/rate_limit.py`
- **Problema e impacto**: limites diferentes por categoria recriam o balde cheio a cada troca, o que desliga o limite; e o balde permite quase o dobro da cota em um minuto.
- **Correção sugerida**: janela deslizante de 60 s por fetcher, com no máximo a cota do pod; a mudança de limite não zera a contagem.
- **Critérios de aceite**: - [ ] nunca mais que a cota em qualquer janela de 60 s - [ ] alternar limites não libera chamadas extras - [ ] `AGENTS.md` atualizado
- **Validação**: `ruff`, `python -c "import worker"`

### R-05 — Corrida entre duas consultas com busca vencida
- **Agente** / **Repositório** / **Categoria** / **Severidade**: SoftwareEngineer / debts-search-api / Qualidade / Low
- **Local**: `app/services/start_search.py`
- **Problema e impacto**: o segundo pedido se liga à busca morta e recebe erro na hora.
- **Correção sugerida**: buscar de novo a pendente sempre que a adquirida estiver em `ERRO`; anunciar a expiração só em quem expirou.
- **Critérios de aceite**: - [ ] os dois pedidos acompanham a nova busca
- **Validação**: `ruff`, `python -c "import app.main"`

### R-06 — Reconciliação de cobranças incertas
- **Agente** / **Repositório** / **Categoria** / **Severidade**: SoftwareEngineer / payments-api / Qualidade (com os itens 2 e 3 de Segurança) / Critical
- **Local**: `app/services/{payment_processor,idempotency,order_expiry,payment_confirmation}.py`, `app/repository.py`, `app/consumers/`
- **Problema e impacto**:
  1. Uma cobrança com resultado incerto fica `PENDENTE` para sempre: o pedido expira mesmo com o cliente cobrado.
  2. No reenvio, um erro que só vale para a chamada atual marca a tentativa como não cobrada. **Cenário de exploração**: o cliente paga de novo e é cobrado duas vezes.
  3. Um reenvio pode cobrar um pedido já expirado. **Cenário de exploração**: reenviar o mesmo corpo depois de 30 minutos.
  4. Um único débito em conflito deixa todos os itens de um pagamento atrasado sem bloqueio (RN-12).
- **Correção sugerida**: agendar no outbox, na transação que grava a tentativa, a mensagem `payments.attempt.reconcile` (60 s), que consulta o checkout sem cobrar; não expirar pedido com tentativa `PENDENTE`; no reenvio, todo erro do checkout é incerto; pedido não pagável só consulta; retomar o bloqueio item a item com savepoint.
- **Critérios de aceite**: - [ ] toda tentativa `PENDENTE` é resolvida sem ação do cliente - [ ] `charge_not_found` libera nova tentativa - [ ] pedido expirado nunca é cobrado - [ ] teste de regressão dos itens 2 e 3
- **Validação**: `ruff`, `python -c "import app.main"`

### R-07 — Frontend: pagar novamente e reenvio
- **Agente** / **Repositório** / **Categoria** / **Severidade**: SoftwareEngineer / frontend-web / Qualidade / High
- **Local**: `src/pages/{PedidoPage,ConsultaPage}.tsx`, `src/features/pagamento/`
- **Problema e impacto**: pedido aguardando sem pagamento ativo não tem como pagar de novo e os débitos ficam presos; 502/504 descartam a `Idempotency-Key`; "Tentar novamente" numa consulta `ERRO` nunca funciona.
- **Correção sugerida**: oferecer "Pagar novamente" por `POST /pedidos/{id}/pagamentos`; mostrar "confirmando pagamento" enquanto a tentativa estiver pendente; manter a tentativa em 502/504; em `PROVEDORES_INDISPONIVEIS`, iniciar nova consulta.
- **Critérios de aceite**: - [ ] os quatro cenários acima resolvidos, com `data-testid` nos controles novos
- **Validação**: `npm run lint && npm run build`

### R-08 — Dependências Python travadas
- **Agente** / **Repositório** / **Categoria** / **Severidade**: SoftwareEngineer / repositórios Python / Segurança / Low
- **Local**: `pyproject.toml`, `Dockerfile`
- **Problema e impacto**: faixas abertas sem lockfile. **Cenário de exploração**: uma versão comprometida entra no próximo build.
- **Correção sugerida**: `requirements.lock` com hashes e instalação com `--require-hashes` nos Dockerfiles.
- **Critérios de aceite**: - [ ] as imagens constroem e a stack sobe
- **Validação**: `docker compose -f local/docker-compose.yml up -d --build --wait`

### R-09 — Limitações aceitas
- **Agente** / **Repositório** / **Categoria** / **Severidade**: orquestrador / mcp / Segurança / Medium
- **Problema e impacto**: (a) quem sabe a placa pode criar pedidos sem pagar e bloquear o dono por 30 minutos; (b) com um banco inacessível, o item não vai para o plano B e termina em `MANUAL`.
- **Correção sugerida**: decisão do usuário para (a): manter a RN-12 e documentar. (b) é a decisão do plano: nunca pagar no plano B enquanto o primeiro banco for incerto.

## 4. Plano de execução

| Onda | TODOs | Observação |
| --- | --- | --- |
| 1 | R-01, R-02, R-03, R-04, R-05, R-09 | repositórios diferentes |
| 2 | R-06 | usa a consulta criada em R-02 |
| 3 | R-07, R-08 | frontend e Docker |

Os testes de regressão de segurança entram no plano de testes (skill `test-planner`).

## 5. Ações manuais

Nenhuma. Nenhum segredo exposto foi encontrado.
