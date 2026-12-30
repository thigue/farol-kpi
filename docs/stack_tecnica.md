# Stack técnica do Farol KPI

[Farol KPI](../README.md) > Stack técnica

O MVP será executado localmente com Docker Compose. Cada desenvolvedor poderá iniciar o frontend, a API e o banco de dados na própria máquina, sem contratar serviços de hospedagem.

## Tecnologias

| Camada | Tecnologias | Uso no Farol |
| --- | --- | --- |
| Frontend | React, TypeScript e Tailwind CSS | Construir as telas de cadastro, lançamento de resultados e acompanhamento de indicadores. |
| Backend | C# e ASP.NET Core Web API | Aplicar as regras de negócio, verificar permissões e disponibilizar os dados para o frontend. |
| Acesso aos dados | Entity Framework Core e Npgsql | Mapear as entidades da aplicação para o PostgreSQL e gerenciar alterações no esquema do banco por meio de migrações. |
| Banco de dados | PostgreSQL | Armazenar usuários, áreas, indicadores, períodos, metas e resultados. |
| Ambiente local | Docker e Docker Compose | Executar os três serviços em contêineres e configurar a comunicação entre eles. |

## Comunicação entre os serviços

O navegador carregará o frontend e enviará requisições HTTP à API. A API consultará o PostgreSQL por meio do Entity Framework Core. Por exemplo, ao exportar um relatório, a API aplicará os filtros do dashboard e as permissões do usuário antes de gerar o arquivo.

## Execução local

O Docker Compose definirá três serviços, um para cada camada da aplicação. O PostgreSQL usará um volume nomeado para preservar os dados quando os contêineres forem recriados.

Após a implementação do ambiente, o objetivo é iniciar o projeto com um único comando na raiz do repositório.

```bash
docker compose up --build
```

As instruções de instalação e os endereços de acesso serão documentados no README quando o ambiente estiver pronto.