---
name: Primeira entrega — Plano de testes E2E
overview: frontend-web, 3 specs Cypress, 24 casos
status: done
todos:
  - id: TE-01
    content: cypress/e2e/consulta.cy.js (e configuração do Cypress)
    agent: E2ETestEngineer
    repo: frontend-web
    status: completed
  - id: TE-02
    content: cypress/e2e/pagamento.cy.js
    agent: E2ETestEngineer
    repo: frontend-web
    status: completed
  - id: TE-03
    content: cypress/e2e/pedido.cy.js
    agent: E2ETestEngineer
    repo: frontend-web
    status: completed
---

# Plano de Testes E2E — Primeira entrega

## 1. Escopo

Telas de início/consulta, pagamento e pedido do `frontend-web`.

## 2. Estratégia

- Cypress (ainda não instalado: TE-01 instala, configura, cria o script `npm run test:e2e` e as fixtures comuns; TE-02 e TE-03 vêm depois e rodam em paralelo).
- Backend e tokenização simulados com `cy.intercept` (formatos da seção 9.2 do plano de desenvolvimento). Seletores `data-testid`. Interface só em português. Um caso em viewport de celular por spec.
- Os specs rodam contra o servidor do Vite (porta própria, sem usar a stack do Docker).

## 3. TODOs

### TE-01 — `cypress/e2e/consulta.cy.js`
- **Telas**: `HomePage`, `ConsultaPage`, `features/consulta/**`
- **Casos**:
  - **E2E-01** — Quem digita a placa com minúsculas e hífen é levado ao resultado com débitos, resumo e opções. (RF-20, RN-1, RN-7)
  - **E2E-02** — Placa inválida mostra o aviso e nada é enviado. (RN-1)
  - **E2E-03** — Consulta demorada mostra o carregamento e depois o resultado. (RF-20)
  - **E2E-04** — Com os provedores fora, "Tentar novamente" faz uma consulta nova. (R-07)
  - **E2E-05** — Muitas consultas seguidas mostram o aviso de limite; erro de servidor mostra mensagem e código de suporte. (RF-20)
  - **E2E-06** — Sem opções de pagamento, o cliente vê o aviso e tenta de novo. (RF-20)
  - **E2E-07** — Placa sem débitos mostra o estado vazio. (RF-20)
  - **E2E-08** — Protocolo inexistente e rota desconhecida mostram página de não encontrado, também no celular. (RF-20)

### TE-02 — `cypress/e2e/pagamento.cy.js`
- **Telas**: `PagamentoPage`, `features/pagamento/**`, `gateways/**`
- **Casos**:
  - **E2E-09** — Pagar por PIX cria o pedido com chave de idempotência e mostra o código. (RF-21)
  - **E2E-10** — Pagar com cartão envia os dados só à tokenização; o pedido leva apenas o token. (RN-22)
  - **E2E-11** — Cartão preenchido errado mostra os erros e nada é enviado. (RF-21)
  - **E2E-12** — Gateway de cartão fora: tokeniza no próximo e cobra o mesmo pedido. (RN-19)
  - **E2E-13** — Se a tokenização no próximo gateway falhar, a nova tentativa usa o mesmo pedido. (R-07)
  - **E2E-14** — Sem resposta, 502 ou 504: tentar de novo reenvia a mesma chave e o mesmo corpo. (R-07)
  - **E2E-15** — Débito já em outro pedido e consulta vencida mostram a mensagem certa. (RN-11, RN-12)
  - **E2E-16** — No celular, o cliente paga com cartão parcelado e vê a parcela. (RN-9)

### TE-03 — `cypress/e2e/pedido.cy.js`
- **Telas**: `PedidoPage`, `PagarNovamente`, `PixPayment`, `PedidoItens`
- **Casos**:
  - **E2E-17** — O PIX mostra o código para copiar e a validade, e a tela atualiza até o pedido ser liquidado. (RF-21, RN-13)
  - **E2E-18** — Item em pendência manual mostra o motivo. (RN-16)
  - **E2E-19** — Pagamento em confirmação não oferece pagar de novo e segue atualizando. (R-06, R-07)
  - **E2E-20** — Cartão indisponível: "Pagar novamente" com cartão usa o próximo gateway. (R-07)
  - **E2E-21** — PIX vencido ou cartão sem cobrança: "Pagar novamente" com PIX gera um novo código. (R-07)
  - **E2E-22** — Pedido recusado ou expirado mostra o motivo, sem pagar de novo. (RN-13)
  - **E2E-23** — Pedido inexistente e falha de rede mostram mensagem com opção de tentar. (RF-21)
  - **E2E-24** — No celular, o cliente acompanha os itens do pedido. (RF-21)

- **Validação**: `npm run test:e2e -- --spec <spec>`, `npm run lint` e `npm run build`

## 4. Rastreabilidade

| Requisito | Casos |
| --- | --- |
| RF-20 | E2E-01 a E2E-08 |
| RF-21 | E2E-09 a E2E-24 |
| RN-1, RN-7, RN-9, RN-19, RN-22 | E2E-01, E2E-02, E2E-10, E2E-12, E2E-16 |
| RN-11 a RN-16 | E2E-15, E2E-17, E2E-18, E2E-22 |
