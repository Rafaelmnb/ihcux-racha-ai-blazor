# RachaAí Blazor — ihcux-racha-ai-blazor

Dashboard de Finanças Coletivas desenvolvido em Blazor (.NET / C#) como atividade prática da disciplina de IHC & UX — Centro Universitário UNA.

## Implementação Blazor

O wireframe do Miro foi transposto em três níveis de hierarquia visual. O topo virou os cards de Saldo, A Receber e A Pagar. A lista de grupos virou o componente reutilizável GrupoCard.razor, que recebe um objeto Grupo via parâmetro e exibe nome, categoria, valor e cor de status. A ação principal virou o botão FAB Novo Gasto.

## Dificuldade Técnica

O maior desafio ao componentizar o GrupoCard foi decidir o que pertence ao componente e o que pertence à página. A lógica de cor e ícone ficou dentro do GrupoCard, enquanto a lista de grupos e os totais calculados ficaram no Dashboard.razor, passando apenas o objeto Grupo via [Parameter].
