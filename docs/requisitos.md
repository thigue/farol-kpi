# Farol KPI — Requisitos do MVP

[Farol KPI](../README.md) > Requisitos do MVP

## Requisitos funcionais

| ID | Funcionalidade | Comportamento esperado |
| :--- | :--- | :--- |
| RF-01 | Administrar acessos | No primeiro acesso, o usuário cria uma conta e informa sua área ou escolhe Geral. O sistema grava a conta com o status **Aguardando autorização** e redireciona o usuário para a tela de espera. Na tela de administração de acessos, o administrador pode ajustar a área e aprovar a conta como visualizador. O administrador distribui os perfis. O gestor pode promover um visualizador da própria área a responsável. |
| RF-02 | Cadastrar indicadores | O gestor cadastra indicadores da própria área. O administrador pode cadastrá-los em qualquer área. O cadastro inclui nome, área, unidade de medida, formato numérico ou percentual, periodicidade e um ou mais períodos. Na configuração do indicador, o usuário pode acrescentar períodos e consultar seus prazos. |
| RF-03 | Atribuir responsáveis | O gestor atribui um ou mais responsáveis a cada indicador da própria área. O administrador pode fazer essa atribuição em qualquer área. |
| RF-04 | Definir metas | O gestor define uma meta opcional para cada período dos indicadores da própria área. O administrador pode fazê-lo em qualquer área. O prazo de lançamento e o limite para editar a meta coincidem com o fim do período. |
| RF-05 | Registrar e corrigir resultados | O responsável registra manualmente o resultado de cada período dos indicadores atribuídos a ele. O gestor também pode registrar e corrigir resultados da própria área. O administrador pode fazê-lo em qualquer área. |
| RF-06 | Acompanhar indicadores | O dashboard permite filtrar por período, área e responsável. Para cada indicador e período, exibe o resultado, a meta e a situação do lançamento. |
| RF-07 | Notificar responsáveis | O Farol exibe no próprio indicador os avisos de vencimento próximo e de atraso enquanto faltar o resultado do período. |
| RF-08 | Exportar dados | Todos os perfis podem exportar a tabela do dashboard em Excel ou CSV. O arquivo respeita os filtros aplicados e as permissões do usuário e inclui indicadores com e sem meta. |

## Perfis de acesso

- **Administrador (master)** — administra contas, perfis e indicadores de todas as áreas.
- **Gestor** — administra os indicadores da própria área e atribui o perfil de responsável a usuários dessa área.
- **Responsável** — acompanha os indicadores atribuídos a ele, registra e corrige resultados.
- **Visualizador** — consulta o dashboard da área confirmada na aprovação da conta. A área **Geral** concede acesso ao dashboard de todas as áreas como visualizador master.

## Regras de negócio

| ID | Regra | Comportamento esperado |
| :--- | :--- | :--- |

| RN-01 | Vigência | Cada indicador tem no máximo uma meta por período. A vigência começa no início do primeiro período e termina no fim do último. A periodicidade mensal usa meses completos. A periodicidade em dias permite escolher um intervalo de um ou mais dias corridos. De 1º a 25 de março, por exemplo, há um único período de 25 dias. |
| RN-02 | Alteração de periodicidade | A mudança vale para o período em curso e os futuros. Os períodos já encerrados permanecem intactos. Para antecipar o fim de março para o dia 25, o gestor muda a periodicidade para dias e configura o intervalo de 1º a 25 de março. O prazo e o limite de edição da meta passam para o dia 25. Se a mudança ocorrer no dia 28, a meta fica bloqueada imediatamente. O resultado já registrado mantém sua classificação até a próxima gravação. |
| RN-03 | Indicador sem meta | O sistema aceita lançamentos sem meta vigente. O dashboard exibe o valor e a indicação **Sem meta**. |
| RN-04 | Avaliação | A meta estabelece o valor máximo esperado. O usuário interpreta o resultado abaixo, igual ou acima desse valor. |
| RN-05 | Revisão de meta | A meta pode ser alterada até o último dia do período, inclusive. Após essa data, o bloqueio vale para todos os perfis, inclusive o administrador. |
| RN-06 | Lançamento e correção | Cada indicador tem um único resultado por período, compartilhado entre os responsáveis. A correção substitui o valor anterior. O sistema aceita lançamentos e correções a qualquer momento, sem exigir justificativa. Qualquer gravação após o último dia do período recebe a indicação **Atrasado**, mesmo que o valor anterior tenha sido lançado em dia. |
| RN-07 | Valor ausente | Zero é um resultado válido. Quando falta o resultado, o dashboard indica a pendência e exibe **Sem avaliação**. |
| RN-08 | Avisos de prazo | O aviso de vencimento próximo aparece no dia anterior ao prazo e no próprio dia do vencimento. Em períodos de um dia, aparece apenas nesse dia. A partir do dia seguinte ao vencimento, o aviso indica atraso. O sistema usa o prazo atualizado e remove o aviso assim que houver resultado. |
