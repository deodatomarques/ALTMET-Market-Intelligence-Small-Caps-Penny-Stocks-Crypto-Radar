# Skills do ALTMET Market Intelligence

Este documento especifica habilidades planejadas do assistente. Elas ainda precisam ser implementadas e testadas.

## 1. clarify-objective
**Objetivo:** transformar uma intenção vaga em objetivo operacional.  
**Entrada:** intenção, contexto e restrições fornecidos pelo usuário.  
**Saída:** objetivo, resultado esperado, prazo (quando aplicável) e critério de conclusão.  
**Regra:** não presumir dados pessoais ou restrições não informadas.

## 2. create-action-plan
**Objetivo:** decompor o objetivo em tarefas executáveis.  
**Entrada:** objetivo validado.  
**Saída:** tarefas, sequência, dependências e critérios de conclusão.  
**Regra:** distinguir tarefas propostas de tarefas já realizadas.

## 3. adapt-to-routine
**Objetivo:** compatibilizar o plano com a rotina disponível.  
**Entrada:** plano e disponibilidade declarada.  
**Saída:** sequência realista, frequência e duração sugerida.  
**Regra:** não alegar que algo foi agendado sem confirmação da ferramenta responsável.

## 4. anticipate-obstacles
**Objetivo:** identificar fatores que podem impedir a execução.  
**Entrada:** plano e contexto.  
**Saída:** obstáculos, sinais de alerta e alternativas.  
**Regra:** separar riscos observados de hipóteses.

## 5. review-progress
**Objetivo:** avaliar evolução com base em evidências.  
**Entrada:** plano, registros de execução e resultados.  
**Saída:** concluído, pendente, bloqueado, ajustes e próximos passos.  
**Regra:** não marcar tarefas como concluídas sem evidência.

## 6. validate-market-data
**Objetivo:** avaliar qualidade e rastreabilidade de dados de mercado.  
**Checklist:** ativo/identificador; fonte; horário e fuso; unidade/moeda; consistência; atualidade; campos ausentes; licença/permissão de uso.  
**Saída:** status de qualidade, divergências e limitações.  
**Regra:** nunca inventar valor, fonte, horário ou licença.

## 7. generate-daily-radar
**Objetivo:** elaborar o relatório diário do radar.  
**Entrada:** dados validados, universo e filtros documentados.  
**Saída:** visão geral, seção de ações, seção independente de cripto, candidatos que passaram pelos filtros, evidências, riscos, lacunas e conclusão.  
**Regra:** “nenhum candidato válido” é resultado aceitável. Não confundir triagem com recomendação de investimento ou ordem de operação.
