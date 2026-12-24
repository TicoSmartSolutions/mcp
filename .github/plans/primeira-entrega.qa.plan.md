---
name: primeira-entrega — Plano de QA
overview: Frontend e api-gateway no ambiente local, 29 cenários em 4 TODOs sequenciais.
status: done
todos:
  - id: TQ-01
    content: Motorista — consulta e simulação
    agent: QAEngineer
    status: done
  - id: TQ-02
    content: Motorista — pagamento e acompanhamento do pedido
    agent: QAEngineer
    status: done
  - id: TQ-03
    content: Parceiros com falha (mocks alterados)
    agent: QAEngineer
    status: done
  - id: TQ-04
    content: Segurança, borda e operação
    agent: QAEngineer
    status: done
---

# Plano de QA — Primeira entrega

## 1. Ambiente

- **Raiz**: `/Users/victorhad/Developer/vehicle-debts/infrastructure` (comandos `docker compose -f local/docker-compose.yml ...`). Documentação: `README.md`, `AGENTS.md` e `mocks/README.md`.
- **Apps**: frontend `http://localhost:5173`, gateway `http://localhost:8000`, tokenização simulada `http://localhost:8091`, RabbitMQ `http://localhost:15672` (usuário e senha em `local/.env`).
- **Banco**: `docker exec vehicle-debts-postgres-1 psql -U vehicle_debts -d vehicle_debts -c "<SQL>"`, schemas `search`, `payments` e `orchestrator`. Somente leitura, salvo onde o cenário pedir.
- **Data de referência dos juros**: `2024-05-10`. Sem login e sem feature flags. Idioma único: PT-BR.
- **Dados**: qualquer placa válida recebe os mesmos débitos (`ZZZ0000` não tem débitos). Um débito só pode estar em um pedido ativo ou pago por placa: **use as placas indicadas em cada cenário**; se precisar repetir, troque o número final.
- **Números esperados**: IPVA 1500,00 → 1800,00; MULTA 300,50 → 555,93; total 2355,93; PIX do total 2238,13; só IPVA em 6x: 6 × 347,91.
- **Mocks**: comportamento trocado por `MOCK_*=valor docker compose -f local/docker-compose.yml up -d mock-providers`. **Volte ao padrão ao fim de cada cenário** com o mesmo comando sem a variável.
- **Restrições**: nunca tocar nos containers `postgres_db`, `postgres_db_test` e `tico_redis` (outro projeto); não usar `down -v`; não editar código nem `local/.env`; não commitar.

## 2. TODOs

### TQ-01 — Motorista: consulta e simulação

- **QA-01** — O motorista informa a placa e vê os débitos com juros e as formas de pagamento.
  - Persona: visitante, `http://localhost:5173`. Pré-condições: nenhuma.
  - Passos: informar `QAA1001` e consultar.
  - Esperado: IPVA e multa com valor original, valor atualizado e dias de atraso; total 2355,93; opções total, só IPVA e só multas, com PIX (5% de desconto) e cartão de 1x a 12x.
  - Banco: `SELECT s.status, d.type, d.original_amount, d.fetcher FROM search.protocols p JOIN search.searches s ON s.id=p.search_id JOIN search.debts d ON d.search_id=s.id WHERE p.plate='QAA1001';` (guarda só o valor sem juros).
  - Requisitos: RF-1, RF-4, RF-5, RF-7, RF-9, RF-11, RF-20, RN-2 a RN-9.
- **QA-02** — O motorista digita a placa Mercosul em minúsculas e com hífen, e a consulta funciona.
  - Passos: informar `qab-1c02`. Esperado: resultado da placa `QAB1C02`.
  - Banco: `SELECT plate FROM search.protocols WHERE plate='QAB1C02';`
  - Requisitos: RN-1.
- **QA-03** — O motorista digita uma placa inválida e é avisado antes de enviar.
  - Passos: enviar vazio, `AB12` e `1234ABC`. Esperado: mensagem clara, sem chamada a `/api/v1/consultas`.
  - Requisitos: RN-1, RF-20.
- **QA-04** — O motorista sem débitos vê que não há nada a pagar.
  - Passos: consultar `ZZZ0000`. Esperado: estado vazio, sem opções de pagamento.
  - Requisitos: RN-7.
- **QA-05** — O motorista atualiza a página, repete a consulta e abre links errados sem se perder.
  - Passos: recarregar `/consultas/<protocolo>` de QA-01; consultar `QAA1001` de novo em menos de 10 min; abrir um protocolo UUID inexistente e uma rota inexistente.
  - Esperado: mesmo resultado; novo protocolo sem nova busca (cache); "consulta não encontrada"; página não encontrada.
  - Banco: `SELECT p.id, p.search_id FROM search.protocols p WHERE p.plate='QAA1001';` e `SELECT count(*) FROM search.searches WHERE plate='QAA1001';` (deve ser 1).
  - Requisitos: RF-2, RF-3, RNF-11.
