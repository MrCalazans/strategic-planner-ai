# Relatório consolidado de testes funcionais — CT-01 a CT-06

**Projeto:** Strategic Planner AI — Meu plano, com meu assistente (DIO)  
**Data registrada no relatório de origem:** 8 de dezembro de 2026  
**Escopo:** seis conjuntos de verificações funcionais e suas evidências  
**Fonte:** relatório PDF e 41 capturas de tela fornecidos no arquivo compactado do projeto.

## Objetivo e escopo

O conjunto documenta verificações da propagação de horas entre Rotina, Plano de ação e Objetivos; atualização de status e indicadores de conclusão; registro de horas realizadas; comportamento dos indicadores sob esforço acima do estimado; regras de prazo; e conferência do estado restaurado.

## Resultados registrados

| Teste | Cenário | Resultado registrado |
|---|---|---|
| CT-01 | Propagação de horas | Aprovado |
| CT-02 | Atualização de status | Aprovado |
| CT-03 | Desempenho positivo | Aprovado |
| CT-04 | Extrapolação de horas | Aprovado |
| CT-05 | Condições de prazo | Aprovado — 7/7 cenários |
| CT-06 | Conferência do estado restaurado e integridade documental | Verificação concluída |

### CT-01 — Propagação de horas

O relatório registra a propagação de 3,5 horas da base Rotina para Plano de ação e Objetivos. Valores observados: 144 horas estimadas, 3,5 realizadas, 140,5 restantes, consumo de 2,43% e progresso de 0%. O relatório informa que os valores originais foram restaurados.

### CT-02 — Atualização de status

Os status de TASK-1, TASK-2 e TASK-3 foram alterados temporariamente de Planejado para Concluído. Valores observados: 3 ações concluídas, 30% de progresso, 7 pendentes, 0 horas realizadas e 144 estimadas. O relatório informa que as tarefas foram restauradas para Planejado.

### CT-03 — Desempenho positivo

O cenário registrou 3,5 horas realizadas frente a 144 estimadas, 140,5 restantes, consumo de 2,43%, progresso de 10%, 1 ação concluída, 9 pendentes e desempenho de +7,57%. O relatório também registra uma alteração temporária indevida na estimativa de TASK-1 (3,5 horas), corrigida para 8 horas, e confirma que as horas realizadas devem ser registradas na base Rotina. ROT-1 e TASK-1 foram posteriormente restaurados.

### CT-04 — Extrapolação de horas

O cenário registrou 150 horas realizadas frente a 144 estimadas: 0 horas restantes, consumo de 104,17%, 6 horas excedentes, progresso de 0% e desempenho de -104,17%. Também foi verificado o retorno dos indicadores após a redução das horas realizadas para 1,5 hora. O relatório informa que os registros foram restaurados ao estado original.

### CT-05 — Condições de prazo

O relatório registra aprovação dos sete cenários:
1. Prazo não definido.
2. Concluído.
3. Atrasado.
4. Vence hoje.
5. Aguardando início.
6. Prazo próximo.
7. Dentro do prazo.

Os cenários foram verificados mediante alterações controladas nas datas e conferência dos indicadores de situação. O relatório informa que os dados originais foram restaurados após cada procedimento.

### CT-06 — Estado restaurado

O relatório registra a conferência da condição inicial da base Rotina, a restauração do Plano de ação, a verificação dos indicadores de Objetivos e a conferência de identificação, status e prazo.

## Restauração e ressalvas

O relatório de origem afirma que, após os procedimentos, foram restaurados: horas realizadas para zero, status das tarefas para Planejado, indicadores de conclusão e desempenho para os valores iniciais e data final do objetivo para 08/03/2027.

Este documento registra os resultados declarados no relatório de origem; não constitui uma nova execução dos testes nem uma verificação independente do estado atual do Notion. A aprovação dos cenários não certifica integralmente todos os componentes técnicos. Validação operacional completa, integridade de infraestrutura, execução audiovisual ponta a ponta e publicação em produção foram declaradas fora do escopo.

## Inventário das evidências fornecidas

O arquivo compactado contém 41 capturas de tela, organizadas por conjunto:

