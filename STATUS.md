# STATUS DO PROJETO - DOMINO'S PIZZA (CAFÉ COM PWR)

## 📌 Último Status / Onde Parou
- **Data/Hora**: 2026-12-12 10:52
- **O que foi feito**:
  - Refinada a lógica do botão **Copiar WhatsApp** (Franquias e Lojas Próprias) para diferenciar automaticamente os dois cenários:
    - Quando **há lojas fora das regras**: mantém o alerta de atenção e plano de ação de recuperação.
    - Quando **todas as lojas estão dentro das regras** (`ADT <= 31m` e `Exceptions < 10%`): envia mensagem de **parabéns e manutenção dos tempos**, removendo o texto contraditório de cobrança.
  - Adicionado também o nome do **Franqueado** no cabeçalho da mensagem quando o filtro de franqueado é utilizado.
  - Arquivos sincronizados para `novo projeto/` e cache-busting renovado via `atualizar_painel.py`.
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
