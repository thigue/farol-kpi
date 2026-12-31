# Farol KPI

O Farol KPI é uma aplicação web para equipes que acompanham indicadores de desempenho por área. O projeto reúne em um dashboard três informações que ajudam a organizar o trabalho da equipe. Qual foi o resultado do período? Qual era a meta? O responsável entregou o valor no prazo?

**Status do projeto** — O MVP está em planejamento. O escopo, os requisitos, a stack técnica e o modelo de dados estão documentados. A próxima etapa é definir a arquitetura da API. A aplicação ainda não está disponível para execução.

## Como o Farol funciona

Imagine que a equipe de Logística acompanhe o percentual de pedidos entregues com atraso. O gestor cadastra o indicador, atribui dois responsáveis e define uma meta de **no máximo 5%** para março. Como o período é mensal, o prazo de lançamento termina em 31 de março.

| Data | O que acontece | O que a equipe vê |
| --- | --- | --- |
| 30 de março | Ainda falta o resultado. | Os responsáveis veem um aviso de vencimento próximo no indicador. |
| 31 de março | Um dos responsáveis registra 4%. | O aviso desaparece. O dashboard mostra 4%, a meta de 5% e o lançamento em dia. |
| 2 de abril | O outro responsável corrige o valor para 6%. | O resultado passa a ser 6% e o lançamento fica marcado como **Atrasado**. A meta de março permanece em 5%. |

Os responsáveis compartilham um único resultado por período. A equipe interpreta o valor em relação à meta. O Farol indica se o lançamento ocorreu no prazo.

## Funcionalidades previstas para o MVP

- **Indicadores e períodos** — Acompanhar valores numéricos ou percentuais em meses completos ou intervalos personalizados em dias. Cada período pode ter uma meta própria ou apenas um resultado.
- **Lançamentos** — Registrar e corrigir valores manualmente. Quando falta um resultado, o indicador avisa os responsáveis na véspera e no dia do vencimento. Depois disso, o aviso indica atraso.
- **Dashboard e exportação** — Filtrar por período, área e responsável. Exportar a tabela filtrada em Excel ou CSV, respeitando as permissões de acesso.

## Quem usa o Farol

| Perfil | Acesso |
| --- | --- |
| Administrador | Cria contas, distribui perfis e administra indicadores de todas as áreas. |
| Gestor | Configura os indicadores da própria área, define metas, atribui responsáveis e pode registrar ou corrigir resultados. |
| Responsável | Acompanha os indicadores atribuídos a ele e registra ou corrige seus resultados. |
| Visualizador | Consulta e exporta os dados das áreas autorizadas. O acesso geral permite acompanhar todas as áreas. |

O administrador cria as contas e cada pessoa entra com nome de usuário e senha. Uma gestora de Logística, por exemplo, pode ter acesso geral ao dashboard e administrar apenas os indicadores de Logística.

## Arquitetura e execução local

O frontend em **React, TypeScript e Tailwind CSS** se comunicará com uma **API em C# e ASP.NET Core**. A API verificará as permissões, aplicará as regras de negócio e acessará o **PostgreSQL** por meio do **Entity Framework Core**.

O ambiente local terá três serviços no Docker Compose. O frontend, a API e o banco rodarão em contêineres próprios. Um volume Docker preservará os dados do PostgreSQL entre recriações dos contêineres.

## Documentação

- [Escopo funcional do MVP](docs/escopo_mvp.md) — Funcionalidades da primeira versão.
- [Requisitos do MVP](docs/requisitos.md) — Regras de negócio, permissões e comportamento de cada funcionalidade.
- [Stack técnica](docs/stack_tecnica.md) — Tecnologias e comunicação entre serviços.
- [Modelo de dados](docs/modelo_dados.md) — Entidades, relacionamentos e restrições do banco.