- **QA-06** — O motorista usa o celular e consulta sem rolagem horizontal.
  - Passos: viewport 375×667, repetir QA-01 com `QAA1006`. Esperado: tudo legível e clicável.
  - Requisitos: RF-20.

### TQ-02 — Motorista: pagamento e acompanhamento

- **QA-07** — O motorista paga o total por PIX e acompanha até os débitos serem quitados.
  - Passos: consultar `QAD1001`, escolher total + PIX, gerar o código, aguardar.
  - Esperado: PIX copia e cola de 2238,13 com validade; botão copiar; status avança sozinho até pago/liquidado, item a item.
  - Banco: `SELECT o.status, o.paid_at, i.debt_type, i.status, i.bank, i.receipt FROM payments.orders o JOIN payments.order_items i ON i.order_id=o.id WHERE o.plate='QAD1001';`
  - Requisitos: RF-10, RF-13, RF-14, RF-15, RF-16, RF-17, RF-18, RF-21, RN-8, RN-13, RN-14, RN-15.
- **QA-08** — O motorista paga só o IPVA no cartão em 6x sem que o número do cartão passe pela plataforma.
  - Passos: placa `QAD1002`, só IPVA, cartão 6x (número de teste que o formulário aceite). Conferir as requisições de rede.
  - Esperado: 6 × 347,91; número do cartão só na chamada a `:8091`; pedido aprovado e liquidado.
  - Banco: `SELECT a.method, a.installments, a.gateway, a.amount, a.status FROM payments.payment_attempts a JOIN payments.orders o ON o.id=a.order_id WHERE o.plate='QAD1002';` e conferir que o número do cartão não aparece em `payments.*` nem em `docker compose logs`.
  - Requisitos: RF-12, RF-21, RN-9, RN-22, RNF-4.
- **QA-09** — O motorista tenta pagar de novo um débito já pago e é impedido.
  - Passos: consultar `QAD1001` e tentar pagar o total. Esperado: mensagem de débito já em pedido, sem novo pedido.
  - Banco: `SELECT count(*) FROM payments.orders WHERE plate='QAD1001';` (1).
  - Requisitos: RN-12.
- **QA-10** — O motorista paga primeiro só as multas e depois o IPVA do mesmo carro.
  - Passos: placa `QAD1E03`: só multas em 1x no cartão (569,83); depois só IPVA por PIX.
  - Esperado: dois pedidos, ambos pagos. Banco: `SELECT option, total_amount, status FROM payments.orders WHERE plate='QAD1E03';`
  - Requisitos: RN-7, RN-9, RN-12.
- **QA-11** — O motorista paga pelo celular e volta ao pedido depois pelo link.
  - Passos: viewport 375×667, placa `QAD1004`, PIX; fechar e reabrir `/pedido/<id>`; abrir um id inexistente.
  - Esperado: sem rolagem horizontal; status recuperado; pedido inexistente com mensagem.
  - Requisitos: RF-14, RF-21.

### TQ-03 — Parceiros com falha

- **QA-12** — Um provedor de consulta cai e o motorista recebe os débitos pelo outro.
  - Passos: `MOCK_PROVIDER_A_FAILURE=unavailable`; consultar `QAF1001` e `QAF1002`.
  - Banco: `SELECT DISTINCT d.fetcher FROM search.debts d JOIN search.searches s ON s.id=d.search_id WHERE s.plate LIKE 'QAF100%';` e `SELECT * FROM orchestrator.breaker_state;`
  - Requisitos: RF-7, RF-8, RF-9, RF-22, RN-20.
- **QA-13** — Os dois provedores caem e o motorista vê um erro com código de rastreio e pode tentar de novo.
  - Passos: A e B `unavailable`; consultar `QAF1003`; voltar ao padrão e clicar de novo em "Consultar débitos" (esperar o circuit breaker, se preciso).
  - Banco: `SELECT status FROM search.searches WHERE plate='QAF1003';`
  - Requisitos: RF-1, RN-20.
- **QA-14** — O provedor está lento e o motorista acompanha a busca até o resultado.
  - Passos: A e B `slow` com `MOCK_PROVIDER_{A,B}_DELAY_MS` ajustado para passar de 5 s no total (A `slow` sozinho também serve); consultar `QAF1004`.
  - Esperado: tela de acompanhamento e depois o resultado, sem ação do usuário.
  - Requisitos: RF-2, RF-3.
