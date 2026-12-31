# Modelo de dados do MVP

[Farol KPI](../README.md) > Modelo de dados do MVP

O Farol usa PostgreSQL. O modelo abaixo descreve os dados da aplicação. O ASP.NET Core Identity gerencia as credenciais. Os IDs individuais são inteiros gerados pelo banco com IDENTITY.

## Entidades

| Tabela | Campos e restrições |
| --- | --- |
| area | id (PK), descricao (texto único). |
| perfil | id (PK), descricao (texto único). |
| usuario | id (PK), nome, login, login_normalizado (único), password_hash, ativo (booleano), deve_trocar_senha (booleano), id_perfil_global (FK opcional para perfil). |
| usuario_area | id_usuario, id_area e id_perfil (FKs). A chave primária combina id_usuario e id_area. |
| indicador | id (PK), id_area (FK), nome, descricao (opcional), unidade_medida, tipo_valor (smallint). A combinação de id e id_area é única. |
| indicador_responsavel | id_indicador, id_usuario e id_area. A chave primária combina id_indicador e id_usuario. |
| periodo_indicador | id (PK), id_indicador (FK), periodicidade (smallint), data_inicio e data_fim (date). |
| meta | id (PK), id_periodo (FK única para periodo_indicador), valor (numeric). |
| lancamento | id (PK), id_periodo (FK única para periodo_indicador), valor (numeric), id_usuario_gravacao (FK para usuario), gravado_em (timestamptz), em_atraso (booleano). |

## Acessos e responsabilidades

O administrador cria as contas. A configuração inicial cria o primeiro administrador com login **admin** e senha temporária definida na instalação. A API exige a troca no primeiro acesso e preserva a conta nas reinicializações.

O perfil global pode ser Administrador ou Visualizador geral. Cada vínculo em usuario_area concede um perfil local de Gestor, Responsável ou Visualizador. O acesso geral à consulta e à exportação pode coexistir com permissões locais.

A tabela indicador_responsavel representa a relação N:N. Duas chaves estrangeiras compostas garantem que o usuário pertence à área do indicador.

- (id_indicador, id_area) referencia indicador (id, id_area).
- (id_usuario, id_area) referencia usuario_area (id_usuario, id_area).

A API verifica se o usuário está ativo e tem perfil de Gestor ou Responsável na área. Cada indicador deve ter pelo menos um responsável. Antes de retirar o acesso ou desativar uma conta, o administrador deve substituir o usuário onde ele for o único responsável. A desativação preserva a autoria dos lançamentos. A API impede a desativação do último administrador ativo.

## Períodos, metas e resultados

- A periodicidade pertence ao período. O código usa valores fixos para Mensal e Dias. A vigência do indicador vai do início do primeiro período ao fim do último.
- O banco aplica **CHECK (data_inicio <= data_fim)**. A API valida a ausência de sobreposição na mesma transação que grava o período, com bloqueio do indicador.
- Cada período admite até uma meta e um lançamento. A ausência de lançamento é representada pela ausência da linha. Zero é um valor válido. Percentuais são armazenados como 95 para 95%.
- O fim do período define o vencimento e o limite de edição da meta. O administrador pode excluir um período sem lançamento. Se houver meta, a exclusão só é permitida enquanto o período estiver aberto.
- A API calcula o atraso na gravação usando a data local da organização. A correção substitui o valor, o autor, a data e a classificação. Alterar o fim do período preserva a classificação anterior até a próxima gravação.
