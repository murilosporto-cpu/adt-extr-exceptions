# STATUS DO PROJETO - DOMINO'S PIZZA (CAFÉ COM PWR)

## 📌 Último Status / Onde Parou
- **Data/Hora**: 2026-12-13 07:03
- **O que foi feito**:
  - Ajustados os nomes de franqueados em `franquias/stores_mapping.json`:
    - `19700` (Anápolis): `Lincoln` → `Mirella`
    - `19730` (Cuiabá) e `19752` (Porto Velho): unificados como `Cinara e Valdir`
    - `19896` (Sorriso Centro): `Daniel CO` → `Daniel Carvalho` (alinhado com `19973` Nova Mutum)
  - Atualizado `atualizar_painel.py` para consolidar **Dezembro (`dez`)** automaticamente na aba Mensal (junto com `set`, `out`, `nov`).
  - Painéis recalculados (117 dias consolidados até `2026-12-11`), cache-busting renovado e arquivos sincronizados para `novo projeto/`.
- **Estado atual do código**:
  - Base de dados 100% atualizada e reconciliada até 2026-12-11.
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
