# Farol KPI — Requisitos do MVP

[Escopo funcional](escopo_mvp.md) · [Página inicial](../README.md)

## Requisitos funcionais

| ID | Funcionalidade | Comportamento esperado |
| --- | --- | --- |
| RF-01 | Administrar acessos | O administrador cadastra usuários e atribui a cada um o perfil Administrador ou Responsável. O administrador tem acesso total. O responsável administra apenas os indicadores atribuídos a ele. |
| RF-02 | Cadastrar indicador | O administrador cadastra nome, área, unidade de medida, periodicidade, prazo de lançamento e responsáveis. |
| RF-04 | Definir meta | O administrador ou um responsável pelo indicador define a vigência e o critério de avaliação da meta. Ambos podem alterar a meta e o prazo de lançamento. |
| RF-05 | Registrar e corrigir resultados | O administrador ou um responsável pelo indicador informa manualmente o valor e o período de referência. Ambos podem corrigir o resultado. Após o vencimento, a justificativa é obrigatória. |
| RF-07 | Acompanhar desempenho | O dashboard permite filtrar por período, área e responsável. Para cada indicador, mostra resultado, meta, evolução, situação do lançamento e desempenho. |
| RF-08 | Notificar responsáveis | O sistema avisa os responsáveis no próprio Farol quando o prazo se aproxima, quando vence sem lançamento ou quando o resultado fica fora da meta. |
| RF-09 | Exportar relatório | O usuário seleciona uma ou mais metas e um período. O sistema gera um arquivo Excel ou CSV com os resultados dos indicadores que o usuário pode consultar. |
| RF-10 | Atribuir responsáveis | O administrador vincula um ou mais responsáveis a cada indicador. Todos têm as mesmas permissões sobre ele. |

## Regras de negócio

As regras RN-05 e RN-08 estão definidas. As demais são propostas para validação.

- **RN-01 — Indicador sem meta.** O sistema aceita lançamentos sem meta vigente. O dashboard exibe o valor e a situação **Sem meta**.
- **RN-02 — Vigência.** Cada indicador tem no máximo uma meta vigente por período. Uma meta para abril preserva a avaliação de março.
- **RN-03 — Avaliação.** A meta pode exigir um mínimo, um máximo ou uma faixa. Os limites são inclusivos.
- **RN-04 — Resultado compartilhado.** Há um resultado vigente por indicador e período. Se outro usuário salvar uma alteração durante a edição, o sistema pede que o segundo usuário revise o valor atualizado antes de salvar.
- **RN-05 — Prazo.** O prazo de lançamento é contado em dias corridos, incluindo fins de semana e feriados.
- **RN-06 — Valor ausente.** Zero é um resultado válido. Sem lançamento, o desempenho fica **Sem avaliação** e o dashboard indica a pendência.
- **RN-07 — Revisão de meta.** Se já houver resultado no período, o usuário justifica a alteração da meta. O sistema recalcula o desempenho.
- **RN-08 — Correção após o vencimento.** O administrador e os responsáveis pelo indicador podem corrigir o resultado após o prazo. O sistema exige uma justificativa para salvar a correção.

## Critérios de aceitação

### Lançamento e desempenho (RF-05 e RF-07)

O indicador de entregas no prazo tem meta de pelo menos 95% em março. O prazo de cinco dias corridos após o fim do mês vence em 5 de abril. Nos exemplos, a data do primeiro lançamento determina se houve atraso. Essa regra ainda precisa de validação.

| Cenário | Lançamento | Desempenho |
| --- | --- | --- |
| Em 4 de abril, sem resultado | Aguardando | Sem avaliação |
| Em 6 de abril, sem resultado | Atrasado | Sem avaliação |
| Registro de 92% em 4 de abril | Em dia | Abaixo da meta |
| Registro de 95% em 5 de abril | Em dia | Meta atingida |
| Registro de 97% em 6 de abril | Entregue com atraso | Meta atingida |
| Correção justificada em 7 de abril de 92% para 96%, após registro em 4 de abril | Em dia | Meta atingida |

### Correção após o vencimento (RF-05 e RN-08)

- Em 7 de abril, o administrador ou um responsável pelo indicador informa o valor corrigido e a justificativa. O sistema salva a correção e atualiza o dashboard.
- Se qualquer um deles tentar salvar sem justificativa, o sistema solicita o motivo e mantém o resultado anterior.

### Acesso e exportação (RF-01, RF-07, RF-09 e RF-10)

- Ana e Bruno são responsáveis pelo mesmo indicador. Ambos conseguem consultar o resultado e editar a meta e o prazo.
- Ana filtra o dashboard por Logística. Dos cinco indicadores da área, dois estão atribuídos a ela. O dashboard e os arquivos Excel e CSV incluem somente esses dois.
- Se Ana tentar editar um terceiro indicador pelo endereço direto, o sistema bloqueia a operação. O administrador consegue acessar os cinco.

## Decisões em aberto

- Definir quando começa o aviso de vencimento e quem pode alterar um prazo vencido.
- Validar se a data do primeiro lançamento determina a situação do prazo mesmo após uma correção.

## Evolução prevista

**RF-11 — Histórico de alterações.** Registrar quem alterou metas, prazos, resultados ou responsáveis, com data, hora, campo alterado, valor anterior, novo valor e período afetado quando aplicável.
