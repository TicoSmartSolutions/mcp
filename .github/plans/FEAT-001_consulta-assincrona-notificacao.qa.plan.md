---
name: FEAT-001 — Plano de QA
overview: frontend-web, api-gateway e debts-search-api em stack local isolada; 13 cenários em 3 TODOs sequenciais
status: done
todos:
  - id: TQ-01
    content: Usuário que acompanha a consulta na tela
    agent: QAEngineer
    status: completed
  - id: TQ-02
    content: Usuário que sai da página e volta depois (desktop e celular)
    agent: QAEngineer
    status: completed
  - id: TQ-03
    content: Provedor acima de 120 s, falhas e prazo da busca
    agent: QAEngineer
    status: completed
---

# Plano de QA — FEAT-001 Consulta assíncrona com notificação

## 1. Ambiente

Stack **isolada** `vehicle-debts-qa`, construída com o código atual e com banco novo. A stack `vehicle-debts` do usuário não pode ser tocada.

| Item | Valor |
| --- | --- |
| Frontend | http://localhost:15173 |
| API (gateway) | http://localhost:18000 |
| Provedor A | simulado, lento em 20 s (B sem falha) |
| Contas | não há login |
| Feature flags e serviços externos | não há; todos os parceiros são simulados |

Comandos, sempre a partir de `/Users/victorhad/Developer/vehicle-debts/infrastructure`:

```bash
# banco (o MCP postgres não alcança este banco)
docker compose -p vehicle-debts-qa -f local/docker-compose.yml exec -T postgres sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "<SQL>"'
# logs
docker compose -p vehicle-debts-qa -f local/docker-compose.yml logs debts-search-api
# trocar o comportamento dos mocks (TQ-03): todas as variáveis abaixo são obrigatórias,
# senão o container tenta usar as portas da stack do usuário
GATEWAY_HOST_PORT=18000 FRONTEND_HOST_PORT=15173 MOCK_TOKENIZATION_HOST_PORT=18091 RABBITMQ_MANAGEMENT_HOST_PORT=25672 \
FRONTEND_ORIGIN=http://localhost:15173 VITE_API_URL=http://localhost:18000 VITE_GATEWAY_SDK_URL=http://localhost:18091 \
MOCK_PROVIDER_A_FAILURE=<none|slow|unavailable> MOCK_PROVIDER_A_DELAY_MS=<ms> MOCK_PROVIDER_B_FAILURE=<none|slow|unavailable> MOCK_PROVIDER_B_DELAY_MS=<ms> \
docker compose -p vehicle-debts-qa -f local/docker-compose.yml up -d --no-deps --wait mock-providers
```

Regras: nunca rodar `docker compose` sem `-p vehicle-debts-qa`; não editar `local/.env`; o limite de taxa é de 120 pedidos por minuto por IP; o resultado de uma placa fica 25 minutos em cache, então cada cenário usa sua própria placa.

## 2. TODOs

### TQ-01 — Usuário que acompanha a consulta na tela

