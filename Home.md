## API Rest

### **Ações**

GET - recupera uma informação

POST - envia uma informação para persistir

PUT - envia uma informação para ser alterada

DELETE - indica a remoção de uma informação

***

### **Formato da URL**

_Recupera todas as entidades_

Método: GET

URL: http://{servidor}/api/{entidade}

_Operações sobre uma entidade_

Métodos: 

GET - recuperar uma instância da entidade

POST - criar uma nova instância da entidade

PUT - alterar uma instância da entidade. Parte do princípio que os dados enviados pelo cliente já são os novos dados

DELETE - remove uma entidade

URL: http://{servidor}/api/{entidade}/{id}

_Operação sobre todas as entidades válidas_

Métodos: GET, POST, PUT e DELETE

URL: http://{servidor}/api/{entidade}/{ação}

* De acordo com o método usado, irá representar respectivamente recuperar, criar, alterar e remover

_Operação sobre uma entidade em particular_

Métodos: GET, POST, PUT e DELETE

URL: http://{servidor}/api/{entidade}/ação/{id}