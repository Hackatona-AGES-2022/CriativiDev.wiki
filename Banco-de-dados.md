Para o banco de dados do projeto, optou-se por utilizar uma instância do banco de dados relacional PostgreSQL, já que esta era uma ferramenta conhecida por parte dos integrantes do grupo.

Para isso, em primeiro lugar foi feita a modelagem lógica do banco de dados do projeto, que pode ser vista na imagem abaixo:

<img src="./images/modelagem-logica.png" width="600">


## Implementação

# Knex

Para a interação com o banco de dados, optou-se por utilizar o Knex como query builder, de forma a tornar o código menos dependente de um banco de dados específico e a facilitar as consultas e alterações no esquema do banco de dados.

