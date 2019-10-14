### API para consulta do documento:

|Método| Rota|Descrição|
|---|---|---|
|POST|`/document/consult`|Permite a criação de uma nova consulta ao documento|
|GET|`/document/consult/<id>`|Retorna a consulta ao documento a partir do id informado|
|GET|`/document/consult`|Retorna a última consulta ao documento realizada|

### API para movimentação financeira do documento:

|Método| Rota|Descrição|
|---|---|---|
|POST|`/document/movement`|Permite a criação de uma nova movimentação financeira|
|GET|`/document/movement/<id>`|Retorna a movimentação financeira a partir do id informado|
|GET|`/document/movement`|Retorna todas as movimentações financeiras cadastradas|

### API para registro de compra com cartão de crédito vinculado ao documento:

|Método| Rota|Descrição|
|---|---|---|
|POST|`/document/acquisition`|Permite a criação de um novo registro de compra|
|GET|`/document/acquisition/<id>`|Retorna o registro de compra a partir do id informado|
|GET|`/document/acquisition`|Retorna o último registro de compra vinculado ao documento|