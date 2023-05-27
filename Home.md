## Por que esse Projeto?
Você ja parou para pensar em quanto tempo você gasta para criar uma interface que garante todas as consistencias necessárias a cada propriedade? E quanto as suas interfaces de API's, como você faria para desenvolver todo o front-end de modo que todo o suporte a solicitações HTTP fosse sólido? E se você optar em desenvolver mais de um projeto distribuido, como faria para ter o mesmo espaço de trabalho? É pensando em tudo isso que o projeto Rucula está sendo desenvolvido. A seguir mostraremos alguns dos conceitos mais importates do projeto Rucula.

## Conceito do Objeto Soft
Como o nome sugere, a criação de objetos no Rucula deve ser leve, pois é inviavel do ponto de vista de consistencias, mensagens e manipulação do propridades, um processo que seja executado em um conjunto de todas as possiveis propriedades.
### A Inicialização dos objetos
Assim que os frames da janela é carregado, também é criado os objetos representantes, esses objetos são iniciados em um estado vazio
### A criação das propriedades
Após a criação dos objetos, as propriedades já estão aptas a serem criadas. Essas propriedades são criadas quando há perda de foco no **input** do usuário, esse evento da inicio a uma serie de verificações e no meio dessas verificações há uma instrução que cria a propriedade em foco no seu devido objeto.

**Nota:** Você deve estar se perguntando, **"Ok, mas se o objeto é criado a cada evento no input, isso não deixa o objeto anemico e com risco de ser enviado com propriedades inexistentes?** A resposta para isse é NÂO! A seguir mostraremos o conceito da **tabela de Dependencia**, que é sem duvidas o que dá sentido para as demais checagens das propriedades. 

## Conceito da Tabela de Dependencia