- **Cenários**:
  - **QA-01** — O usuário pesquisa uma placa, recebe o protocolo na hora com a mensagem de notificação, a tela se atualiza sozinha e mostra os débitos quando o provedor lento responde.
    - Persona e acesso: visitante, frontend.
    - Pré-condições: placa `QAA1A11` nunca consultada; Provedor A em 20 s.
    - Passos: abrir a tela inicial, pesquisar a placa e não tocar em mais nada.
    - Resultado esperado: protocolo visível em menos de 3 s com "Em breve você será notificado quando seus débitos estiverem prontos."; a mensagem não muda durante a espera; `GET /api/v1/consultas/{protocolo}` a cada ~2 s; débitos e opções de pagamento aparecem sozinhos após ~20 s e as chamadas param.
    - Verificação no banco: `SELECT status, completed_at, delivered_at, notified_at FROM search.searches WHERE plate='QAA1A11'` → `CONCLUIDA`, `delivered_at` preenchido, `notified_at` nulo mesmo 20 s depois; nenhum `search_notification` para o protocolo. No log do `mock-providers`, só o Provedor A foi chamado (provedor lento é esperado).
    - Requisitos: RN-1, RN-2, RN-9, RF-1, RF-2, RF-3, RF-6, RNF-1, RNF-6
  - **QA-02** — Enquanto a busca está em andamento, o usuário pesquisa a mesma placa de novo e recebe o mesmo protocolo com o aviso de andamento.
    - Persona e acesso: visitante, frontend.
    - Pré-condições: placa `QAB2B22`.
    - Passos: pesquisar, voltar à tela inicial antes de 20 s e pesquisar a mesma placa.
    - Resultado esperado: mesmo protocolo e "Sua consulta já está em andamento. Em breve você será notificado.".
    - Verificação no banco: uma só linha em `search.searches` para a placa; uma só chamada ao provedor no log do `mock-providers`.
    - Requisitos: RN-8, RN-9, RF-1, RNF-5
  - **QA-03** — O usuário cola o protocolo (com espaços em volta) na tela inicial enquanto a busca roda e acompanha até o resultado.
    - Persona e acesso: visitante, frontend.
    - Pré-condições: placa `QAC3C33`, protocolo anotado.
    - Passos: voltar à tela inicial, colar `"  <protocolo>  "` no campo de protocolo e buscar.
    - Resultado esperado: aviso de andamento, atualização automática e débitos ao final.
    - Verificação no banco: `delivered_at` preenchido para a placa.
    - Requisitos: RN-4, RN-9, RF-2, RF-4
  - **QA-04** — Depois do resultado pronto, o usuário pesquisa de novo pela placa e pelo protocolo e vê os débitos imediatamente.
    - Persona e acesso: visitante, frontend.
    - Pré-condições: resultado do QA-01 concluído.
    - Passos: pesquisar `QAA1A11`; depois pesquisar o protocolo do QA-01.
    - Resultado esperado: débitos sem tela de espera nos dois casos.
    - Verificação no banco: nenhuma linha nova em `search.searches` para a placa; nenhuma chamada nova ao provedor.
    - Requisitos: RN-1, RN-4, RF-4, RF-5
  - **QA-05** — O usuário digita um protocolo inválido ou inexistente e é avisado sem a tela quebrar.
    - Persona e acesso: visitante, frontend.
    - Pré-condições: nenhuma.
    - Passos: buscar `abc123`; depois um UUID válido inexistente.
    - Resultado esperado: "Protocolo inválido. Confira o código recebido na consulta." no primeiro; mensagem clara de não encontrado no segundo.
    - Verificação no banco: não se aplica.
    - Requisitos: RF-4
  - **QA-06** — Duas buscas lentas feitas juntas ficam prontas no mesmo tempo, sem uma esperar a outra.
    - Persona e acesso: visitante, API.
    - Pré-condições: placas `QAD4D44` e `QAE5E55`.
    - Passos: `POST /api/v1/consultas` para as duas em seguida.
    - Resultado esperado: dois 202 imediatos; as duas concluem em ~20 s.
    - Verificação no banco: `completed_at - created_at` menor que 30 s nas duas.
    - Requisitos: RF-1, RNF-1, RNF-7

### TQ-02 — Usuário que sai da página e volta depois

- **Cenários**:
  - **QA-07** — O usuário pesquisa e sai da página; quando os débitos ficam prontos, o aviso aparece uma única vez no log.
    - Persona e acesso: visitante, frontend.
    - Pré-condições: placa `QAF6F66`.
    - Passos: pesquisar, anotar o protocolo, navegar para `about:blank` na hora e esperar 45 s.
    - Resultado esperado: exatamente um `search_notification` com o protocolo, placa mascarada, status `CONCLUIDA` e "Seus débitos estão prontos."; a placa completa não aparece nessa linha.
    - Verificação no banco: `notified_at` preenchido e `delivered_at` nulo, cerca de 10 s ou mais depois de `completed_at`.
    - Requisitos: RN-5, RN-7, RF-7, RNF-3
  - **QA-08** — O usuário avisado volta, pesquisa a placa e vê os débitos na hora, sem novo aviso.
    - Persona e acesso: visitante, frontend.
    - Pré-condições: QA-07.
    - Passos: pesquisar `QAF6F66`; depois o protocolo do QA-07.
    - Resultado esperado: débitos imediatos nos dois casos; continua um só aviso no log.
    - Verificação no banco: `delivered_at` preenchido, `notified_at` inalterado, uma só busca.
    - Requisitos: RN-4, RN-5, RF-5
  - **QA-09** — No celular, o usuário faz a consulta, vê a espera e depois os débitos sem rolagem horizontal.
    - Persona e acesso: visitante, frontend em 390×844.
    - Pré-condições: placa `QAG7G77`.
    - Passos: pesquisar e esperar; voltar à tela inicial e buscar pelo protocolo.
    - Resultado esperado: mensagem, protocolo e campos legíveis, sem estouro lateral; débitos ao final; sem erros no console.
    - Verificação no banco: `delivered_at` preenchido, `notified_at` nulo.
    - Requisitos: RF-3, RF-4

### TQ-03 — Provedor acima de 120 s, falhas e prazo da busca

Executar na ordem, porque as falhas abrem o circuit breaker. Ao terminar, voltar os mocks para A `slow` 20000 e B `none`, e religar o que foi parado.

