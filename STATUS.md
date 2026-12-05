# STATUS DO PROJETO - DOMINO'S PIZZA (CAFÉ COM PWR)

## 📌 Último Status / Onde Parou
- **Data/Hora**: 2026-12-05 15:01
- **O que foi feito**:
  - Desabilitada a tarefa agendada `Dominos_PWR_Varredura_Diaria` no notebook (`MURILOPORTO`) para evitar conflitos de Git/OneDrive com o novo desktop dedicado.
  - Última varredura registrada: base histórica consolidada com **109 dias** (até `2026-12-03`).
- **Estado atual do código**:
  - Base de dados 100% atualizada e reconciliada até 2026-12-03.
  - Agendamento local no notebook (`MURILOPORTO`) **Desativado**; execução automática às 22h00 transferida para o computador desktop dedicado.
  - Site em produção atualizado: https://adt-extr-exceptions.pages.dev/
- **Qual é o próximo passo exato**:
  - Acompanhar a execução automática diária pelo novo desktop dedicado às 22h00.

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
