---
name: FEAT-002 — Plano de QA
overview: Site, api-gateway e banco local; 7 cenários em 5 TODOs executados em sequência.
status: done
todos:
  - id: TQ-01
    content: Cliente — jornada completa com PIX e consulta repetida
    agent: QAEngineer
    status: done
  - id: TQ-02
    content: Cliente — cartão com troca de gateway e boleto com valor diferente
    agent: QAEngineer
    status: done
  - id: TQ-03
    content: Cliente — busca demorada, reaproveitada e aviso de resultado não lido
    agent: QAEngineer
    status: done
  - id: TQ-04
    content: Borda pública — erros e segurança do rastreio
    agent: QAEngineer
    status: done
  - id: TQ-05
    content: Desenvolvedor — relatório da skill protocol-analysis
    agent: QAEngineer
    status: done
---

# Plano de QA — FEAT-002 Rastreio único por jornada e boleto no valor atualizado

## 1. Ambiente

- Pasta do Compose: `/Users/victorhad/Developer/vehicle-debts/infrastructure`, arquivo `local/docker-compose.yml`. Containers já reconstruídos com o código novo e saudáveis. **Não reconstruir nem recriar os serviços das APIs** (os logs se perdem).
- Site: `http://localhost:5173`. API pública: `http://localhost:8000`. Mock de tokenização: `http://localhost:8091`.
- Limite de 120 pedidos por minuto por IP (webhooks: 600).
- Logs: `docker compose -f local/docker-compose.yml logs --no-log-prefix api-gateway debts-search-api fetcher-orchestrator-api fetch-strategies payments-api checkout settlement-worker | grep -F '<id>'`.
- Banco (somente leitura): `docker compose -f local/docker-compose.yml exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "SELECT ..."'`. O MCP `postgres` pode apontar para outro banco; usar o comando acima.
- Mocks: mudar só pela variável no comando, sem editar arquivo: `VAR=valor docker compose -f local/docker-compose.yml up -d mock-providers`. **Ao terminar, voltar ao padrão** com `docker compose -f local/docker-compose.yml up -d mock-providers`.
- `REFERENCE_DATE=2024-05-10`: IPVA 1500,00 → 1800,00; MULTA 300,50 → 555,93; total 2.355,93; PIX 2.238,13.
- Sem login. Serviços externos são todos mocks locais. Sem feature flag.
- Cartão de teste: `5395284776171862`, Maria Silva, 12/2030, CVV 123.
- Sobre o rastreio: quando o pedido chega com o protocolo já existente (acompanhar consulta, criar pedido, pagar, webhook), as linhas de chegada no `api-gateway` têm um `trace_id` provisório; as linhas seguintes usam o `trace_id` da jornada e guardam o provisório em `request_trace_id`. Isso é o esperado.
- Cada TODO usa placas próprias. Não apagar dados nem usar `down -v`.

## 2. TODOs

### TQ-01 — Cliente: jornada completa com PIX e consulta repetida