- **Cenários**:
  - **QA-10** — O Provedor A passa de 120 s; o usuário continua esperando e recebe os débitos pelo Provedor B.
    - Persona e acesso: visitante, frontend.
    - Pré-condições: A `slow` 150000; B `none`; placa `QAH8H88`.
    - Passos: pesquisar e manter a tela aberta.
    - Resultado esperado: tela de espera por ~120 s, sem troca antes disso; depois os débitos aparecem sozinhos.
    - Verificação no banco: `CONCLUIDA` com `completed_at - created_at` entre 120 e 140 s; logs do `mock-providers` mostram B chamado só após ~120 s e A chamado uma vez (timeout não é repetido).
    - Requisitos: RN-2, RF-3, RF-6, RNF-2
  - **QA-11** — Os dois provedores estão fora; o usuário vê a mensagem de falha e, se tiver saído, é avisado da falha no log.
    - Persona e acesso: visitante, frontend.
    - Pré-condições: A e B `unavailable`; placas `QAI9I99` (fica na tela) e `QAJ1J11` (sai da tela na hora).
    - Passos: pesquisar a primeira e observar; pesquisar a segunda, ir para `about:blank` no mesmo passo automatizado (a falha leva menos de 1 s, e qualquer leitura da tela conta como entrega) e esperar 40 s.
    - Resultado esperado: mensagem de provedores indisponíveis na primeira, sem ficar atualizando; só a segunda gera `search_notification` com status `ERRO`.
    - Verificação no banco: as duas `ERRO`; `delivered_at` só na primeira, `notified_at` só na segunda.
    - Requisitos: RN-5, RN-6, RF-2, RF-7, RNF-2
  - **QA-12** — A busca fica sem resposta além do prazo e ninguém a acompanha; ela vira erro e o usuário é avisado.
    - Persona e acesso: visitante, API.
    - Pré-condições: mocks normais; `docker compose -p vehicle-debts-qa -f local/docker-compose.yml stop fetch-strategies`; no banco de QA, `UPDATE search.app_config SET value='40' WHERE key='search.deadline_seconds'` (se a configuração for lida só na subida, reiniciar `debts-search-api` com `restart`); placa `QAK2K22`.
    - Passos: `POST` e nenhum `GET`; esperar 70 s; depois restaurar `300` e `start fetch-strategies`.
    - Resultado esperado: um `search_notification` com status `ERRO` sem nenhuma leitura.
    - Verificação no banco: `ERRO`, `notified_at` preenchido, `delivered_at` nulo.
    - Requisitos: RN-3, RF-8
  - **QA-13** — A lista vazia de débitos também é entregue corretamente.
    - Persona e acesso: visitante, frontend.
    - Pré-condições: mocks A `slow` 20000 e B `none`, tudo religado; placa `ZZZ0000`.
    - Passos: pesquisar e esperar.
    - Resultado esperado: após a espera (ou pelo Provedor B, se o circuit breaker do A ainda estiver aberto), a tela informa que não há débitos.
    - Verificação no banco: `CONCLUIDA`, `delivered_at` preenchido.
    - Requisitos: RF-2, RF-3

## 3. Plano de execução

| Onda | TODOs | Observação |
| --- | --- | --- |
| 1 | TQ-01 | Um único navegador compartilhado |
| 2 | TQ-02 | Depois da onda 1 |
| 3 | TQ-03 | Altera os mocks e a configuração do banco de QA |

RNF-4 (novo canal entra como classe nova) é estrutural e foi conferido na revisão de código.

## 4. Matriz de aceite

| Requisito | Cenários | Resultado |
| --- | --- | --- |
| RN-1 | QA-01, QA-04 | ✅ |
| RN-2 | QA-01, QA-10 | ✅ B chamado só aos 120 s, sem repetir o timeout |
| RN-3 | QA-12 | ✅ com prazo reduzido para 40 s no banco de QA |
| RN-4 | QA-03, QA-04, QA-08 | ✅ a expiração de 25 min não foi esperada no QA |
| RN-5 | QA-07, QA-08, QA-11 | ✅ um aviso, ~10 s após a conclusão |
| RN-6 | QA-08, QA-11 | ✅ |
| RN-7 | QA-07 | ✅ |
| RN-8 | QA-02 | ✅ |
| RN-9 | QA-01, QA-02, QA-03 | ✅ |
| RF-1 | QA-01, QA-02, QA-06 | ✅ `POST` em cerca de 60 ms |
| RF-2 | QA-03, QA-11, QA-13 | ✅ |
| RF-3 | QA-01, QA-09, QA-10, QA-13 | ✅ |
| RF-4 | QA-03, QA-05, QA-09 | ✅ |
| RF-5 | QA-04, QA-08 | ✅ |
| RF-6 | QA-01, QA-10 | ✅ |
| RF-7 | QA-07, QA-11 | ✅ |
| RF-8 | QA-12 | ✅ |
| RNF-1 | QA-01, QA-06 | ✅ |
| RNF-2 | QA-10, QA-11 | ✅ |
| RNF-3 | QA-07, QA-12 | ✅ placa mascarada |
| RNF-4 | Revisão de código | ✅ |
| RNF-5 | QA-02 | ✅ no QA só em sequência, com uma réplica |
| RNF-6 | QA-01 | ✅ boleto segue com 3 s na configuração nova |
| RNF-7 | QA-06 e teste extra | ✅ 15 buscas simultâneas concluídas em 20,1–20,2 s |

Nenhum bug de produto foi encontrado.
