---
name: FEAT-001 — Consulta assíncrona com protocolo imediato e notificação
overview: Ajuste em debts-search-api, fetch-strategies, fetcher-orchestrator-api, frontend-web, infrastructure, api-gateway (docs) e mcp (docs), com 8 TODOs para o SoftwareEngineer em 3 ondas.
status: done
todos:
  - id: T-01
    content: Protocolo imediato com mensagem (o mesmo na busca pendente), sem long polling, cache de 25 min e prazo de 300 s
    agent: SoftwareEngineer
    repo: debts-search-api
    depends_on: []
    status: done
  - id: T-02
    content: Controle de entrega do resultado e notificação (log), uma por busca
    agent: SoftwareEngineer
    repo: debts-search-api
    depends_on: [T-01]
    status: done
  - id: T-03
    content: Timeout de 120 s nos provedores da consulta de débitos
    agent: SoftwareEngineer
    repo: fetcher-orchestrator-api
    depends_on: []
    status: done
  - id: T-04
    content: Esperar o provedor lento (cliente HTTP, retry e prazo do workflow)
    agent: SoftwareEngineer
    repo: fetch-strategies
    depends_on: []
    status: done
  - id: T-05
    content: Mensagem de espera com protocolo e busca por protocolo na tela inicial
    agent: SoftwareEngineer
    repo: frontend-web
    depends_on: []
    status: done
  - id: T-06
    content: Prefetch do worker, comentários do .env.example e roteiros do README
    agent: SoftwareEngineer
    repo: infrastructure
    depends_on: [T-02, T-03, T-04]
    status: done
  - id: T-07
    content: Atualizar a documentação do gateway (fim do long polling)
    agent: SoftwareEngineer
    repo: api-gateway
    depends_on: [T-01]
    status: done
  - id: T-08
    content: Atualizar a documentação global (mcp)
    agent: SoftwareEngineer
    repo: mcp
    depends_on: [T-02, T-03, T-04, T-05]
    status: done
---

# Plano de Desenvolvimento — FEAT-001 Consulta assíncrona com protocolo imediato e notificação

## 1. Objetivo

Hoje, um Provedor A lento é abandonado depois de 3 s (2 tentativas) e a busca vai para o Provedor B. Além disso, o `POST /consultas` segura o pedido por até 5 s (long polling). O comportamento desejado é:

- a pesquisa devolve o **protocolo na hora**, com a mensagem "Em breve você será notificado quando seus débitos estiverem prontos.";
- a tela consulta o protocolo **de 2 em 2 s** até os débitos chegarem;
- um provedor lento é **esperado** (até 120 s), sem troca de provedor;
- quem **sai da página** é notificado (nesta entrega, só no log);
- consultar de novo, pela **placa** ou pelo **protocolo**, devolve os débitos na hora;
- consultar de novo **antes** de ficar pronto devolve o **mesmo protocolo**, com a mensagem "Sua consulta já está em andamento. Em breve você será notificado.".

**Critérios de sucesso**:

- `POST` de placa sem cache responde 202 em menos de 1 s, com `protocolo` e `mensagem`.
- Com o Provedor A atrasado em 30 s, os débitos vêm do **A**, sem chamada ao B.
- Com a página fechada, o log `search_notification` aparece em até cerca de 15 s depois de a busca terminar.
- Nova consulta da mesma placa em até 25 min responde 200 na hora.
- Três consultas da mesma placa pendente devolvem o mesmo protocolo e geram, no máximo, um aviso.

## 2. Contexto

| Item | Valor |
| --- | --- |
| Tipo | Ajuste de comportamento |
| Público impactado | Usuário final (dono do veículo) e consumidores da API pública |
| Repositórios | debts-search-api, fetch-strategies, fetcher-orchestrator-api, frontend-web, infrastructure, api-gateway (docs), mcp (docs) |
| Feature flag | não se aplica |

Causas do comportamento atual:

| Onde | Valor atual | Efeito |
| --- | --- | --- |
| `fetcher-orchestrator-api/app/domain/fetcher_config.py` | timeout 3 s, 2 tentativas | o A lento é abandonado em cerca de 6 s |
| `fetch-strategies/worker.py` (`build_http_client` sem `timeout`) | 5 s (padrão da biblioteca) | **cortaria** qualquer timeout maior que 5 s |
| `fetch-strategies/core/resilience/stack.py` | timeout é repetido | 120 s viraria 240 s |
| `fetch-strategies/core/workflow/fetch_workflow.py` | prazo de 30 s | depois de 120 s no A, o B **nunca seria tentado** |
| `debts-search-api/app/config.py` | long polling 5 s, prazo da busca 30 s, cache 600 s | o `POST` demora e a busca vira `ERRO` em 30 s |

