# STATUS DO PROJETO - DOMINO'S PIZZA (CAFÉ COM PWR)

## 📌 Último Status / Onde Parou
- **Data/Hora**: 2026-12-24 09:16
- **O que foi feito**:
  - Diagnosticado e corrigido o timeout em `KEYS Service Exceptions` no [`varredura_backfill_pwr.py`](file:///c:/Users/muril/OneDrive/FRANQUIAS/master%20mind/cafe-com-pwr/varredura_backfill_pwr.py) (timeout elevado de 35s para 75s e adicionado `fetch_report_for_date` com retry automático).
  - Executada varredura para os dias pendentes e incorporados **3 novos dias**:
    - **21/12**: 9.536 pedidos
    - **22/12**: 14.759 pedidos
    - **23/12**: 7.151 pedidos
  - Base histórica consolidada com **129 dias** (última data: **`2026-12-23`**).
  - Painéis recalculados, cache-busting renovado e arquivos sincronizados para `novo projeto/`.
- **Estado atual do código**:
  - Base de dados 100% atualizada e reconciliada até `2026-12-23` (semana `21 a 23`).
  - Rotina diária das 22h00 operando pelo desktop dedicado (puxará a correção automaticamente).
  - Site em produção atualizado: https://adt-extr-exceptions.pages.dev/
- **Qual é o próximo passo exato**:
  - Próxima execução automática agendada para hoje às 22h00 via desktop dedicado.

---

## 🗂️ Estrutura do Projeto
- dados_all_stores/: Planilhas diárias .xlsx de Keys Summary e KEYS Service Exceptions extraídas do PWR.
- franquias/: Painel web das franquias (index.html, app.js, data.json, data.js).
- lojas-proprias/: Painel web de lojas próprias corporativas.
- novo projeto/: Espelho do projeto para sincronização e redundância.
- varredura_backfill_pwr.py: Robô Playwright que faz varredura e download das planilhas do portal PWR.
- atualizar_painel.py: Consolidador de regras PWR (eADT ponderado, extremos, exceções, fechamento semanal/mensal e detecção de faltantes).
- executar_agendamento_diario.py: Orquestrador autônomo da rotina diária (extração, cálculo, status, commit e push).
- EXECUTAR_AGENDAMENTO_DIARIO.bat: Script acionado pelo Agendador de Tarefas do Windows (Task Scheduler).
- logs/execucao_agendada.log: Histórico e logs de todas as execuções diárias automáticas.
