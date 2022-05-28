### **Backend**

## Definições de linguagem e bibliotecas
* Linguagem: TypeScript
* Frameworks: Express e Node.

## Módulos do Sistema:
* **Routes**: Arquivos possuem o nome do serviço que será disponibilizado. Nele ficam registrados os endpointes da aplicação, ou seja, os caminhos após o endereço do servidor como `/user/` e qual o tipo de chamada o endereço irá receber `GET` ou `POST`.
* **Services**: Nesta pasta ficam os arquivos que validam nossas regras de negócio, utilizando o **repository** para fornecer os dados do banco e realizar as validações.
* **Repository**: Todos os arquivos aqui fazem as chamadas ao banco de dados através das **models** passando os parâmetros adequados para as funções desejadas.
* **Models**: Nesta pasta estão todas as representações das tabelas do nosso banco de dados, mas de uma forma com que possamos trabalhar facilmente no código: classes. Os dados são recuperados do banco e convertidos para as classes criadas.

Documentação da API da aplicação: https://documenter.getpostman.com/view/12268975/Uz5CLHcb



### **Frontend**
## Definições de linguagem e bibliotecas
* Linguagem: JavaScript.
* Biblioteca: React.

## Módulos do Sistema

**Estrutura de pacotes do sistema**

O sistema foi dividido em `camadas`:

* **Components (**`átomo`): Na química, os átomos são os blocos de construção básicos da matéria. Assim, os átomos das nossas interfaces servem como os blocos de construção fundamentais que compõem todas as nossas interfaces de usuário. Esses átomos incluem elementos básicos como labels, inputs, botões etc., sendo a parte mais genérica e reutilizável da interface do usuário. Não contém regra de negócio.
* **Containers (**`molécula`): Na química, moléculas são grupos de átomos ligados entre si que assumem novas propriedades. Nas interfaces, as moléculas são grupos simples de elementos da interface do usuário funcionando como uma unidade. Por exemplo, um label de formulário, um input de pesquisa e um botão podem se unir para criar uma molécula de formulário de pesquisa. É a parte responsável por agrupar componentes que serão utilizados em uma tela. Contém regra de negócio/lógica.
* **Screens (**`organismo`): Organismos são componentes de IU complexos, compostos por grupos de moléculas e/ou átomos e/ou outros organismos. Esses organismos formam seções distintas de uma interface. Responsável pela a apresentação dos containers e interage com a navegação entre as telas. Possui pouca lógica/regra de negócio (menos do que o container). Onde são feitas as requisições pra API, geralmente.