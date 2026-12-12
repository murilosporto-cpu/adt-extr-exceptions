# STATUS DO PROJETO - DOMINO'S PIZZA (CAFÉ COM PWR)

## 📌 Último Status / Onde Parou
- **Data/Hora**: 2026-12-12 09:35
- **O que foi feito**:
  - Adicionada a coluna da **semana atual** (`Sem. XX a XX`) nos cards críticos da aba Semanal (**Média ADT**, **Extremes %** e **Service Exceptions %**) em Franquias e Lojas Próprias (`app.js` e `styles.css`), mantendo exatamente o mesmo filtro de lojas críticas do acumulado (`ADT > 40 min`, `Extremes > 20%`, `Exceptions > 50%`).
  - Arquivos sincronizados para `novo projeto/` e cache-busting renovado via `atualizar_painel.py`.
  - Base histórica consolidada com **116 dias** (última data: `2026-12-10`).
- **Estado atual do código**:
  - Base de dados 100% atualizada e reconciliada até `2026-12-10`.
  - Cards críticos exibindo Acumulado + Semana Atual lado a lado.
  - Agendamento local no notebook (`MURILOPORTO`) **Desativado**; execução automática às 22h00 operando pelo desktop dedicado.
  - Site em produção: https://adt-extr-exceptions.pages.dev/
- **Qual é o próximo passo exato**:
  - Acompanhar a próxima execução automática pelo desktop às 22h00.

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
