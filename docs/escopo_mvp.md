# Escopo funcional do MVP

[Voltar ao Farol KPI](../README.md) · [Requisitos do MVP](requisitos.md)

| Funcionalidade | Primeira versão | Evolução |
| --- | --- | --- |
| Indicadores e metas | Criar indicadores, definir um ou mais responsáveis, unidade, periodicidade e prazo de lançamento em dias corridos. Vincular metas por período. | Importação de indicadores por CSV. |
| Dashboard | Filtrar por período, área e responsável. Mostrar resultado, meta, evolução e pendências. | - |
| Exportação | Gerar Excel para uma meta ou grupo de metas e CSV para análise em ferramentas de BI. | - |
| Notificações | Avisar o responsável no sistema quando o prazo estiver próximo, o lançamento atrasar ou o resultado ficar fora da meta. | Enviar por e-mail e permitir configurar a frequência. |
| Autorizações | Dois perfis fixos. O administrador tem acesso total. O responsável administra apenas os indicadores atribuídos a ele. | Criar o perfil de gestor com acesso à própria área e o de visualizador com acesso à consulta e à exportação de indicadores autorizados. |
| Preenchimento | Registrar resultados manualmente. O administrador e os responsáveis pelo indicador podem corrigir resultados após o vencimento com justificativa. | Importar resultados em lote por CSV. |
| Histórico de alterações | — | Consultar quem alterou metas, prazos, resultados e responsáveis, quando e quais valores mudaram. |