## 3. Escopo

### Dentro do escopo

- Resposta imediata com protocolo e mensagem.
- Mesmo protocolo para a mesma placa enquanto a busca está pendente.
- Espera do provedor lento na consulta de débitos.
- Notificação em log de quem não recebeu o resultado.
- Mensagem e protocolo na tela de espera e busca por protocolo na tela inicial.
- Cache por placa de 25 min.

### Fora do escopo

- Envio real de e-mail ou push e coleta de contato (não há login nem dados de contato).
- Mudança no boleto (categoria `bills`), no pagamento e na validade de 30 min da consulta para pagar.
- Banco em tempo real (websocket, SSE, Firestore).
- Novas rotas na API.

## 4. Regras de Negócio

| ID | Regra | Fonte |
| --- | --- | --- |
| RN-1 | Consulta sem resultado em cache devolve o protocolo na hora, com a mensagem de notificação; com cache, devolve os débitos na hora. | Pedido do usuário |
| RN-2 | Na consulta de débitos, demora de até 120 s não troca de provedor. O próximo só é usado se o atual responder com erro, estiver fora ou passar de 120 s. | Pedido e decisão do usuário |
| RN-3 | Busca sem resultado em 300 s termina em `ERRO`. | Decorre da RN-2 |
| RN-4 | A placa devolve os débitos na hora por 25 min. O protocolo devolve o resultado concluído a qualquer momento. Pagar continua limitado a 30 min depois da resposta do provedor. | Decisão do usuário e regra atual |
| RN-5 | Cada **busca** é notificada no máximo uma vez, só se o resultado final (sucesso ou falha) não foi entregue a ninguém em 10 s depois de ela terminar. | Pedido do usuário |
| RN-6 | Qualquer entrega do resultado conta, por protocolo ou por placa (inclusive do cache). | Decorre da RN-5 |
| RN-7 | Nesta entrega a notificação é apenas um registro no log. | Pedido do usuário |
| RN-8 | Enquanto a busca da placa está pendente, nova consulta da placa devolve o **mesmo protocolo**, sem chamar os provedores. Depois de concluída ou com erro, vale a regra atual (protocolo novo). | Decisão do usuário |
| RN-9 | Mensagem de busca nova: "Em breve você será notificado quando seus débitos estiverem prontos.". Nova consulta de busca pendente (placa ou protocolo): "Sua consulta já está em andamento. Em breve você será notificado.". | Pedido e decisão do usuário |

## 5. Requisitos Funcionais

| ID | Requisito | Regras | Repositório |
| --- | --- | --- | --- |
| RF-1 | `POST /api/v1/consultas` sem cache responde 202 `{protocolo, mensagem}` sem esperar o resultado. Busca nova cria o protocolo; busca pendente da placa devolve o já existente, com a mensagem de andamento. | RN-1, RN-8, RN-9 | debts-search-api |
| RF-2 | `GET /api/v1/consultas/{protocolo}` responde 202 `{protocolo, mensagem}` (mensagem de andamento) enquanto pendente, 200 quando concluída e 502 `PROVEDORES_INDISPONIVEIS` na falha. | RN-3, RN-4, RN-9 | debts-search-api |
| RF-3 | A tela de acompanhamento mostra a mensagem e o protocolo e consulta de 2 em 2 s até o resultado final. A mensagem recebida no `POST` não é trocada pela do polling. | RN-1, RN-9 | frontend-web |
| RF-4 | A tela inicial permite buscar pelo protocolo; formato inválido mostra "Protocolo inválido. Confira o código recebido na consulta.". | RN-4 | frontend-web |
| RF-5 | Nova consulta pela mesma placa em até 25 min responde 200 na hora. | RN-4 | debts-search-api |
| RF-6 | Provedor lento é esperado por até 120 s antes do fallback. | RN-2 | fetcher-orchestrator-api, fetch-strategies |
| RF-7 | Resultado não entregue gera o log `search_notification` com protocolo, placa mascarada, status e mensagem. | RN-5, RN-6, RN-7 | debts-search-api |
| RF-8 | Busca vencida que ninguém está acompanhando vira `ERRO` sem depender de leitura e também é notificada. | RN-3, RN-5 | debts-search-api |

## 6. Requisitos Não Funcionais

