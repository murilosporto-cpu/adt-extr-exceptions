# STATUS DO PROJETO - DOMINO'S PIZZA (CAFÉ COM PWR)

## 📌 Último Status / Onde Parou
- **Data/Hora**: 2026-12-17 07:22
- **O que foi feito**:
  - Corrigidos os franqueados em `franquias/stores_mapping.json`:
    - `19730` (DOMINOS CUIABA) e `19794` (DOMINOS CUIABA GOIABEIRAS): unificados em **`Cinara e Jorge`**.
    - `19752` (DOMINOS PORTO VELHO): restaurado para **`Valdir`**.
  - Painéis recalculados (121 dias consolidados até `2026-12-15`), cache-busting renovado e arquivos sincronizados para `novo projeto/`.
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