### CT-01 — 4 arquivos
- `CT-01_Visao_Geral.webp`
- `CT-01_ROT-1_Rotina.webp`
- `CT-01_ROT-1_Prorrogacao_Rotina.webp`
- `CT-01_TASK-1_Plano_de_Acao.webp`

### CT-02 — 4 arquivos
- `CT-02_Objetivos_Indicadores.webp`
- `CT-02_Plano_de_Acao.webp`
- `CT-02_04_Restauracao_Tarefas_Plano_de_Acao.png`
- `CT-02_05_Validacao_Indicadores_Apos_Restauracao.png`

### CT-03 — 3 arquivos
- `CT-03_01_Execucao_TASK-1.png`
- `CT-03_01_Rotina_Horas_Realizadas.png`
- `CT-03_02_Validacao_Desempenho_Positivo.png`

### CT-04 — 9 arquivos
- `CT-04_01_Rotina_150h.webp`
- `CT-04_02_Plano_de_acao_150h.webp`
- `CT-04_03_Objetivos_150h.webp`
- `CT-04_04_Objetivos_Retorno_1-5h.webp`
- `CT-04_05_Rotina_ROT-1_1-5h.webp`
- `CT-04_06_Plano_Acao_TASK-1_1-5h.webp`
- `CT-04_RESTAURACAO_Objetivos.webp`
- `CT-04_RESTAURACAO_Plano_Acao.webp`
- `CT-04_RESTAURACAO_Rotina.webp`

### CT-05 — 15 arquivos
- `CT-05_00_Linha_Base_Situacao_Prazo.png`
- `CT-05_01_Condicao_Prazo_Final_Vazio.png`
- `CT-05_01_Prazo_Nao_Definido.png`
- `CT-05_01_Validacao_Prazo_Proximo_Status.png`
- `CT-05_02_Plano_de_Acao_Todas_Tarefas_Concluidas.png`
- `CT-05_02_Validacao_Prazo_Proximo_Data.png`
- `CT-05_02_Validacao_Todas_Acoes_Concluidas.png`
- `CT-05_03_Indicadores_Situacao_Atrasada.png`
- `CT-05_03_Validacao_Data_Prazo_Superior_7_Dias.png`
- `CT-05_03_Validacao_Prazo_Vencido.png`
- `CT-05_04_OBJ14_Data_Prazo_Atual.png`
- `CT-05_04_Validacao_Status_Dentro_do_Prazo.png`
- `CT-05_04_Validacao_Vencimento_Hoje.png`
- `CT-05_05_Validacao_Aguardando_Inicio_Data.png`
- `CT-05_05_Validacao_Aguardando_Inicio_Status.png`

### CT-06 — 6 arquivos
- `CT-06 — Estado inicial da base Rotina — Horas realizadas zeradas.png`
- `CT-06_02_Plano_Acao_Restauracao_Parte_1.png`
- `CT-06_03_Plano_Acao_Restauracao_Parte_2.png`
- `CT-06_03_Plano_Acao_Restauracao_Parte_3.png`
- `CT-06_04_Validacao_Indicadores_Objetivo_Restaurado.png`
- `CT-06_05_Validacao_ID_Status_e_Prazo_OBJ14.png`

**Total:** 41 capturas de tela (CT-01: 4; CT-02: 4; CT-03: 3; CT-04: 9; CT-05: 15; CT-06: 6).

## Relação com os cinco testes HAB

Este conjunto CT-01 a CT-06 é uma série distinta de verificações de comportamento das bases e indicadores. Não deve ser confundido com os cinco testes de habilidades HAB-01 a HAB-05, que avaliaram os fluxos conversacionais de definição de objetivo, plano de ação, rotina, obstáculos e revisão de progresso.

## Proveniência

O PDF de origem chama-se `Strategic_Planner_AI_Relatorio_Consolidado_Testes_Funcionais_v1.0.pdf`. O arquivo compactado também contém as 41 imagens listadas acima. Esta transcrição foi preparada a partir do texto extraído do PDF; as imagens originais foram inventariadas, mas não incorporadas a este documento.