| ID | Categoria | Requisito |
| --- | --- | --- |
| RNF-1 | Desempenho | O `POST` não espera o provedor; a varredura de notificação usa índice e lote limitado (100). |
| RNF-2 | Resiliência | Fallback por erro e por circuit breaker continua igual. Timeouts coerentes: cliente HTTP (180 s) > chamada (120 s); prazo do workflow (150 s) > 120 s; prazo da busca (300 s) > pior caso de dois provedores lentos (cerca de 240 s). Timeout de conexão continua curto (5 s). |
| RNF-3 | Privacidade | Log de notificação sem dados pessoais: placa sempre mascarada. |
| RNF-4 | Manutenibilidade | Novo canal (e-mail, push) entra como nova classe, sem alterar o notificador. |
| RNF-5 | Concorrência | Com várias réplicas, cada busca é notificada uma vez (reserva atômica no banco); consultas simultâneas da mesma placa recebem o mesmo protocolo. |
| RNF-6 | Compatibilidade | A resposta só ganha o campo `mensagem`; gateway sem mudança de código; boleto mantém timeout de 3 s, retry e prazo de 30 s. |
| RNF-7 | Capacidade | Buscas lentas simultâneas não podem travar o worker em 10 mensagens. |

## 7. Dependências e Pré-requisitos

- **Ordem entre repositórios**: sem release da `vehicle-debts-common` e sem contrato de evento novo. Os repositórios são independentes na onda 1; a feature só fica completa com todos publicados.
- **Serviços externos e secrets**: nenhum.
- **Infraestrutura**: `RABBITMQ_PREFETCH_COUNT` no `fetch-strategies`. Sem filas novas.
- **Dados / migrações / backfill**: o projeto usa `create_all`, que não altera tabela existente, e a configuração em `app_config` só é semeada quando falta. No ambiente local é preciso recriar o banco (`docker compose -f local/docker-compose.yml down -v`). **Apaga os dados locais; é uma ação manual do usuário.**
- **Decisões de negócio pendentes**: itens "aberta" da seção 8 (valem as recomendações se o plano for aprovado sem ressalvas).

## 8. Decisões e Ambiguidades

| # | Categoria | Questão | Resolução recomendada | Status |
| --- | --- | --- | --- | --- |
| 1 | Negócio | Quanto esperar o Provedor A lento? | Até 120 s; depois, o B. | confirmada |
| 2 | Negócio | Por quanto tempo a placa responde na hora? | 25 min (cache). | confirmada |
| 3 | Negócio | O Provedor B também espera 120 s? | Sim, mesma regra para qualquer provedor da consulta. | aberta |
| 4 | UX | "Reload de 2 em 2 s" é recarregar a página? | Não: atualizar os dados a cada 2 s sem recarregar (o polling já existe). | aberta |
| 5 | Arquitetura | Como saber que o usuário saiu? | No servidor: resultado final não entregue em 10 s. Funciona com navegador fechado ou sem rede, sem depender de evento do frontend. | aberta |
| 6 | Arquitetura | Varredura periódica ou mensagem agendada no RabbitMQ? | Varredura: sem fila nova e também vence buscas que ninguém lê (RF-8), o que a mensagem agendada na conclusão não cobre. | aberta |
| 7 | Negócio | Notificar também quando a busca falha? | Sim, com a mensagem "Não foi possível consultar seus débitos. Tente novamente.". | aberta |
| 8 | Escopo | Coletar e-mail ou push agora? | Não, só log. | confirmada |
| 9 | Negócio | Protocolo com mais de 30 min mostra pagamento? | Mostra os débitos; o pagamento fica indisponível, como hoje. Tratar em outra entrega. | aberta |
| 10 | Resiliência | Retry na consulta de débitos | Erro transitório (503, rede) continua com 2 tentativas; **timeout não é repetido**, senão a espera dobra. | aberta |
| 11 | Contrato | O `task.pdf` mostra a resposta completa em uma chamada | Placa nova passa a exigir o `GET` por protocolo, como o pedido descreve. | confirmada |
| 12 | Negócio | Mesma placa pesquisada com a busca pendente | Mesmo protocolo. Substitui a regra atual de um protocolo por consulta só nesse caso. | confirmada |
| 13 | UX | Mensagem na segunda pesquisa | "Sua consulta já está em andamento. Em breve você será notificado." | confirmada |
| 14 | Limitação | Duas pessoas pesquisando a mesma placa compartilham o protocolo; se uma vê o resultado, a outra não é notificada | Aceito sem login. Rever ao coletar e-mail ou push (lista de inscritos por busca). | aberta |

## 9. Arquitetura e Fluxo

