# ALTMET Market Intelligence
## Small Caps, Penny Stocks & Crypto Radar

**Projeto:** ALTMET Market Intelligence  
**Foco principal:** Small Caps e Penny Stocks do mercado brasileiro  
**Módulo complementar:** Criptoativos  
**Idioma:** Português (Brasil)  
**Status:** Projeto em desenvolvimento

O **ALTMET Market Intelligence** é um projeto de assistente de inteligência de mercado concebido para organizar dados, monitorar ativos e produzir relatórios analíticos rastreáveis. O foco inicial está em ações brasileiras de baixa capitalização e ativos de menor preço nominal; um módulo separado acompanha criptoativos.

> O sistema deve distinguir fatos observados, cálculos, estimativas e dados ausentes. Quando não houver evidência suficiente, deve informar a limitação — inclusive concluir que não há candidato válido no período.

## Objetivos

1. Estruturar um processo diário de coleta, validação e análise de dados.
2. Identificar ativos que mereçam investigação adicional, sem tratar preço baixo como sinal automático de compra.
3. Registrar fontes, horários, unidades, critérios e limitações dos dados.
4. Produzir relatórios consistentes, comparáveis e auditáveis.
5. Avaliar a qualidade dos alertas ao longo do tempo antes de qualquer uso profissional ou comercial.

## Escopo inicial

### 1. Radar de Small Caps e Penny Stocks — prioridade
Universo de ações brasileiras de menor capitalização, inclusive empresas fora dos índices mais conhecidos, sujeito à disponibilidade e qualidade dos dados. A análise poderá considerar, entre outros aspectos:

- liquidez e volume negociado;
- variação de preço e volume em diferentes janelas;
- tendência e força relativa;
- volatilidade e risco de liquidez;
- eventos e notícias com fonte verificável;
- indicadores fundamentalistas, quando disponíveis e comparáveis.

### 2. Radar de Criptoativos — módulo complementar
Monitoramento separado, com critérios próprios para qualidade de mercado, liquidez, volatilidade, histórico e riscos específicos dos criptoativos. Não misturar métricas de ações e cripto como se fossem diretamente equivalentes.

## Princípios de confiabilidade

- **Rastreabilidade:** cada informação relevante deve registrar fonte e horário de consulta.
- **Integridade:** não inventar cotações, indicadores, notícias ou disponibilidade de dados.
- **Classificação:** identificar dados observados, calculados, estimados, desatualizados ou ausentes.
- **Critérios explícitos:** documentar filtros, fórmulas, janelas e limites utilizados.
- **Sem garantia:** alertas não prometem retorno nem eliminam risco.
- **Sem execução automática:** o projeto não envia ordens nem substitui decisões do investidor.
- **Sem recomendação individual:** resultados são informativos e educacionais, não recomendações personalizadas de investimento.
- **Proteção de dados:** não publicar carteiras pessoais, posições, limites operacionais, credenciais, tokens ou fontes/datasets privados.

## Arquitetura de dados — proposta

A arquitetura lógica prevista contempla:

| Base | Finalidade |
|---|---|
| Ativos | Cadastro, identificação, classe e universo monitorado |
| Série Diária | Histórico de preços, volume e demais campos de mercado |
| Métricas | Indicadores calculados e respectivas fórmulas |
| Carteira | Acompanhamento privado, fora da demonstração pública |
| Operações | Registro privado de operações, fora da demonstração pública |
| Notícias e Eventos | Eventos com fonte, data e relação com o ativo |
| Relatórios e Alertas | Resultados do radar, evidências e justificativas |
| Dicionário de Dados | Definições, unidades, origem e regras de qualidade |

Esta tabela descreve uma arquitetura proposta; não afirma que todas as bases já estejam implementadas.

## Relatório diário — formato previsto

1. Data, horário de geração e janela analisada.
2. Estado e qualidade das fontes consultadas.
3. Visão geral do universo coberto.
4. Radar de Small Caps e Penny Stocks.
5. Radar de criptoativos, em seção independente.
6. Ativos que passaram pelos filtros e evidências observadas.
7. Riscos, alertas, dados ausentes e limitações.
8. Conclusão: oportunidades para investigação adicional ou ausência de candidatos válidos.

Cada ativo apresentado deverá ter identificação inequívoca, fonte, horário, unidade, critérios aplicados e ressalvas.

## Habilidades planejadas do assistente

- Clarificar e registrar objetivos.
- Converter objetivos em planos de ação.
- Adaptar a rotina de análise à disponibilidade do usuário.
- Antecipar obstáculos e propor alternativas.
- Revisar progresso e registrar aprendizados.
- Validar dados e fontes de mercado.
- Gerar relatório diário do radar com evidências e limitações.

## Plano de desenvolvimento

- [ ] Consolidar requisitos e critérios de seleção.
- [ ] Inventariar fontes e verificar permissões de uso.
- [ ] Definir dicionário de dados e regras de qualidade.
- [ ] Implementar protótipo de coleta para o universo de ações.
- [ ] Implementar cálculos e filtros reproduzíveis.
- [ ] Criar relatório diário demonstrativo com dados identificados por fonte e horário.
- [ ] Desenvolver módulo separado de criptoativos.
- [ ] Testar o assistente com cenários controlados e dados históricos.
- [ ] Medir alertas, falsos positivos, cobertura, latência e estabilidade.
- [ ] Revisar segurança, privacidade e requisitos legais antes de qualquer uso comercial.

## Validação e avaliação

Antes de considerar o radar validado, será necessário manter histórico dos alertas e avaliar, entre outros pontos:

- desempenho posterior aos alertas, em janelas definidas previamente;
- falsos positivos e falsos negativos;
- comparação com referências adequadas;
- custos, liquidez e impacto de execução, quando aplicável;
- viés de sobrevivência e vazamento de informação futura;
- cobertura, atraso e confiabilidade das fontes.

Resultados históricos não garantem resultados futuros.

## Demonstração e dados

Exemplos públicos devem usar dados fictícios claramente rotulados ou dados reais cuja fonte, licença e horário estejam documentados. Não inclua neste repositório dados pessoais, credenciais, informações de conta ou materiais cuja licença não permita redistribuição.

## Aviso

Este repositório documenta um projeto em desenvolvimento para análise informativa e educacional. Não constitui oferta, solicitação ou recomendação de compra ou venda de ativos. Investimentos envolvem riscos, inclusive perda de capital. O usuário é responsável por verificar informações e tomar suas próprias decisões.

## Licença

A licença do projeto será definida após a revisão da titularidade dos materiais, dependências e condições de redistribuição dos dados utilizados. Até lá, não presuma autorização para reutilizar ou redistribuir o conteúdo deste repositório.
