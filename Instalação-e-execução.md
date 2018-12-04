## Requisitos
Primeiramente baixe e instale o MongoDB e o Python3

MongoDB: https://docs.mongodb.com/manual/installation/

Python3

## Execução
Execute os comandos abaixo no terminal:

```bash
git clone https://github.com/luisfbgs/BD-Sala-de-Situacao
cd BD-Sala-de-Situacao
pip install -r requirements.txt
mkdir sala_db
mongod --dbpath sala_db
export INSERT_KEY=<senha necessária para inserir e atualizar dados no banco>
python server/main.py
```

A INSERT_KEY pode ser definida com qualquer cadeia de caracteres.

Nas próximas execuções será necessário executar somente os três últimos comandos com o terminal aberto no diretório ..BD-Sala-de-Situacao.

A API e a UI poderão ser acessadas por requisições HTTP através de rotas adicionadas ao fim do endereço 'localhost:5000'. Como definido em [rotas](../wiki/Rotas).