```mermaid
sequenceDiagram
    participant F as frontend-web
    participant G as api-gateway
    participant S as debts-search-api
    participant Q as RabbitMQ
    participant W as fetch-strategies
    participant P as Provedor A

    F->>G: POST /consultas {placa}
    G->>S: POST /consultas
    alt placa no cache (25 min)
        S-->>F: 200 débitos (entregue)
    else busca da placa pendente
        S-->>F: 202 mesmo protocolo, "já está em andamento"
    else busca nova
        S->>Q: debts.search.requested (outbox)
        S-->>F: 202 {protocolo, mensagem}
        Q->>W: busca
        W->>P: consulta (espera até 120 s)
        loop a cada 2 s, com a página aberta
            F->>S: GET /consultas/{protocolo} (via gateway)
            S-->>F: 202 {protocolo, mensagem}
        end
        P-->>W: débitos
        W->>Q: debts.search.completed
        Q->>S: conclui a busca e grava o cache
        alt página aberta
            F->>S: GET /consultas/{protocolo}
            S-->>F: 200 débitos (marca delivered_at)
        else usuário saiu
            S->>S: varredura após 10 s: log search_notification (marca notified_at)
        end
    end
```

Valores (padrões):

| Parâmetro | Antes | Depois | Dono |
| --- | --- | --- | --- |
| Long polling do `POST` | 5 s | removido | debts-search-api |
| Prazo da busca (`search.deadline_seconds`) | 30 s | 300 s | debts-search-api |
| TTL do cache (`cache.ttl_seconds`) | 600 s | 1500 s | debts-search-api |
| Tolerância da notificação (`notification.grace_seconds`) | — | 10 s | debts-search-api |
| Intervalo da varredura | — | 2 s (constante) | debts-search-api |
| Timeout do provedor, consulta | 3 s | 120 s | fetcher-orchestrator-api |
| Timeout do provedor, boleto | 3 s | 3 s | fetcher-orchestrator-api |
| Timeout de segurança do cliente HTTP | 5 s | 180 s (conexão 5 s) | fetch-strategies |
| Prazo do workflow, consulta / boleto | 30 s / 30 s | 150 s / 30 s | fetch-strategies |
| Prefetch do worker | 10 | 50 | infrastructure |

### Design de código

| Componente | Camada / Repositório | Responsabilidade | Padrão / Princípio | Justificativa | Referência existente |
| --- | --- | --- | --- | --- | --- |
| `NotificationChannel` + `LogNotificationChannel` | integração / debts-search-api | Entregar um aviso ao usuário | **Adapter** atrás de um `Protocol` | E-mail e push estão previstos (variação esperada) | `SearchCache` / `RedisSearchCache` em `app/cache.py` |
| `UndeliveredNotifier` | service / debts-search-api | Vencer buscas atrasadas e avisar os protocolos não entregues | **Facade** em tarefa periódica | Orquestra repositório, relógio, configuração e canal | `BreakerStateSynchronizer.run` do orquestrador |
| `DeliveryRecorder` | service / debts-search-api | Marcar a busca como entregue | sem padrão (classe simples) | Uma única implementação | `SearchReader` |
| `StartSearchFacade` | service / debts-search-api | Criar ou reaproveitar o protocolo e responder sem esperar | Facade existente, sem `LongPoller` | Remoção de código, sem abstração nova | `app/services/start_search.py` |
| `FetchWorkflow._is_retryable` | workflow / fetch-strategies | Dizer quais erros são repetidos | **Template Method** (novo passo variável) | A regra muda só na consulta; sem `if` por categoria | `DebtSearchWorkflow`, `guard_provider_call` |
| Timeout por categoria | domínio / fetcher-orchestrator-api | Política de execução por categoria | dados de configuração, sem padrão | Já é configurável por fetcher | `DEFAULT_FETCHER_CONFIGS` |
| `ProtocolForm` | componente / frontend-web | Validar e enviar o protocolo | sem padrão (componente) | Segue o formulário de placa | `features/consulta/PlateForm.tsx` |

Extensão: para e-mail ou push, criar `EmailNotificationChannel`/`PushNotificationChannel` e trocar a injeção em `app/container.py`; o notificador não muda.

## 10. Riscos

| Risco | Impacto | Mitigação |
| --- | --- | --- |
| Muitas buscas lentas ocupam o worker | Buscas novas esperam na fila | Prefetch 50; o circuit breaker tira o provedor que passa de 120 s |
| A responde erro transitório perto de 120 s e o retry demora outros 120 s | O prazo de 150 s passa e o B não é tentado; a busca vira `ERRO` | Aceito e documentado; caso raro |
| Worker reiniciado no meio de uma busca | A reentrega recomeça e pode passar de 300 s | Vira `ERRO` e o usuário tenta de novo |
| Aba em segundo plano há muito tempo tem o timer reduzido pelo navegador | Notificação mesmo com a aba aberta | Aceitável: o usuário não está olhando a tela |
| Esquecer de recriar o banco local | Serviço falha por coluna ausente e valores antigos continuam | README e relatório final avisam |
| Várias abas do mesmo IP consultando a cada 2 s | 429 no gateway (120/min; cada aba usa 30/min) | Aceito para a entrega |
| Protocolo compartilhado entre pessoas diferentes | Só uma "leitura" conta para a notificação | O protocolo não dá acesso a nada além do que a placa já dá; rever com login e contato |

