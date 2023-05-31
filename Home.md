## Por que esse Projeto?
Você ja parou para pensar em quanto tempo você gasta para criar uma interface que garante todas as consistencias necessárias a cada propriedade? E quanto a suas interfaces de API's, como você faria para desenvolver todo o front-end de modo que todo o suporte a solicitações HTTP fosse sólido? E se você optar em desenvolver mais de um projeto distribuido, como faria para ter o mesmo espaço de trabalho? É pensando em tudo isso que o projeto Rucula está sendo desenvolvido. A seguir mostraremos alguns dos conceitos mais importates do projeto Rucula.

## O Conceito de Janelas 🗔
No Rucula, tudo que é relacionado a interface de usuário está dentro de uma Janela. Essas Janelas são o bloco pai e é dentro delas que haverá os menores blocos de construção, chamados de frames.

#### Os Frames 🏖️🏝️🏜️
Os Frames são a representação gráfica dos objetos. Assim como os objetos contém nome, propriedades, tipos e  cardinalidade, os Frames também.  

Os nomes dos objetos equivalem ao nome do Frame, as propriedades dos objetos representam os componentes inputs do Frame, os tipos das propriedades dos objetos nos Frames são representados como textos, números, rádio buttons, checkbox e lista de seleção, por fim a cardinalidade é o que indica se o Frame é estático "1-1" ou se ele é dinâmico "1-1*n".

## Conceito de Objeto Soft 🧩
Como o nome sugere, a criação de objetos no Rucula deve ser leve, pois é inviavel do ponto de vista de consistencias, mensagens e manipulação de propridades, um processo que seja executado em um conjunto de todas as possiveis propriedades.
### A Inicialização dos objetos 🐣🥚
Assim que os frames da janela é carregado, também é criado os objetos representantes, esses objetos são iniciados em um estado vazio
### A criação das propriedades
Após a criação dos objetos, as propriedades já estão aptas a serem criadas. Essas propriedades são criadas quando há perda de foco no **input** do usuário, esse evento da inicio a uma serie de verificações e no meio dessas verificações há uma instrução que cria a propriedade em foco no seu devido objeto.

**Nota:** Você deve estar se perguntando, **"Ok, mas se o objeto é criado a cada evento no input, isso não deixa o objeto anemico e com risco de ser enviado com propriedades inexistentes?** A resposta para isso é NÂO! A seguir mostraremos o conceito da **tabela de Dependencia**, que é sem duvidas o que dá sentido para as demais checagens das propriedades. 

## Conceito da Tabela de Dependência ⛔🔒 ✅🔓
Manter o controle sobre as propriedades de uma janela deve ser uma tarefa obrigatória e isso deve ser consistente. A tabela de dependência fornece tudo que é necessário para o correto funcionamento de cada input na janela.

**Nota:Além da tabela de dependência que mantém todas as dependências a serem resolvidas, por baixo dos panos também existe uma lista dependências não resolvidas, essa lista é um ponteiro para a tabela, e ela auxilia na performance dos inputs não resolvidas.**

### A Criação e o Estado Inicial 
Criado antes da criação dos elementos DOM, a tabela segue um critério que define um padrão chave valor, cada chave representa um input e cada valor representa a dependência a ser resolvida e a dependência resolvida.

##### O Padrão Chave/Valor e Suas Representações Lógicas

O padrão chave/valor não é simplesmente qualquer Representação alfanumérica, dentro dele existem partes lógicas que possuem significados mais específicos, vejamos:

Antes de começar, vamos imaginar que vamos criar uma tela simples para cadastro de Usuários a partir de um objeto chamado Usuario, esse objeto conterá três prioridades,  id, nome e idade, abaixo temos as seguintes definições para as propriedades.

|Propriedade|obrigatório|Max Len|Min|Max|
|-----------|-----------|-------|---|---|
|id         |Sim        |32     |
|nome|sim|50|
|idade|sim| 3|18|80|

Com essas definições, a rotina da tabela de dependência cria uma linha de dependência para cada propriedade, no final de tudo teríamos algo no seguinte modelo:
|Chave|Valor|
|-----|-----|
|Usuário.id. | 1,2:32,.|
|Usuario.nome. | 1,2:50,.|
|Usuário.idade. |1,2:2,3:18,4:80,.|

#### As partes lógicas da Chave

As chaves são construídas a partir de três partes lógicas, [Objeto.Propriedade.Linha].
Isso pode mudar com base nas cardinalidade  1 - 1 e 1 - 1*N

|Objeto|Propriedade|Linha|
|-|-|-|
|Usuário|id||
|Usuário|nome||
|Usuário|idade||

**Nota**: Não há linha, logo o objeto é de 1 - 1

#### As Partes Lógicas do Valor

É aqui que é controlado as dependências que devem ser resolvidas. Cada dependência tem um número, atualmente existem 5 tipos possíveis de dependência para as propriedades.

|Dependência|Descrição|
|-|-|
|1|Obrigatório|
|2|Quantidade máxima de caracteres|
|3|Número máximo|
|4|Número Mínimo|
|5|Expressão Regular|

Os tipos de dependência por si só não são relevantes, para que eles possam trazer significado para as propriedades é necessário que haja algum valor de parâmetro que auxilie na dependência, esses valores são adicionados depois do número da dependência, além disso é importante saber que o que separa o código da dependência com o parâmetro de valor é o separador ":".

Vamos ao exemplo: Como vimos anteriormente, temos nosso objetivo Usuário, nele temos três prioridades, id, nome e idade, agora, como a tabela de dependência de comportaria para as seguintes premissas:

1- id é obrigatório
2- id deve ter no máximo 32 caracteres

1- idade é obrigatória
2- idade deve ter no máximo 2 caracteres
3- idade deve ser um número de no mínimo 18
4- idade deve ser um número de no máximo 80

Os modelos chave/valor são: 
Usuário.id. 1,2:32 e Usuário.idade 1,2:2,3:18,4:80

### O Declinio das Dependêcias📉
Como citado anteriormente, além da tabela de dependência, existe uma lista de dependências não resolvidas. Essas dependências são criadas, removidas  e alteradas a cada interação com o usuário.
Isso que dizer que no início da Janela, quase todos, senão todos os inputs do usuário estarão como com dependência e a cada evento foco, estarão prontos para saírem da lista de **Dependências não Resolvidas**.

## O mediator HTTP 💻📡
Além da criação e manipulação dos componentes da interface de usuário, o projeto Rucula também presta suporte a solicitações HTTP. O projeto Rucula é isso, suporte fron-end e back-end.

### As operações CRUD e os Links de Suporte