- **Cenários**:
  - **QA-01** — O cliente consulta a placa, escolhe pagar tudo por PIX, o pagamento é confirmado e os dois débitos são quitados no valor com juros; o time consegue ver a jornada inteira com um único código de rastreio.
    - Persona e acesso: cliente no site.
    - Pré-condições: placa `QAA1001` nunca consultada.
    - Passos: consultar a placa no site; esperar o resultado; escolher "tudo" com PIX; confirmar; acompanhar até o pedido ficar quitado.
    - Resultado esperado: débitos 1.800,00 e 555,93; PIX de 2.238,13; itens quitados; valores bem formatados na tela.
    - Verificação nos logs: pegar o `trace_id` em `search.protocols`. Filtrando por ele aparecem `api-gateway`, `debts-search-api`, orquestrador, `fetch-strategies`, `payments-api`, `checkout` (webhook) e `settlement-worker` (boleto e liquidação). Toda linha ligada ao protocolo tem `trace_id` e `protocol_id` (procurar linhas com um e sem o outro). Filtrando pelo `protocol_id`, achar o mesmo `trace_id` e os provisórios ligados por `request_trace_id`. Em cada chamada, `request_received` do `api-gateway` vem antes (no horário) dos logs das APIs chamadas. Nenhum código de barras, CPF, dado de cartão ou corpo de pedido nos logs.
    - Verificação no banco: `SELECT id, trace_id FROM search.protocols WHERE plate='QAA1001';` `SELECT protocol_id, status, total_amount, trace_id FROM payments.orders WHERE plate='QAA1001';` `SELECT debt_type, updated_amount, bill_amount, status, status_reason FROM payments.order_items WHERE plate='QAA1001';` `SELECT method, gateway, status, trace_id FROM payments.payment_attempts a JOIN payments.orders o ON o.id=a.order_id WHERE o.plate='QAA1001';` — todos os `trace_id` iguais e `bill_amount = updated_amount`.
    - Requisitos: RN-1, RN-2, RN-4, RN-5, RF-1, RF-2, RF-3, RF-4, RF-6, RF-7, RF-8, RNF-2, RNF-6
  - **QA-02** — Outra pessoa consulta a mesma placa logo depois e recebe o resultado guardado, com um rastreio novo que aponta para a consulta original.
    - Persona e acesso: cliente no site (aba anônima / contexto novo), viewport de celular.
    - Pré-condições: QA-01 feito há menos de 25 min.
    - Passos: consultar `QAA1001` de novo.
    - Resultado esperado: resultado na hora, tela correta no celular.
    - Verificação nos logs: o `trace_id` da nova consulta é diferente do da QA-01 e a linha da resposta por cache traz `origin_protocol_id` e `origin_trace_id` da consulta original. Conferir se esta consulta ganhou um protocolo novo ou o mesmo e se o comportamento segue RN-2/RN-8.
    - Verificação no banco: `SELECT id, trace_id, created_at FROM search.protocols WHERE plate='QAA1001' ORDER BY created_at;`
    - Requisitos: RN-2, RN-8, RF-5

### TQ-02 — Cliente: cartão com troca de gateway e boleto com valor diferente

- **Cenários**:
  - **QA-03** — O primeiro processador de cartão falha, o cliente paga pelo segundo em 6 vezes, e a jornada continua com o mesmo código de rastreio.
    - Persona e acesso: cliente no site.
    - Pré-condições: placa `QAB2002`; mock com `MOCK_CARD_A_RESULT=technical_failure`.
    - Passos: consultar; escolher somente IPVA, cartão em 6x; informar o cartão uma vez (o site passa sozinho para o segundo processador).
    - Resultado esperado: 6 parcelas de 347,91; pedido aprovado e quitado.
    - Verificação nos logs: as duas tentativas e a liquidação no mesmo `trace_id` do protocolo; nenhum dado de cartão.
    - Verificação no banco: `SELECT a.sequence, a.gateway, a.status, a.trace_id FROM payments.payment_attempts a JOIN payments.orders o ON o.id=a.order_id WHERE o.plate='QAB2002' ORDER BY a.sequence;` `SELECT updated_amount, bill_amount, status FROM payments.order_items WHERE plate='QAB2002';`
    - Requisitos: RN-1, RN-5, RF-6, RF-7, RF-8, RNF-2
  - **QA-04** — O órgão emite o boleto com valor diferente do calculado; o débito não é pago automaticamente, vai para análise manual e o cliente é avisado.
    - Persona e acesso: cliente no site.
    - Pré-condições: placa `QAC3003`; mock com `MOCK_PROVIDER_A_BILL_RESULT=amount_changed MOCK_PROVIDER_B_BILL_RESULT=amount_changed`.
    - Passos: consultar; pagar tudo com PIX; acompanhar o pedido.
    - Resultado esperado: itens em análise manual com mensagem compreensível sobre mudança de valor; nada aparece como quitado.
    - Verificação nos logs: aviso `bill_amount_mismatch` com os dois valores, com `trace_id` e `protocol_id`; sem código de barras.
    - Verificação no banco: `SELECT debt_type, updated_amount, bill_amount, status, status_reason, settlement_attempts, receipt IS NOT NULL AS tem_recibo FROM payments.order_items WHERE plate='QAC3003';` — `MANUAL`, `bill_amount_changed`, sem recibo.
    - Requisitos: RN-6, RF-9