## 11. TODOs

| ID | Título | Agente | Repositório | Depende de | Onda | Requisitos |
| --- | --- | --- | --- | --- | --- | --- |
| T-01 | Protocolo imediato e novos prazos | SoftwareEngineer | debts-search-api | — | 1 | RF-1, RF-2, RF-5, RN-1, RN-3, RN-4, RN-8, RN-9 |
| T-02 | Entrega e notificação | SoftwareEngineer | debts-search-api | T-01 | 2 | RF-7, RF-8, RN-5 a RN-7 |
| T-03 | Timeout de 120 s na consulta | SoftwareEngineer | fetcher-orchestrator-api | — | 1 | RF-6, RN-2 |
| T-04 | Esperar o provedor lento | SoftwareEngineer | fetch-strategies | — | 1 | RF-6, RN-2 |
| T-05 | Tela de espera e busca por protocolo | SoftwareEngineer | frontend-web | — | 1 | RF-3, RF-4 |
| T-06 | Prefetch e roteiros locais | SoftwareEngineer | infrastructure | T-02, T-03, T-04 | 3 | RNF-7 |
| T-07 | Documentação do gateway | SoftwareEngineer | api-gateway | T-01 | 2 | RNF-6 |
| T-08 | Documentação global | SoftwareEngineer | mcp | T-02 a T-05 | 3 | todos |

### T-01 — Protocolo imediato e novos prazos
- **Agente**: SoftwareEngineer
- **Repositório**: debts-search-api
- **Depende de**: —
- **Requisitos cobertos**: RF-1, RF-2, RF-5, RN-1, RN-3, RN-4, RN-8, RN-9, RNF-1, RNF-5, RNF-6
- **Arquivos**: modificar `app/services/start_search.py`, `app/repository.py`, `app/services/presenter.py`, `app/schemas.py`, `app/config.py`, `app/container.py`, `app/routes/consultas.py`, `app/services/search_view.py`, `README.md`, `AGENTS.md`, testes afetados · apagar `app/services/long_poll.py` e `tests/test_long_poll.py`
- **Descrição**:
  - `StartSearchFacade` deixa de esperar: depois do commit devolve a `SearchView` `PENDENTE` (protocolo, placa, sem débitos), sem reler o banco. Manter o evento `SearchAnswered` e o fluxo de cache.
  - Busca pendente já existente: devolver o **primeiro protocolo** dela (novo método no repositório, ordenado por `created_at`), sem criar outro. O cache e a busca nova continuam criando protocolo.
  - `ConsultaPendenteResponse` ganha `mensagem: str`. `SearchView` ganha `newly_started: bool = False`, verdadeiro só quando o `POST` criou a busca; o presenter usa a mensagem de busca nova nesse caso e a de andamento nos demais (`POST` repetido e `GET`). Textos na RN-9.
  - Atualizar no `AGENTS.md` a regra "um protocolo para cada consulta" (RN-8).
  - Remover a chave `search.long_poll_seconds` de `CONFIG_KEYS`. Novos padrões: `cache.ttl_seconds` = 1500 e `search.deadline_seconds` = 300.
  - Ajustar comentários que citam long polling.
- **Design**: Facade existente; apenas remove colaborador. Sem padrão novo.
- **Critérios de aceite**:
  - [ ] Placa sem cache: 202 imediato com `protocolo` e `mensagem`, e evento no outbox.
  - [ ] Segunda consulta da placa em andamento, inclusive simultânea: 202 com o mesmo protocolo e a mensagem de andamento, sem evento novo nem protocolo novo.
  - [ ] Placa em cache: 200 como hoje.
  - [ ] Nenhuma referência a long polling no código ou nas docs do repositório.
  - [ ] Código segue `code.instructions.md`, `quality.instructions.md` e o design definido (`design-patterns.instructions.md`).
- **Validação**: `.venv/bin/ruff check . && .venv/bin/ruff format --check . && .venv/bin/pytest --cov=app --cov-branch --cov-report=term-missing`

