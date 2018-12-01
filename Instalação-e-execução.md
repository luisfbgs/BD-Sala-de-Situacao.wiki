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
python server/main.py
```

Nas próximas execuções será necessário executar somente os dois últimos comandos com o terminal aberto no diretório ..BD-Sala-de-Situacao.