# Conceitos de MER  e DER:

## MER:
O MER (*Modelo Entidade Relacionamento*) é utilizado para descrever os objetos do mundo real através de entidades, com suas propriedades que são os atributos e os seus relacionamentos.

1. Entidades:
- As entidades representam um objeto do mundo real e que possuem uma existência independente, como: pessoas, empresa, carro, casa, e outras coisas que podem ser representadas por uma entidade.
- Podemos definir as entidades em 3 tipos: **fortes** (*não dependem de outras entidades para existirem*); **fracas** (*dependem de outras para existir, ou seja, não possuem existência própria ou não possuem atributos próprios para identificação*); **associativas** (*são utilizadas quando há a necessidade de associar uma entidade a um relacionamento*).

2. Atributos:
- Os atributos descrevem as propriedades das entidades. A entidade *pessoa* pode ter vários atributos, como: *nome*, *data_de_nascimento*, *idade*, *endereço*. Também existem os tipos de atributos, são eles: *atributos simples*, *atributos compostos*, *atributos multivalorados*, *atributos derivados* e *atributos chave*.

**Atributo Simples:** são atributos indivisíveis, ou seja, atômicos, não pode ser dividido em partes menores para formar outros, é indivisível, por exemplo: *cpf*.

**Atributo Composto:** podem ser divididos em partes menores, que representam outros atributos, como por exemplo: *cidade*, *estado*, *rua*, *cep*.

**Atributo Multivalorado:** pode ter um ou diversos valores (N valores) associados a ele, por exemplo, o atributo de um telefone de um cliente, ele pode ter vários telefones.

**Atributo Derivado:** dependem de outro atributo ou até mesmo outra entidade para existir, por exemplo o atributo *idade* e *data_de_nascimento*, para descobrirmos a idade, precisamos da data de nascimento.

**Atributo Chave:** utilizado para identificar de forma única uma entidade, ou seja, os valores associados a esse atributo são distintos dentre o conjunto de entidades. Por exemplo, o *cpf* de uma pessoa, ele é único e pode ser utilizado como atributo chave.

3. Relacionamentos:
As entidades podem relacionar-se entre si, havendo assim uma associação, que conhecemos como relacionamento, que normalmente são representados por verbos. Por exemplo, "uma pessoa trabalha para uma empresa", também se pode classificar em três tipos:

- Relacionamento **UM PARA UM (1:1):** onde uma entidade X se associa unicamente a uma ocorrência da entidade Y.
- Relacionamento **UM PARA MUITOS (1:N):** onde uma entidade X se associa a várias ocorrências da entidade Y, entretanto, a entidade Y pode se associar apenas a uma ocorrência da entidade X.
- Relacionamento **MUITOS PARA MUITOS (N:N):** onde a entidade X pode se associar a várias ocorrências da entidade Y e a entidade Y pode também se associar a várias ocorrências da entidade X.

## DER:
O DER (*Diagrama Entidade-Relacionamento*) é utilizado para representar em forma gráfica o que foi descrito no MER (*Modelo Entidade Relacionamento*).

1. Exemplos:
- Relacionamento entre Aluno e Curso (*um curso pode ter vários alunos inscritos e um aluno pode estar inscrito em um curso*)
- Relacionamento entre Professor e Curso (*um curso pode ser coordenado por um professor e um professor pode coordenar um curso*)
- Relacionamento entre Professor e Aluno (*um professor pode orientar vários alunos e um aluno pode ser orientado por um professor*)

> Para termos um bom projeto de banco de dados é necessário descrever de forma clara os objetos do projeto (MER), para que seja possível representar, da forma mais próxima da realidade, os requisitos levantados (DER).