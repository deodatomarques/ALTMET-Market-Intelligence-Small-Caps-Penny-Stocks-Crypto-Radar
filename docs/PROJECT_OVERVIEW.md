# Visão do projeto — ALTMET Market Intelligence

## 1. Problema e proposta

O projeto busca estruturar um assistente capaz de transformar dados dispersos sobre ativos financeiros em um processo organizado de monitoramento, validação e produção de relatórios. A prioridade é o universo de Small Caps e Penny Stocks brasileiras. Criptoativos compõem um módulo secundário e separado.

O sistema não deve simplesmente listar ativos com maior alta. Deve explicar quais critérios foram aplicados, quais evidências sustentam cada observação e quais limitações impedem uma conclusão.

## 2. Usuários e uso pretendido

O protótipo é destinado a apoiar pesquisa e acompanhamento de mercado. A demonstração pública será acadêmica e não conterá carteira, posições, dados de conta, credenciais ou estratégia proprietária do responsável.

## 3. Fluxo de trabalho

1. Definir universo monitorado e identificadores dos ativos.
2. Consultar fontes autorizadas.
3. Registrar data/hora, unidade, origem e cobertura.
4. Validar consistência, atualidade e campos ausentes.
5. Calcular métricas com fórmulas documentadas.
6. Aplicar filtros predefinidos.
7. Verificar notícias e eventos em fontes rastreáveis.
8. Gerar relatório com evidências, riscos e limitações.
9. Armazenar o resultado para avaliação posterior.

## 4. Separação entre fato e análise

Todo campo e conclusão deve ser identificável como:
- observado na fonte;
- calculado pelo sistema;
- estimado;
- ausente ou não verificável;
- desatualizado.

Uma estimativa nunca deve ser apresentada como cotação observada. Um dado ausente não deve ser preenchido com um palpite silencioso.

## 5. Skills reutilizáveis

### Skill 1 — Clarificar objetivo
Transformar uma intenção vaga em objetivo específico, com contexto, resultado esperado e critério de conclusão.

### Skill 2 — Planejar ações
Dividir o objetivo em tarefas menores, ordenadas por dependência, prioridade e esforço.

### Skill 3 — Adaptar à rotina
Organizar tarefas em uma rotina realista, com frequência e duração compatíveis com a disponibilidade informada.

### Skill 4 — Antecipar obstáculos
Identificar riscos de execução, dependências e alternativas práticas.

### Skill 5 — Revisar progresso
Comparar o planejado com o realizado, registrar evidências e ajustar próximos passos.

### Skill 6 — Validar dados de mercado
Conferir fonte, horário, unidade, identificador do ativo, consistência, atualidade e permissão de uso. Sinalizar divergências e não preencher lacunas com dados inventados.

### Skill 7 — Produzir relatório diário
Gerar relatório separado por classe de ativo, com metodologia, evidências, critérios, riscos, dados ausentes e conclusão proporcional à qualidade da informação.

## 6. Regras de segurança e qualidade

- Não solicitar, armazenar ou publicar senhas, tokens ou chaves.
- Não expor carteira pessoal ou histórico privado de operações.
- Não executar ordens.
- Não prometer rentabilidade.
- Não tratar preço nominal baixo como critério suficiente.
- Não recomendar um ativo sem demonstrar dados e critérios.
- Respeitar licenças e termos das fontes.
- Não utilizar dados futuros em testes retrospectivos.
- Preferir declarar “dados insuficientes” a produzir conclusão enganosa.

## 7. Critérios de aceitação do protótipo

O protótipo será considerado demonstrável quando:
- apresentar o universo de ativos e sua origem;
- registrar fonte e horário dos dados;
- documentar filtros e cálculos;
- produzir relatório reproduzível;
- identificar dados faltantes ou desatualizados;
- separar ações e criptoativos;
- recusar conclusões sem evidência;
- não expor dados privados nem credenciais.

## 8. Limites conhecidos

A arquitetura e as habilidades descritas são planejamento do projeto, não comprovação de implementação. Cobertura, atualização, precisão e desempenho só poderão ser afirmados após integração das fontes e testes documentados.

## 9. Próximas decisões técnicas

- Selecionar fontes de dados com termos de uso compatíveis.
- Definir universo inicial de ações e regras de elegibilidade.
- Definir periodicidade e horário operacional.
- Documentar fórmulas, janelas e limites.
- Escolher ambiente de execução, armazenamento e mecanismo de agendamento.
- Definir protocolo de avaliação histórica e monitoramento de qualidade.
