---
name: FEAT-001 — Plano de testes E2E
overview: frontend-web, 6 casos novos em 1 spec.
status: done
todos:
  - id: TE-01
    content: cypress/e2e/consulta-assincrona.cy.js
    agent: E2ETestEngineer
    repo: frontend-web
    status: done
---

# Plano de Testes E2E — FEAT-001 Consulta assíncrona com notificação

## 1. Escopo
Tela inicial (formulário de protocolo) e tela de acompanhamento (mensagem, protocolo, polling e saída).

## 2. Estratégia
Backend simulado com `cy.intercept` (comandos `cy.stub*` e fixtures existentes). Protocolo em formato UUID
nos casos que usam o formulário. Viewports de desktop e celular. Só PT-BR (o projeto não tem i18n).

## 3. TODOs
### TE-01 — `cypress/e2e/consulta-assincrona.cy.js`
- **Repositório**: frontend-web
- **Telas / componentes**: `HomePage`, `ProtocolForm`, `ConsultaPage`, `ConsultaLoading`
- **Fixtures a criar**: nenhuma (reutilizar `support/fixtures.js`)
- **`data-testid` a adicionar**: nenhum (`protocol-input`, `protocol-submit`, `protocol-error`,
  `consulta-mensagem`, `consulta-protocolo-pendente` já existem)
- **Casos**:
  - **E2E-25** — Numa consulta nova o cliente vê o aviso de que será notificado e o protocolo, que continuam na
    tela enquanto ela atualiza sozinha, até os débitos aparecerem.
    - Arrange: `POST` 202 com a mensagem de busca nova; `GET` 202 com a mensagem de andamento.
    - Act: consultar a placa; aguardar ao menos duas chamadas `GET`; trocar o stub para 200.
    - Assert: mensagem do `POST` não é trocada; protocolo e aviso de que pode sair visíveis; resultado aparece.
    - Requisitos: RF-1, RF-3, RN-1, RN-9
  - **E2E-26** — O cliente busca pelo protocolo uma consulta ainda em andamento, vê que ela já está em andamento e
    depois vê os débitos.
    - Arrange: `GET` 202 com a mensagem de andamento.
    - Act: informar o protocolo na tela inicial e enviar; trocar o stub para 200.
    - Assert: mensagem de andamento e protocolo; depois o resultado; nenhum `POST`.
    - Requisitos: RF-2, RF-4, RN-9
  - **E2E-27** — O cliente cola o protocolo com espaços e letras maiúsculas e vê os débitos na hora.
    - Arrange: `GET` 200.
    - Act: informar o UUID com espaços e maiúsculas e enviar.
    - Assert: URL com o protocolo normalizado; débitos visíveis.
    - Requisitos: RF-4, RN-4
  - **E2E-28** — Com o protocolo em branco ou fora do formato o cliente vê o aviso e nada é consultado.
    - Arrange: `GET` 200 registrado.
    - Act: enviar em branco; enviar texto inválido.
    - Assert: "Protocolo inválido. Confira o código recebido na consulta."; fica na tela inicial; zero `GET`.
    - Requisitos: RF-4
  - **E2E-29** — O cliente sai da tela durante a consulta, a tela para de atualizar e, ao consultar a placa de
    novo, ele vê os débitos na hora.
    - Arrange: `POST` e `GET` 202.
    - Act: consultar a placa; voltar ao início; esperar mais que um intervalo de polling; trocar os stubs para
      200 e consultar de novo.
    - Assert: nenhuma chamada `GET` nova depois de sair; débitos visíveis na segunda consulta.
    - Requisitos: RF-3, RF-5, RN-4
  - **E2E-30** — No celular o cliente vê a tela inicial e a tela de espera sem precisar rolar para o lado.
    - Arrange: viewport de celular; `POST` e `GET` 202 com protocolo UUID.
    - Act: abrir a tela inicial; consultar a placa.
    - Assert: sem rolagem horizontal nas duas telas.
    - Requisitos: RF-3, RF-4
- **Validação**: `npm run lint && npm run test:e2e`

## 4. Rastreabilidade
| Requisito | Casos |
| --- | --- |
| RF-1, RN-1 | E2E-25 |
| RF-2, RN-9 | E2E-25, E2E-26 |
| RF-3 | E2E-25, E2E-29, E2E-30 |
| RF-4 | E2E-26, E2E-27, E2E-28, E2E-30 |
| RF-5, RN-4 | E2E-27, E2E-29 |

Os demais requisitos são de backend (plano de testes e QA).
