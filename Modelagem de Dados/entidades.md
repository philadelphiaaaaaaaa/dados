# Diferença entre as Entidades
## Entidades Fracas:

As entidades fracas são aquelas que existem em uma condição de dependência, ou seja, elas só existem por que outra entidade existe, a existência de uma entidade forte, traz a existência uma entidade fraca.

## Entidades Fortes:

As entidades fortes são independentes, não dependem de outras entidades para que possam existir, por exemplo “Clientes”, essa entidade é forte pois não depende de nenhuma outra para existir, em contrapartida, a entidade “Idade” é uma entidade fraca, já que ela depende da existência de um *Cliente* para que ela possa existir como entidade.

## Observação Importante entre as Entidades:

As entidades fracas são derivadas de entidades fortes, porém, nem toda entidade é derivada de uma entidade necessariamente forte, é uma linha, uma construção, por exemplo, uma entidade fraca pode derivar de outra entidade fraca: Clientes (forte) → Empréstimos (fraca) → Pagamentos (fraca). A entidade *Pagamentos* é derivada da entidade *Empréstimos*, pois, não existiria a entidade *Pagamentos* se não existisse a entidade *Empréstimos*.

## Relacionamento Entre Entidades:

As entidades podem se relacionar entre si, esse relacionamento é representado muitas vezes por um verbo, seja ele um verbo que indique o que uma entidade faz cada uma relação a outra ou o que uma entidade contém, enfim, diversas formas de representar.

## Entidades Associativas:

As entidades associativas são cruciais quando se lida com a complexidade de relacionamentos muitos-para-muitos em um banco de dados relacional. A entidade associativa também é conhecida como tabela de junção, tabela de associação ou tabela intermediária. Além de conectar duas entidades, a entidade associativa frequentemente armazena informações relevantes para o relacionamento.