### TQ-03 — Cliente: busca demorada, reaproveitada e aviso de resultado não lido

- **Cenários**:
  - **QA-05** — A busca demora; a pessoa consulta a mesma placa outra vez enquanto ainda está em andamento e depois vê o resultado; em outra busca, fecha a página e o sistema registra o aviso de resultado pronto. Tudo rastreável.
    - Persona e acesso: cliente no site.
    - Pré-condições: placas `QAD4004` e `QAD4005`; mock com `MOCK_PROVIDER_A_FAILURE=slow MOCK_PROVIDER_A_DELAY_MS=30000`.
    - Passos: (a) consultar `QAD4004`; em outro contexto consultar a mesma placa antes de terminar; esperar o resultado; depois buscar pelo protocolo no campo da tela inicial. (b) consultar `QAD4005` e fechar a página logo em seguida (não consultar mais); esperar cerca de 50 s.
    - Resultado esperado: mensagem de busca em andamento, mesmo protocolo nas duas consultas, resultado em cerca de 30 s; busca por protocolo mostra o resultado.
    - Verificação nos logs: (a) a segunda consulta e os acompanhamentos entram no `trace_id` da primeira; (b) `search_notification` e o log da busca concluída com o `trace_id` e o `protocol_id` daquela busca.
    - Verificação no banco: `SELECT p.id, p.plate, p.trace_id, s.status, s.notified_at FROM search.protocols p JOIN search.searches s ON s.id=p.search_id WHERE p.plate IN ('QAD4004','QAD4005');`
    - Requisitos: RN-2, RF-5, RF-3, RNF-6

### TQ-04 — Borda pública: erros e segurança do rastreio

- **Cenários**:
  - **QA-06** — Alguém tenta forjar o código de rastreio, manda dados inválidos, chama uma rota proibida ou faz pedidos demais; cada caso é recusado ou ignorado, com um código de suporte próprio e sem expor dados internos.
    - Persona e acesso: cliente no site e chamada direta à API pública (`curl`).
    - Pré-condições: placa `QAE5005`.
    - Passos:
      1. `POST /api/v1/consultas` com cabeçalhos `traceparent` e `X-Protocol-Id` forjados (valores válidos no formato): o `X-Trace-Id` da resposta e os logs não usam os valores forjados; a resposta não traz `X-Protocol-Id`.
      2. Repetir com `GET /api/v1/consultas/{protocolo}` e conferir que o `X-Trace-Id` é o da jornada.
      3. Placa inválida, protocolo inválido no caminho, protocolo de UUID v4 inexistente, `GET /internal/qualquer`, `GET /api/v1/pagamentos/gateway-cartao` duas vezes: cada um com seu próprio `trace_id`, erro no formato padrão.
      4. No site, provocar um erro (ex.: buscar um protocolo inexistente) e ver a mensagem com o código de suporte.
      5. Por último, passar do limite de pedidos (mais de 120 em um minuto): 429 com `trace_id`; `request_received` e `request_completed` registrados. Depois esperar 60 s.
    - Resultado esperado: como descrito; nenhuma falha 500.
    - Verificação nos logs: `request_received` sem ids nem corpo; linhas dos pedidos barrados têm o `trace_id` devolvido.
    - Verificação no banco: `SELECT id, trace_id FROM search.protocols WHERE plate='QAE5005';` (o `trace_id` gravado não é o forjado).
    - Requisitos: RN-3, RF-4, RNF-1, RNF-3

### TQ-05 — Desenvolvedor: relatório da skill protocol-analysis