### T-02 — Controle de entrega e notificação
- **Agente**: SoftwareEngineer
- **Repositório**: debts-search-api
- **Depende de**: T-01
- **Requisitos cobertos**: RF-7, RF-8, RN-3, RN-5, RN-6, RN-7, RNF-1, RNF-3, RNF-4, RNF-5
- **Arquivos**: criar `app/notifications/__init__.py`, `app/notifications/channel.py`, `app/services/delivery.py`, `app/services/notify_undelivered.py` · modificar `app/models.py`, `app/repository.py`, `app/services/start_search.py`, `app/services/follow_search.py`, `app/services/expiry.py` (docstring), `app/config.py`, `app/container.py`, `app/main.py`, `README.md`, `AGENTS.md`, testes afetados
- **Descrição**:
  - `SearchRecord` ganha `delivered_at` e `notified_at` (`DateTime(timezone=True)`, nulos) e um índice parcial em `completed_at` para `delivered_at IS NULL AND notified_at IS NULL` (PostgreSQL e SQLite).
  - Entrega: resposta do cache marca a busca como entregue; no `FollowSearchFacade`, view final (`CONCLUIDA` ou `ERRO`) marca a busca do protocolo com `UPDATE` condicional. A rota interna (`DeliverSearchFacade`, usada pela payments-api) **não** marca.
  - Canal: `SearchNotification(protocol_id, plate, status)`, com o primeiro protocolo da busca; `NotificationChannel.send` (async); `LogNotificationChannel` registra `search_notification` com `protocol_id`, placa mascarada, `status`, `channel="log"` e a mensagem (sucesso: "Seus débitos estão prontos."; falha: "Não foi possível consultar seus débitos. Tente novamente.").
  - `UndeliveredNotifier.run_once()`: (1) vence buscas `PENDENTE` além do prazo com `expire_if_overdue` e anuncia; (2) lista até 100 buscas sem entrega nem aviso que terminaram há pelo menos `notification.grace_seconds` (padrão 10); (3) para cada um, reserva com `UPDATE ... SET notified_at WHERE notified_at IS NULL AND delivered_at IS NULL`, faz commit e envia; se o envio falhar, libera a reserva e registra o erro.
  - `run(stop_event)` a cada 2 s; erro de banco é registrado e o laço continua. Iniciar e parar no `lifespan`, como o `outbox_publisher`.
- **Design**: Adapter (`NotificationChannel`) porque e-mail e push estão previstos; Facade no notificador; repositório continua sem commit. Referências: `app/cache.py` e `fetcher-orchestrator-api/app/breaker_sync.py`.
- **Critérios de aceite**:
  - [ ] Resultado lido pelo cliente dentro de 10 s não gera aviso.
  - [ ] Resultado não lido gera exatamente um aviso, mesmo com duas execuções concorrentes.
  - [ ] Busca vencida sem leitor vira `ERRO` e é notificada.
  - [ ] Busca cujo resultado foi entregue pelo cache não é notificada.
  - [ ] Log sem placa completa.
  - [ ] Código segue `code.instructions.md`, `quality.instructions.md` e o design definido (`design-patterns.instructions.md`).
- **Validação**: igual à de T-01.

### T-03 — Timeout de 120 s na consulta de débitos
- **Agente**: SoftwareEngineer
- **Repositório**: fetcher-orchestrator-api
- **Depende de**: —
- **Requisitos cobertos**: RF-6, RN-2, RNF-6
- **Arquivos**: modificar `app/domain/fetcher_config.py`, `README.md`, `AGENTS.md`, testes afetados
- **Descrição**: timeout padrão por categoria: `debt-search` = 120000 ms (A e B) e `bills` = 3000 ms. Retry, prioridade, peso e rate limit não mudam. Documentar que a configuração já gravada no banco não é sobrescrita.
- **Design**: constantes por categoria usadas em `_default_config`; sem padrão (dado de configuração).
- **Critérios de aceite**:
  - [ ] Seleção de `debt-search` devolve `timeout_ms` 120000 e de `bills`, 3000.
  - [ ] Código segue `code.instructions.md`, `quality.instructions.md` e o design definido (`design-patterns.instructions.md`).
- **Validação**: `.venv/bin/ruff check . && .venv/bin/ruff format --check . && .venv/bin/pytest --cov=app --cov-branch --cov-report=term-missing`

### T-04 — Esperar o provedor lento
- **Agente**: SoftwareEngineer
- **Repositório**: fetch-strategies
- **Depende de**: —
- **Requisitos cobertos**: RF-6, RN-2, RNF-2, RNF-6
- **Arquivos**: modificar `worker.py`, `core/resilience/stack.py`, `core/workflow/fetch_workflow.py`, `core/workflow/debt_search.py`, `README.md`, `AGENTS.md`, testes afetados
- **Descrição**:
  - Cliente HTTP dos provedores com `timeout=httpx.Timeout(180.0, connect=5.0)` (só rede de segurança; o limite real é o `timeout_ms` do orquestrador). O cliente do orquestrador não muda.
  - `guard_provider_call` recebe `retry_on`. `FetchWorkflow` ganha o passo `_is_retryable` (padrão `is_retryable_fetch_error`); `DebtSearchWorkflow` sobrescreve para não repetir erro classificado como `TIMEOUT` (`classify_error`).
  - Prazo da consulta: `DEBT_SEARCH_DEADLINE_SECONDS = 150.0`, injetado em `build_worker`; boleto mantém 30 s.
