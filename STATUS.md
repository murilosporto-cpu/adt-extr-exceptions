# STATUS DO PROJETO - DOMINO'S PIZZA (CAFÉ COM PWR)

## 📌 Último Status / Onde Parou
- **Data/Hora**: 2026-12-17 08:44
- **O que foi feito**:
  - Aplicada regra de cores condicional na coluna da **semana atual** dentro dos cards críticos da aba Semanal (**Média ADT**, **Extremes %** e **Service Exceptions %**):
    - **Verde**: semana atual melhor que o acumulado **e** abaixo do limite do card (`< 40m` ADT, `< 20%` Extremes, `< 50%` Exceptions).
    - **Amarelo**: semana atual melhor que o acumulado, porém **ainda >= limite** do card.
    - **Vermelho**: semana atual pior ou igual ao acumulado.
  - Corrigido seletor CSS descendente em `.kpi-critical-item` para filho direto (`> span:last-child:not(.kpi-critical-vals)`).
  - Arquivos sincronizados para `novo projeto/` e cache-busting renovado via `atualizar_painel.py`.
- **Estado atual do código**:
  - Base de dados 100% atualizada e reconciliada até 2026-12-15.
  - Rotina diária das 22h00 ativa e operando de forma autônoma.
  - Site em produção atualizado: https://adt-extr-exceptions.pages.dev/
- **Qual é o próximo passo exato**:
  - Próxima execução automática agendada para amanhã às 22h00 via Agendador de Tarefas do Windows (Tarefa: `Dominos_PWR_Varredura_Diaria`).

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