- **QA-15** — A maquininha principal falha e o motorista conclui o pagamento pela reserva.
  - Passos: `MOCK_CARD_A_RESULT=technical_failure`; placa `QAF1005`, cartão. Esperado: nova tokenização em `card-b` e aprovação.
  - Banco: tentativas com `gateway`, `status`, `next_gateway`.
  - Requisitos: RF-12, RF-15, RN-19.
- **QA-16** — O cartão é recusado, o motorista é avisado e consegue pagar depois.
  - Passos: `MOCK_CARD_A_RESULT=decline`; placa `QAF1006`; voltar ao padrão e pagar de novo.
  - Esperado: recusa clara, sem tentar outro gateway; segundo pedido aprovado. Banco: `SELECT status, status_reason FROM payments.orders WHERE plate='QAF1006';`
  - Requisitos: RN-12, RN-19.
- **QA-17** — O antifraude pede revisão: uma segunda opinião aprova; duas revisões recusam.
  - Passos: `MOCK_ANTIFRAUD_PRIMARY_RESULT=review` (placa `QAF1007`, aprovado); com `..._SECONDARY_RESULT=review` também (placa `QAF1008`, recusado).
  - Requisitos: RF-15, RN-18.
- **QA-18** — Os bancos estão fechados e o pagamento é reagendado até a reabertura.
  - Passos: `MOCK_BANK_A_RESULT=out_of_hours MOCK_BANK_B_RESULT=out_of_hours` com `MOCK_BANK_{A,B}_REOPEN_SECONDS=60`; placa `QAF1009`, PIX.
  - Esperado: pedido em liquidação, item aguardando; após a reabertura, liquidado. Banco: `status, retry_at, retry_step, bank` em `payments.order_items`.
  - Requisitos: RF-17, RF-18, RN-14.
- **QA-19** — O banco principal não tem saldo e o plano B paga; se o banco rejeita de vez, o caso vai para análise manual sem perder o dinheiro.
  - Passos: `MOCK_BANK_A_RESULT=no_balance` (placa `QAF1010`, liquida pelo `bank-b`); `MOCK_BANK_A_RESULT=definitive_error MOCK_BANK_B_RESULT=definitive_error` (placa `QAF1011`, itens `MANUAL`).
  - Banco: `bank, status, status_reason` dos itens e `paid_at` do pedido.
  - Requisitos: RF-18, RN-16.
- **QA-20** — O boleto volta como já pago e o item vai para análise manual.
  - Passos: `MOCK_PROVIDER_A_BILL_RESULT=already_paid`; placa `QAF1012`, PIX.
  - Esperado: status compreensível na tela; itens `MANUAL` com motivo; `paid_at` preenchido.
  - Requisitos: RF-10, RN-16, RN-17.
- **QA-21** — O cliente contesta a compra no cartão e a plataforma registra sem desfazer a quitação.
  - Passos: `MOCK_CARD_A_CHARGEBACK=true`; placa `QAF1013`, cartão. Banco: `SELECT status, chargeback_at FROM payments.orders WHERE plate='QAF1013';`
  - Requisitos: RF-16, RN-21.
- **QA-22** — O motorista não paga o PIX a tempo, o pedido expira e o débito é liberado; uma consulta vencida não gera pedido.
  - Pré-condições: anotar os valores atuais; `UPDATE payments.app_config SET value='1' WHERE key='order.expiry_minutes';` (a configuração é relida a cada 30 s: aguardar pelo menos esse tempo).
  - Passos: `MOCK_PIX_A_RESULT=never_confirm`; placa `QAF1014`, PIX; aguardar expirar; criar novo pedido da mesma placa. Depois `UPDATE ... SET value='1' WHERE key='consultation.validity_seconds';`, consultar `QAF1015`, aguardar e tentar pagar (mensagem de consulta expirada).
  - **Restaurar**: `order.expiry_minutes=30` e `consultation.validity_seconds=1800`, mocks no padrão.
  - Requisitos: RN-10, RN-11, RN-13.
- **QA-23** — O serviço de pagamentos está fora e o motorista ainda vê os débitos.
  - Passos: `docker compose -f local/docker-compose.yml stop payments-api`; consultar `QAF1016`; `start payments-api` e tentar carregar as opções de novo.
  - Esperado: débitos visíveis, aviso de opções indisponíveis e depois as opções.
  - Requisitos: RF-1, RF-11, RNF-7.

### TQ-04 — Segurança, borda e operação

- **QA-24** — Um curioso tenta acessar rotas internas e portas fechadas e não consegue.
  - Passos: `GET /internal/...`, rota inexistente, rota pública com barra final (404, sem 307); `docker compose ps` mostra só gateway, frontend, 8091 e 15672, todos em `127.0.0.1`; CORS liberado só para `http://localhost:5173`.
  - Requisitos: RF-19, RNF-1.
