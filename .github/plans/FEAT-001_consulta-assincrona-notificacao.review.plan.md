---
name: FEAT-001 — Revisão de código
overview: Revisão da feature (6 repositórios). 0 achados de segurança; 2 de qualidade (1 Medium, 1 Low).
status: done
todos:
  - id: R-01
    content: Loop do notificador não pode morrer com erro fora do SQLAlchemy
    agent: SoftwareEngineer
    repo: debts-search-api
    category: Qualidade
    severity: Medium
    depends_on: []
    status: done
  - id: R-02
    content: Reserva de teste (half-open) deve durar pelo menos o timeout do fetcher
    agent: SoftwareEngineer
    repo: fetcher-orchestrator-api
    category: Qualidade
    severity: Low
    depends_on: []
    status: done
---

# Revisão de Código — FEAT-001 Consulta assíncrona com notificação

## 1. Escopo revisado
Modo feature. Alterações não commitadas de `debts-search-api`, `fetch-strategies`, `fetcher-orchestrator-api`,
`frontend-web`, `infrastructure` e `api-gateway`, comparadas com o
[plano de desenvolvimento](FEAT-001_consulta-assincrona-notificacao.plan.md).

## 2. Resumo
| Categoria | Critical | High | Medium | Low |
| --- | --- | --- | --- | --- |
| Segurança | 0 | 0 | 0 | 0 |
| Qualidade | 0 | 0 | 1 | 1 |

Segurança conferida: placa mascarada no log de notificação, protocolo UUID4 validado no frontend e na API,
texto renderizado pelo React (sem HTML cru), rotas internas fora do gateway, sem segredos novos.

## 3. TODOs
### R-01 — Loop do notificador não pode morrer com erro fora do SQLAlchemy
- **Agente** / **Repositório** / **Categoria** / **Severidade**: SoftwareEngineer / debts-search-api / Qualidade / Medium
- **Local**: `app/services/notify_undelivered.py` (`_run_once_safely`)
- **Problema e impacto**: só `SQLAlchemyError` é capturado. Com o banco fora, o asyncpg lança
  `ConnectionRefusedError` (verificado), que não é `SQLAlchemyError`. A tarefa de fundo morre em silêncio:
  param as notificações e a expiração de buscas até reiniciar o serviço, e o desligamento relança o erro
  antes de fechar Redis e banco.
- **Correção sugerida**: o laço supervisor captura `Exception`, registra o erro e tenta na próxima varredura,
  como o `run_periodically` da biblioteca comum usado pelo outbox. `CancelledError` continua propagando.
- **Critérios de aceite**:
  - [ ] Uma varredura que lança `OSError` não encerra o laço; a seguinte roda.
  - [ ] Teste que falha sem a correção.
- **Validação**: `.venv/bin/ruff check . && .venv/bin/ruff format --check . && .venv/bin/pytest --cov=app --cov-branch`

### R-02 — Reserva de teste (half-open) deve durar pelo menos o timeout do fetcher
- **Agente** / **Repositório** / **Categoria** / **Severidade**: SoftwareEngineer / fetcher-orchestrator-api / Qualidade / Low
- **Local**: `app/selection/breaker_board.py` (`reserve_probe`), `app/selection/ports.py`, `app/selection/service.py`
- **Problema e impacto**: a reserva expira após `open_duration_seconds` (30 s), prazo que significa "o
  resultado nunca veio". Com timeout de 120 s, o resultado ainda pode estar a caminho, e o provedor que está
  se recuperando recebe um novo teste a cada 30 s.
- **Correção sugerida**: a reserva dura o maior valor entre `open_duration_seconds` e o timeout do fetcher
  escolhido.
- **Critérios de aceite**:
  - [ ] Com timeout maior que `open_duration_seconds`, o fetcher half-open segue bloqueado até o timeout.
  - [ ] Com timeout menor, o comportamento não muda.
- **Validação**: `.venv/bin/ruff check . && .venv/bin/ruff format --check . && .venv/bin/pytest --cov=app --cov-branch`

## 4. Plano de execução
| Onda | TODOs | Observação |
| --- | --- | --- |
| 1 | R-01, R-02 | repositórios diferentes, em paralelo (testes em SQLite, sem fila de banco) |

## 5. Ações manuais
Nenhuma específica da revisão.

## 6. Observações (sem TODO)
- Um erro passageiro no `GET` para o reload automático e mostra "Tentar novamente" (comportamento anterior do
  `usePolling`). Com buscas mais longas isso fica mais visível; repetir sozinho é uma decisão de produto.
- Ao criar um canal de e-mail ou push, tratar o cancelamento durante o envio para não perder a reserva da
  notificação (com o canal de log isso não acontece).