- **Design**: Template Method (passo variável) em vez de `if` por categoria; reutiliza o Decorator de resiliência existente.
- **Critérios de aceite**:
  - [ ] Consulta: timeout faz 1 tentativa e passa ao próximo fetcher, mesmo depois de 120 s; 503 ainda é repetido.
  - [ ] Boleto: comportamento inalterado.
  - [ ] Provedor que demora mais de 5 s e menos que `timeout_ms` tem sucesso.
  - [ ] Código segue `code.instructions.md`, `quality.instructions.md` e o design definido (`design-patterns.instructions.md`).
- **Validação**: `.venv/bin/ruff check . && .venv/bin/ruff format --check . && .venv/bin/pytest --cov=core --cov=providers --cov=worker --cov-branch --cov-report=term-missing`

### T-05 — Tela de espera e busca por protocolo
- **Agente**: SoftwareEngineer
- **Repositório**: frontend-web
- **Depende de**: —
- **Requisitos cobertos**: RF-3, RF-4, RN-1, RN-4, RN-9
- **Arquivos**: criar `src/features/consulta/ProtocolForm.tsx` (e o validador ao lado) · modificar `src/api/types.ts`, `src/features/consulta/useConsultaTracking.ts`, `src/features/consulta/consultaLocationState.ts`, `src/features/consulta/usePlateSubmission.ts`, `src/features/consulta/ConsultaLoading.tsx`, `src/pages/ConsultaPage.tsx`, `src/pages/HomePage.tsx`, `src/features/consulta/consulta.css`, `cypress/support/fixtures`, `AGENTS.md`, `README.md`
- **Descrição**:
  - `ConsultaPendente` = `{ protocolo, mensagem }`; `useConsultaTracking` expõe `mensagem`.
  - `usePlateSubmission` leva a `mensagem` do 202 no estado da navegação. A tela usa essa mensagem e, sem ela (busca por protocolo ou link direto), a do `GET`. Nenhum texto da RN-9 é fixado no frontend.
  - Enquanto pendente, mostrar a `mensagem` da API, o protocolo (`data-testid="consulta-protocolo-pendente"`) e "Você pode sair desta página e consultar depois pela placa ou pelo protocolo.". Antes da primeira resposta, manter o texto atual de carregamento.
  - Manter o polling de 2 s (`usePolling`), sem recarregar a página.
  - Tela inicial: formulário "Já tem um protocolo?" que valida o formato UUID e navega para `paths.consulta(protocolo)`. Erro: "Protocolo inválido. Confira o código recebido na consulta.". `data-testid`: `protocol-form`, `protocol-input`, `protocol-error`, `protocol-submit`.
  - Protocolo desconhecido continua mostrando a mensagem 404 atual.
- **Design**: componente de formulário no mesmo formato do `PlateForm`; estado do polling continua no hook. Sem padrão novo.
- **Critérios de aceite**:
  - [ ] Tela pendente mostra mensagem e protocolo, acessível (`role="status"`).
  - [ ] Busca por protocolo válido abre o resultado.
  - [ ] Funciona em viewport de celular sem rolagem horizontal.
  - [ ] Código segue `code.instructions.md`, `quality.instructions.md` e o design definido (`design-patterns.instructions.md`).
- **Validação**: `npm run lint && npm run build && npm run test:e2e`

### T-06 — Prefetch e roteiros locais
- **Agente**: SoftwareEngineer
- **Repositório**: infrastructure
- **Depende de**: T-02, T-03, T-04
- **Requisitos cobertos**: RNF-7, RN-2
- **Arquivos**: modificar `local/docker-compose.yml`, `local/.env.example`, `README.md`, `AGENTS.md` (se citar os valores)
- **Descrição**:
  - `RABBITMQ_PREFETCH_COUNT: 50` só no `fetch-strategies`.
  - Ajustar comentários dos `MOCK_*_DELAY_MS` (o atraso precisa passar de 120 s para causar timeout).
  - README: atualizar o cenário "Provedor A lento" (30 s: resultado vem do A), incluir fallback por timeout (atraso de 150 s), notificação (`docker compose -f local/docker-compose.yml logs debts-search-api | grep search_notification`), busca por protocolo, cache de 25 min e o aviso de `down -v`.
  - **O `README.md` tem alterações não commitadas do usuário: editar por cima, sem descartá-las.**
- **Design**: sem padrão (configuração e documentação).
- **Critérios de aceite**:
  - [ ] `docker compose config` válido.
  - [ ] Roteiros descrevem o comportamento novo e preservam o texto do usuário.
- **Validação**: `docker compose -f local/docker-compose.yml --env-file local/.env.example config -q`

