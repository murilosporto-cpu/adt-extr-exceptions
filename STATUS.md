# STATUS DO PROJETO - DOMINO'S PIZZA (CAFÉ COM PWR)

## 📌 Último Status / Onde Parou
- **Data/Hora**: 2026-12-12 18:55
- **O que foi feito**:
  - Atualizada a carteira de lojas por consultor de Franquias a partir de `franquias/lojas por consultor dez 26.xlsx`:
    - **51 lojas** atualizadas com nova alocação de consultor/status (`FERNANDO NETO` redistribuído para `MARÍLIA`, ajustes entre `MARÍLIA`, `MUNIZ`, `ALAN`, `LEANDRO`, `MURILO`, `ERICK APARECIDO` e `PRISCILA`).
    - **5 novas lojas ativas** adicionadas (`19971`, `19975`, `19976`, `19980`, `19937`), totalizando **201 lojas** em `franquias/stores_mapping.json`.
  - Painéis recalculados via `atualizar_painel.py` e sincronizados com `novo projeto/`.
- **Estado atual do código**:
  - Base de dados 100% atualizada e reconciliada até `2026-12-10` (116 dias).
  - Botão **Copiar WhatsApp** e cards críticos (Acumulado + Semana Atual) operacionais em Franquias e Lojas Próprias.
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