## O Objeto de configuração
```json
{
  "name": "Frames",
  "urlRoot": "http://localhost:8080/Frame",
  "urlGetAll": "/GetAll",
  "urlGetId": "",
  "type": "crud",
  "frames": [
    {
      "name": "Frame",
      "type": "block",
      "objectDto": "frame",
      "sequence": 0,
      "windowFk": "7890q2wqq",
      "fields": [
        {
          "propertDto": "window",
          "description": "Code Window",
          "information": null,
          "type": "text",
          "maxLength": 10,
          "max": 0,
          "min": 0,
          "requerid": true,
          "disable": false,
          "sequence": 4,
          "frameFk": "18544",
          "id": "1565165"
        },
        {
          "propertDto": "name",
          "description": "Name",
          "information": null,
          "type": "text",
          "maxLength": 40,
          "max": 0,
          "min": 0,
          "requerid": false,
          "disable": false,
          "sequence": 1,
          "frameFk": "18544",
          "id": "5616"
        },
        {
          "propertDto": "type",
          "description": "type",
          "information": null,
          "type": "select",
          "combo":[{"value":1,"representation":"block"},{"value":2,"representation":"line"}],
          "maxLength": 10,
          "max": 0,
          "min": 0,
          "requerid": true,
          "disable": false,
          "sequence": 2,
          "frameFk": "18544",
          "id": "9849849"
        },
        {
          "propertDto": "id",
          "description": "Id",
          "information": null,
          "type": "text",
          "maxLength": 10,
          "max": 0,
          "min": 0,
          "requerid": true,
          "disable": false,
          "sequence": 0,
          "frameFk": "18544",
          "id": "id"
        },
        {
          "propertDto": "sequence",
          "description": "sequence",
          "information": null,
          "type": "number",
          "maxLength": 20,
          "max": 0,
          "min": 0,
          "requerid": true,
          "disable": false,
          "sequence": 3,
          "frameFk": "18544",
          "id": "wddwcw45"
        }
      ],
      "id": "18544"
    },
    {
      "name": "Fields",
      "type": "line",
      "objectDto": "field",
      "sequence": 0,
      "windowFk": "7890q2wqq",
      "fields": [
        {
          "id": "8978",
          "frameFk": "16516",
          "propertDto": "id",
          "description": "id",
          "information": null,
          "type": "text",
          "maxLength": 10,
          "max": 0,
          "min": 0,
          "requerid": true,
          "disable": false,
          "sequence": 1
        },
        {
          "id": "8498",
          "frameFk": "16516",
          "propertDto": "frameFk",
          "description": "frame id",
          "information": null,
          "type": "text",
          "maxLength": 10,
          "max": 0,
          "min": 0,
          "requerid": true,
          "disable": false,
          "sequence": 2
        },
        {
          "id": "5657s",
          "frameFk": "16516",
          "propertDto": "propertDto",
          "description": "propert Dto",
          "information": null,
          "type": "text",
          "maxLength": 30,
          "max": 0,
          "min": 0,
          "requerid": true,
          "disable": false,
          "sequence": 3
        },
        {
          "id": "78978",
          "frameFk": "16516",
          "propertDto": "description",
          "description": "description",
          "information": null,
          "type": "text",
          "maxLength": 30,
          "max": 0,
          "min": 0,
          "requerid": true,
          "disable": false,
          "sequence": 4
        },
        {
          "id": "ewfffe",
          "frameFk": "16516",
          "propertDto": "type",
          "description": "type",
          "information": null,
          "type": "select",
          "combo":[
            {"value":"text","representation":"text"},
            {"value":"number","representation":"number"},
            {"value":"select","representation":"select"},
            {"value":"check","representation":"check"},
            {"value":"radio","representation":"radio"}
          ],
          "maxLength": 10,
          "max": 0,
          "min": 0,
          "requerid": true,
          "disable": false,
          "sequence": 5
        },
        {
          "id": "dwddwf",
          "frameFk": "16516",
          "propertDto": "maxLength",
          "description": "max Length",
          "information": null,
          "type": "number",
          "maxLength": 10,
          "max": 0,
          "min": 0,
          "requerid": true,
          "disable": false,
          "sequence": 6
        },
        {
          "id": "45fscf",
          "frameFk": "16516",
          "propertDto": "max",
          "description": "max",
          "information": null,
          "type": "number",
          "maxLength": 10,
          "max": 0,
          "min": 0,
          "requerid": true,
          "disable": false,
          "sequence": 7
        },
        {
          "id": "efcws",
          "frameFk": "16516",
          "propertDto": "min",
          "description": "min",
          "information": null,
          "type": "number",
          "maxLength": 10,
          "max": 0,
          "min": 0,
          "requerid": true,
          "disable": false,
          "sequence": 8
        },
        {
          "id": "wdefw",
          "frameFk": "16516",
          "propertDto": "requerid",
          "description": "requerid",
          "information": null,
          "type": "checkbox",
          "maxLength": 5,
          "max": 0,
          "min": 0,
          "requerid": true,
          "disable": false,
          "sequence": 9
        },
        {
          "id": "wewdda",
          "frameFk": "16516",
          "propertDto": "disable",
          "description": "disable",
          "information": null,
          "type": "checkbox",
          "maxLength": 5,
          "max": 0,
          "min": 0,
          "requerid": true,
          "disable": false,
          "sequence": 10
        },
        {
          "id": "9dd4d",
          "frameFk": "16516",
          "propertDto": "sequence",
          "description": "sequence",
          "information": null,
          "type": "number",
          "maxLength": 5,
          "max": 0,
          "min": 0,
          "requerid": true,
          "disable": false,
          "sequence": 11
        }

        
      ],
      "id": "16516"
    }
  ],
  "columns": [
    {
      "name": "name",
      "windowFk": "7890q2wqq",
      "id": "name"
    }
  ],
  "columnsGridGet": [
    {
      "parameterUrl": "id",
      "parameterGrid": "id",
      "windowFk": "7890q2wqq",
      "id": "180"
    },
    {
      "parameterUrl": "windowFk",
      "parameterGrid": "windowFk",
      "windowFk": "7890q2wqq",
      "id": "1505"
    }
  ],
  "button": [
    {
      "method": "put",
      "post": "",
      "link": "",
      "icon": "bi bi-wrench",
      "text": "",
      "type": "button",
      "color": "rgb(95 108 246)",
      "target": "",
      "urlrelative": "/window",
      "windowFk": "7890q2wqq",
      "id": "8248"
    },
    {
      "method": "post",
      "post": "",
      "link": "",
      "icon": "bi bi-save",
      "text": "",
      "type": "button",
      "color": "rgb(95 152 246)",
      "target": "",
      "urlrelative": "/window",
      "windowFk": "7890q2wqq",
      "id": "8418"
    },
    {
      "method": "delete",
      "post": "",
      "link": "",
      "icon": "bi bi-trash3",
      "text": "",
      "type": "button",
      "color": "rgb(246 95 95)",
      "target": "",
      "urlrelative": "/window",
      "windowFk": "7890q2wqq",
      "id": "er43"
    }
  ],
  "joinChield": [{"key":"","value":"field"}],
  "id": "7890q2wqq"
}
```