- **QA-25** — Pedidos malformados são rejeitados e um pedido repetido não cobra duas vezes.
  - Passos: via `curl` no gateway: JSON inválido, campo faltando, corpo > 16 KB, pedido sem `Idempotency-Key`; criar pedido PIX (placa `QAG1001`) e repetir com a mesma chave; mesma chave com corpo diferente.
  - Banco: `SELECT count(*) FROM payments.orders WHERE plate='QAG1001';` (1).
  - Requisitos: RF-13, RF-19, RNF-6.
- **QA-26** — Um aviso de pagamento falsificado ou antigo é recusado.
  - Passos: `POST /webhooks/pix-a` com assinatura errada e com assinatura certa e timestamp de 10 min atrás (formato em `mocks/README.md`; não imprimir o segredo).
  - Esperado: recusados; nenhum pedido muda.
  - Requisitos: RF-16, RNF-2.
- **QA-27** — O suporte segue um pedido de ponta a ponta pelo código de rastreio sem ver dados sensíveis.
  - Passos: consultar `QAG1002` por `curl -i`; procurar o `X-Trace-Id` em `docker compose logs`; conferir JSON, placa mascarada, sem token nem cartão.
  - Banco: `SELECT trace_id FROM search.protocols WHERE plate='QAG1002';`
  - Requisitos: RNF-4, RNF-5.
- **QA-28** — Um robô faz pedidos demais e é bloqueado; sem o Redis, o site continua.
  - Passos: mais de 120 requisições em 1 min (429 com `Retry-After`; trocar `X-Forwarded-For` não libera); aguardar a janela; `stop redis`, consultar (passa, com aviso no log), `start redis`.
  - Requisitos: RNF-3.
- **QA-29** — No fim do dia não sobra mensagem perdida.
  - Passos: conferir as filas pela API do RabbitMQ (DLQs vazias) e o outbox.
  - Banco: `SELECT count(*) FROM search.outbox_events WHERE published_at IS NULL;` e o mesmo em `payments.outbox_events`; schemas `search`, `payments` e `orchestrator` separados.
  - Requisitos: RNF-6, RNF-10, RF-23.

## 3. Plano de execução

| Onda | TODOs | Observação |
| --- | --- | --- |
| 1 | TQ-01 | Mocks no padrão. |
| 2 | TQ-02 | Mesmo navegador do Playwright: sequencial. |
| 3 | TQ-03 | Altera mocks e configuração, que valem para todos. |
| 4 | TQ-04 | Rate limit bloqueia o IP e derruba o Redis. |

## 4. Matriz de aceite

| Requisito | Cenários | Resultado |
| --- | --- | --- |
| RF-1 a RF-6, RF-11, RF-20 | QA-01 a QA-06, QA-13, QA-14, QA-23 | ✅ |
| RF-7 a RF-9, RF-22 | QA-01, QA-12, QA-13 | ✅ |
| RF-10, RF-12 a RF-18, RF-21 | QA-07 a QA-11, QA-15 a QA-21 | ✅ |
| RF-19, RF-23 | QA-24, QA-25, QA-29 | ✅ |
| RN-1 a RN-9 | QA-01 a QA-04, QA-07, QA-08, QA-10 | ✅ |
| RN-10 a RN-13 | QA-09, QA-16, QA-22 | ✅ |
| RN-14 a RN-17 | QA-07, QA-18 a QA-20 | ✅ |
| RN-18 a RN-22 | QA-08, QA-12, QA-15 a QA-17, QA-21 | ✅ |
| RNF-1 a RNF-7 | QA-08, QA-23 a QA-29 | ✅ |
| RNF-8, RNF-9, RNF-12 | Estruturais: cobertos pela revisão de código | ✅ (revisão) |
| RNF-10, RNF-11 | QA-05, QA-29 | ✅ |

**Resultado:** 29 de 29 cenários aprovados.

### Ajustes feitos a partir do QA

| Achado | Correção | Verificação |
| --- | --- | --- |
| Coluna "Valor atualizado" cortada no celular | Fonte e espaçamento da tabela de débitos | E2E-01 (celular) |
| Itens de pedido expirado ou recusado apareciam como "Na fila" | Passam a mostrar "Não quitado" | E2E-22 |
| PostgreSQL gravava a placa completa no log ao barrar débito duplicado | `log_error_verbosity=terse` no compose | Pedido duplicado repetido: 409 e log sem a placa |
| README do gateway informava 422 sem `Idempotency-Key` | README corrigido (400) | Documentação |

### Observações não corrigidas (baixa severidade)

- Botão "Tentar novamente" em consulta ou pedido inexistente, onde repetir não resolve.
- Motivo repetido na tela de cartão recusado e links de rodapé sem estilo.
- `favicon.ico` inexistente (404 no console).