### T-07 — Documentação do gateway
- **Agente**: SoftwareEngineer
- **Repositório**: api-gateway
- **Depende de**: T-01
- **Requisitos cobertos**: RNF-6
- **Arquivos**: modificar `AGENTS.md`, `app/proxy.py` (só a docstring), `README.md` (se houver exemplo do 202)
- **Descrição**: remover as menções ao long polling e registrar que o 202 traz `protocolo` e `mensagem`, repassados sem mudança. Timeout de 10 s permanece.
- **Design**: sem padrão (documentação).
- **Critérios de aceite**:
  - [ ] Nenhuma menção a long polling; nenhum comportamento alterado.
- **Validação**: `.venv/bin/ruff check . && .venv/bin/ruff format --check . && .venv/bin/pytest`

### T-08 — Documentação global
- **Agente**: SoftwareEngineer
- **Repositório**: mcp
- **Depende de**: T-02, T-03, T-04, T-05
- **Requisitos cobertos**: todos
- **Arquivos**: modificar `AGENTS.md`, `README.md`
- **Descrição**: atualizar o fluxo da consulta, o contrato do 202, o reuso do protocolo na busca pendente (RN-8), a tabela de valores padrão, a troca de provedor, a notificação (log; e-mail e push como melhoria futura), a busca por protocolo e o roteiro "Veja o fallback". Seguir `documentation.instructions.md`.
- **Design**: sem padrão (documentação).
- **Critérios de aceite**:
  - [ ] Valores iguais aos da seção 9; sem menção ao long polling como comportamento atual.
- **Validação**: revisão dos links e dos diagramas Mermaid.

## 12. Plano de Execução

| Onda | TODOs | Paralelizável | Observação |
| --- | --- | --- | --- |
| 1 | T-01, T-03, T-04, T-05 | sim | repositórios diferentes |
| 2 | T-02, T-07 | sim | T-02 edita arquivos do T-01 |
| 3 | T-06, T-08 | sim | documentação e ambiente |

Os testes dos backends usam SQLite em arquivo temporário (um por teste); não há banco compartilhado, então não é preciso fila de testes.

## 13. Validação

- **Lint / build**: comandos de cada TODO.
- **Revisão de código**: `FEAT-001_consulta-assincrona-notificacao.review.plan.md` (skill `code-review-planner`).
- **Testes backend**: `FEAT-001_consulta-assincrona-notificacao.test.plan.md` (skill `test-planner`).
- **Testes E2E**: `FEAT-001_consulta-assincrona-notificacao.e2e.plan.md` (skill `e2e-test-planner`).
- **QA local**: `FEAT-001_consulta-assincrona-notificacao.qa.plan.md` (skill `qa-planner`), com atraso de 30 s no Provedor A, saída da página, nova consulta por placa e por protocolo, e fallback por erro e por timeout.
- **Pós-deploy**: logs `search_notification`, `search_answered` e falhas de fetcher.

## 14. Definition of Done

- [x] Todos os TODOs concluídos.
- [x] Planos de revisão, testes, E2E e QA concluídos, sem pendências.
- [x] Todos os RN/RF/RNF atendidos (rastreabilidade completa).
- [x] Testes novos e existentes passando, sem regressões; lint sem erros.
- [x] Código segue as boas práticas (`code.instructions.md`), a programação defensiva e SOLID (`quality.instructions.md`) e o design da seção 9 (`design-patterns.instructions.md`), sem anti-padrões.
- [x] Sem i18n no projeto (textos em PT-BR).
- [ ] Banco local recriado para as colunas e os padrões novos (ação manual, apaga os dados locais; o QA usou um banco novo e separado).
- [x] Documentação atualizada (`AGENTS.md`, README).
- [x] Os critérios de sucesso da seção 1 verificados no ambiente local.

## 15. Rastreabilidade

| Requisito | TODOs |
| --- | --- |
| RN-1 | T-01, T-05 |
| RN-2 | T-03, T-04, T-06 |
| RN-3 | T-01, T-02 |
| RN-4 | T-01, T-05 |
| RN-5 | T-02 |
| RN-6 | T-02 |
| RN-7 | T-02 |
| RN-8 | T-01, T-08 |
| RN-9 | T-01, T-05 |
| RF-1 | T-01 |
| RF-2 | T-01 |
| RF-3 | T-05 |
| RF-4 | T-05 |
| RF-5 | T-01 |
| RF-6 | T-03, T-04 |
| RF-7 | T-02 |
| RF-8 | T-02 |
| RNF-1 | T-01, T-02 |
| RNF-2 | T-04 |
| RNF-3 | T-02 |
| RNF-4 | T-02 |
| RNF-5 | T-02 |
| RNF-6 | T-01, T-03, T-04, T-07 |
| RNF-7 | T-06 |
