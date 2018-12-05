# Bem-vindo à wiki do BD-Sala-de-Situacao!

Esse sistema foi desenvolvido como um banco de dados online para guardar notícias relacionadas à doenças para a Sala de Situação do CENTEIAS da Faculdade de Saúde da UnB.

Foi utilizado mongoDB como SGBD, python3 como linguagem de programação e os módulos pymongo e Flask para comunicação com o banco de dados e comunicação via web. Os passos para instalação são descritos em [instalação e execução](../wiki/instalação-e-execução).

O sistema é dividido em duas partes principais a API e a UI.

## API
Foi definida uma interface para comunicação com o banco de dados num formato amigável para máquinas. É feito via HTTP por URLs, o padrão é detalhado em [Rotas](../wiki/Rotas). Os principais usuários são outros Sistemas de Informação que queiram interagir com o banco de dados.

## UI
Para interação num formato mais amigável para pessoas fizemos a [UI](../wiki/Interface-do-usu%C3%A1rio).