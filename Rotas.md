## API

Em todas as rotas, INSERT_KEY deve ser igual ao definido em [Instalação e execução](../wiki/Instalação-e-execução).

### /insert
Para inserir dados utilize a rota e adicione o dado que se deseja inserir no seguinte formato:

/insert?key=INSERT_KEY&json=<json contendo os dados da notícia>

Caso a inserção seja realizada com sucesso será retornado o id do dado no banco, caso contrário será retornada uma mensagem de erro. Ambos os retornos são em formato string.

### /update
Para atualizar um dado do banco utilize a rota e adicione o dado que se deseja atualizar no seguinte formato:

/update?key=INSERT_KEY&index=\<id do dado que se deseja atualizar\>&field=<atributo do dado que se deseja alterar>&content=<novo conteúdo do atributo selecionado>

Caso a atualização seja realizada com sucesso será mostrado o dado atualizado em formato JSON, caso contrário será retornada uma mensagem de erro em formato string.

### /delete
Para apagar um dado do banco utilize a rota e adicione o id do dado que deseja apagar no seguinte formato:

/delete?key=INSERT_KEY&index=\<id do dado que se deseja apagar\>

Caso a deleção seja realizada será retornada uma mensagem de sucesso, caso contrário será retornada uma mensagem de erro. Ambos são retornados em formato string.

### /retrieve

A rota '/retrieve' retornará todos os dados armazenados no banco em formato JSON, caso queira filtrar os dados adicione ao fim da rota '?' e os filtros desejados separados pelo caractere '&', os filtros possíveis são:

* title=\<prefixo>
* coutry=\<prefixo>
* region=\<prefixo>
* disease=\<prefixo>
* hour=\<limite inferior>
* day=\<limite inferior>
* month=\<limite inferior>
* year=\<limite inferior>

Os filtros que utilizam \<prefixo> limitam os resultado somente aos dados que contém no prefixo do campo especificado o valor desejado. O valor desejado é indicado por uma sequencia de caracteres que substitui \<prefixo>.

Os filtros que utilizam \<limite inferior> limitam os reultados somente aos dados que contém um valor maior ou igual ao desejado no campo especificado. O valor desejado é indicado por um inteiro que substitui \<limite inferior>.

Os campos 'hour', 'day', 'month' e 'year' são referentes ao momento da última modificação no dado no banco. Limitam, na ordem, por 'year', 'month', 'day' e 'hour'. Por exemplo, informar um mês sem informar o ano não terá efeito.
