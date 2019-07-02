# Exemplo
Nessa seção será apresentado um passo a passo da configuração de uma rede mesh Bluetooth hipotética. Para maiores informações sobre os comandos, pode ser utilizada a flag ```--help```.

## Requisitos
Para que esse tutorial funcione é necessário que o procedimento de [instalação]() tenha sido realizado. Os comandos devem ser executados em um terminal dentro da pasta da ferramenta. Em sistemas Windows, os comandos devem ser executados no prompt de comando. 

## 1º Passo
O primeiro passo é criar uma rede, para isso será executado o comando a seguir:
```
python3 bluebees net new --name net-test
```
A primeira palavra ```python3``` é utilizada para executar executar um pacote do Python3 (no Windows é utilizado ```python```). A palavra ```bluebees``` representa o pacote que será executado, no nosso caso é o nome da ferramenta: ```bluebees```. A palavra ```net```, representa que o comando será executado no contexto "rede". A palavra ```new```, indica que uma nova rede será criada. A flag ```--name``` é utilizada para indicar que a próxima palavra será o nome da rede que será criada. Assim, esse comando criará uma nova rede com o nome ```net-test```.

## 2º Passo
O primeiro passo é criar uma aplicação, para isso será executado o comando a seguir:
```
python3 bluebees app new --name app-test --network net-test
```
A palavra ```app```, representa que o comando será executado no contexto "aplicação". A palavra ```new```, indica que uma nova aplicação será criada. A flag ```--name``` é utilizada para indicar que a próxima palavra será o nome da aplicação que será criada. A flag ```--network``` é utilizada para indicar que a próxima palavra será o nome da rede que estará associada a aplicação. Assim, esse comando criará uma nova aplicação com o nome ```app-test```, associada a rede ```net-test```(criada no passo anterior).

## 3º Passo