- **Cenários**:
  - **QA-07** — O desenvolvedor pede a análise de um protocolo novo e recebe um relatório em que cada linha é explicada em linguagem de negócio, os números são legíveis e os problemas são apontados corretamente.
    - Persona e acesso: desenvolvedor, seguindo `mcp/.github/skills/protocol-analysis/SKILL.md` à risca (somente leitura).
    - Pré-condições: protocolo da QA-01 (`SELECT id FROM search.protocols WHERE plate='QAA1001' ORDER BY created_at LIMIT 1;`).
    - Passos: executar a skill e salvar o relatório em `/Users/victorhad/.copilot/session-state/629542cc-d37d-4251-83af-5382d2269dc5/files/relatorio-protocolo-qa.md`.
    - Resultado esperado: linha do tempo com a coluna "Explicação de negócio" (simples, sem termos técnicos, com a ligação com outros passos e serviços); nenhum texto quebrado por dois `R$` na mesma linha renderizada; um único formato de número; o `trace_id` da jornada e a ordem correta (entrada no `api-gateway` antes das APIs); seção de problemas sem o falso ou antigo problema do boleto sem juros e sem anomalia inventada. Se alguma instrução da skill for ambígua ou gerar erro, reportar como falha.
    - Verificação no banco: comparar os valores do relatório com `payments.orders` e `payments.order_items`.
    - Requisitos: RN-7, RF-10, RF-11

## 3. Plano de execução

| Onda | TODOs | Observação |
| --- | --- | --- |
| 1 | TQ-01 | Mocks no padrão |
| 2 | TQ-02 | Muda mocks de cartão e boleto; restaurar |
| 3 | TQ-03 | Muda o mock do provedor; restaurar |
| 4 | TQ-04, TQ-05 | Não mudam mocks; TQ-05 só lê |

## 4. Matriz de aceite

| Requisito | Cenários | Resultado |
| --- | --- | --- |
| RN-1 | QA-01, QA-03 | ✅ |
| RN-2 | QA-01, QA-02, QA-05 | ✅ |
| RN-3 | QA-06 | ✅ |
| RN-4 | QA-01 | ✅ |
| RN-5 | QA-01, QA-03 | ✅ |
| RN-6 | QA-04 | ✅ |
| RN-7 | QA-07 | ✅ |
| RN-8 | QA-02 | ✅ |
| RF-1, RF-2 | QA-01 | ✅ |
| RF-3 | QA-01, QA-05 | ✅ |
| RF-4 | QA-01, QA-06 | ✅ |
| RF-5 | QA-02, QA-05 | ✅ |
| RF-6, RF-7 | QA-01, QA-03 | ✅ |
| RF-8 | QA-01, QA-03 | ✅ |
| RF-9 | QA-04 | ✅ (após correção) |
| RF-10, RF-11 | QA-07 | ✅ (após ajustes na skill) |
| RNF-1, RNF-3 | QA-06 | ✅ |
| RNF-2 | QA-01, QA-03 | ✅ |
| RNF-4, RNF-5 | — (cobertos por revisão de código e testes) | ✅ |
| RNF-6 | QA-01, QA-05 | ✅ |

## 5. Falhas encontradas e corrigidas

| Cenário | Falha | Correção | Reteste |
| --- | --- | --- | --- |
| QA-04 | Quando o provedor informava `AMOUNT_CHANGED`, não saía o aviso `bill_amount_mismatch` com os dois valores. | `payments-api` registra o aviso nos dois caminhos; teste ajustado. | ✅ protocolo `26d6d79b-d4cd-4fff-8e60-b2ceb542596d` |
| QA-07 | A coleta de logs da skill misturava outro protocolo da mesma busca; a placa saía sem máscara no SQL; o exemplo do tópico 8 usava valores que pareciam reais. | Skill `protocol-analysis` ajustada. | ✅ coleta testada nos logs reais |

Observações: o Playwright MCP estava ocupado por outra sessão e os testes de tela usaram o navegador integrado. No QA-03 o site troca de processador de cartão sozinho, sem pedir o cartão de novo.
