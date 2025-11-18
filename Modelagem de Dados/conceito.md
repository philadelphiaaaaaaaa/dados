# Conceito Geral:
> A modelagem de dados envolve a criação de modelos (conceitual, lógico, físico) que descrevem como os dados estão relacionados entre si e como são armazenados e acessados em um sistema.

## Tipos de Modelagem de Dados:
1. Modelagem Conceitual:
- Representação abstrata e independente de implementação dos dados.
- Neste estágio, os principais elementos são entidades, atributos e os relacionamentos entre elas.
- Comumente representada por meio de diagramas como o Diagrama de Entidade-Relacionamento (DER) ou Modelagem de Objetos.

![modelagem_conceitual](imagens/image.png)

2. Modelagem Lógica:
- Traduz a modelagem conceitual em uma estrutura mais detalhada e específica.
- Nesta fase, são definidos as chaves primárias, chaves estrangeiras e outras restrições.
- O objetivo é: criar um modelo que seja próximo o suficiente da implementação para guiar o desenvolvimento do banco de dados.
- Comumente representada por meio de diagramas como o Modelo de Dados Relacional.

![modelagem_logica](imagens/image-1.png)

3. Modelagem Física:
- A modelagem física é o estágio final onde o modelo é implementado em um sistema de gerenciamento de banco de dados específico.
- Na modelagem física são definidos os tipos dos dados e detalhes como a organização física dos dados, índices, particionamento e outros aspectos de desempenho são considerados.
- O objetivo é otimizar o modelo para uma plataforma específica e garantir um desempenho eficiente do banco de dados.
- É representada através de scripts de criação de banco de dados específicos para o sistema de gerenciamento de banco de dados escolhido.

![modelagem_fisica](imagens/image-2.png)

> Cada tipo de modelagem de dados, desempenha um papel crucial no ciclo de vida do desenvolvimento de banco de dados. A conceitual estabelece os requisitos, a lógica traduz esses requisitos em uma estrutura de dados compreensível e a física finaliza a implementação detalhada no ambiente de banco de dados específico. Cada nível vai aprofundando para o outro, tudo começa no conceito, após aprofundar chegamos a lógica, aprofundando mais um pouco, chegamos a física, que é a fase final, onde o conceito e a lógica são aprofundados de maneira que garanta uma eficiência no gerenciamento do banco de dados. (Linha pensativa: ideia -> projeto detalhado -> obra construída).

## Vantagens da Modelagem de Dados:
- Melhor tomada de decisões;
- Maior eficiência operacional;
- Melhorias na qualidade dos dados;