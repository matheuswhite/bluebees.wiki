# Sumário
- [Introdução](https://github.com/matheuswhite/bluebees/wiki/Documenta%C3%A7%C3%A3o#introdu%C3%A7%C3%A3o)
- [Instalação](https://github.com/matheuswhite/bluebees/wiki/Documenta%C3%A7%C3%A3o#instala%C3%A7%C3%A3o)
- [Uso](https://github.com/matheuswhite/bluebees/wiki/Documenta%C3%A7%C3%A3o#uso)
  - [Módulos](https://github.com/matheuswhite/bluebees/wiki/Documenta%C3%A7%C3%A3o#m%C3%B3dulos)
    * [core](https://github.com/matheuswhite/bluebees/wiki/Documenta%C3%A7%C3%A3o#core)
    * [net](https://github.com/matheuswhite/bluebees/wiki/Documenta%C3%A7%C3%A3o#net)
    * [app](https://github.com/matheuswhite/bluebees/wiki/Documenta%C3%A7%C3%A3o#app)
    * [device](https://github.com/matheuswhite/bluebees/wiki/Documenta%C3%A7%C3%A3o#device)
    * [node](https://github.com/matheuswhite/bluebees/wiki/Documenta%C3%A7%C3%A3o#node)
  - [Templates](https://github.com/matheuswhite/bluebees/wiki/Documenta%C3%A7%C3%A3o#templates)
  - [Arquivo de Configuração](https://github.com/matheuswhite/bluebees/wiki/Documenta%C3%A7%C3%A3o#arquivo-de-configura%C3%A7%C3%A3o)

# Introdução
Esta ferramenta tem como propósito auxiliar o provisionamento e a configuração de redes mesh Bluetooth. As próximas seções mostrarão como instalar e utilizar esta ferramenta.

# Instalação
Para instalar a versão mais nova do **Bluebees**, é preciso clonar o repositório da _branch_ master ou baixar o último _release_. Também é possivel baixar _releases_ mais antigos.
```shell
git clone https://github.com/matheuswhite/bluebees.git
```

Após ter o repositório disponível localmente, é necessário instalar as dependências, através do `pip3`. Para isto, utilize os seguintes comandos:
```shell
cd bluebees
pip3 install -r requirements.txt
```
Após a execução dos comandos acima, a ferramenta **Bluebees** estará pronta para executar.

# Uso
A utilização desta ferramenta é feita através de comandos no terminal (prompt de comando, no Windows). Estes comandos possuem o seguinte formato:
```
(UNIX)
python3 bluesbees.py [MODULE] [COMMAND] [ARGS]
(Windows)
python bluesbees.py [MODULE] [COMMAND] [ARGS]
```
Se o sistema operacional utilizado for do tipo **UNIX**, então o comando deve seguir o primeiro formato. Caso o sistema operacional utilizado for **Windows**, então o comando deve seguir o segundo formato.

As partes do comando entre colchetes são variáveis. Isto é, dependendo do contexto estas partes terão valores diferentes. A parte `[MODULE]` representa os módulos da ferramenta. Os módulos existentes são: `core`, `net`, `app`, `node` e `device`. Estes módulos são descritos na seção **Módulos**. `[COMMAND]` representa os comandos disponíveis em cada módulo. `[ARGS]` representa os argumentos e opções dos comandos. Para obter mais informações acerca dos módulos e comandos dos módulos pode-se utilizar a flag `--help` ao final do comando.

## Módulos
### core

Este módulo é o "coração" da ferramenta. Sem ele a ferramenta não conseguiria executar suas principais funções. Este módulo contém somente um comando, o comando `run`. Este comando é responsável por iniciar características fundamentais da ferramenta. Alguns comandos de outros módulos necessitam que este comando esteja executando concorrentemente, para funcionar corretamente. Esta dependência estará marcada, nesta documentação, como: `[CORE REQUIRED]`. O comando `run` deve ser executado em um terminal separado, pois sua execução não tem fim. Para encerrar a execução desse comando deve-se pressionar `Ctrl+C` (no terminal que o comando está executando). Esse comando possui dois argumentos opcionais. O primeiro argumento é para indicar a porta serial, no qual o Dongle está conectado. Este argumento é passado através da flag `--port` (ou `-p`). O outro argumento desse comando é o baudrate do Dongle. O valor padrão do baudrate do Dongle e do argumento são 115200. O valor deste argumento é passado através da flag `--baudrate` (ou `-b`). Alguns exemplos deste comando são mostrados a seguir:

```shell
(UNIX)
python3 bluebees.py core run
python3 bluebees.py core run --port /dev/ttyACM1
python3 bluebees.py core run --port /dev/ttyACM1 -b 9600
(Windows)
python bluebees.py core run
python bluebees.py core run --port COM3
python bluebees.py core run --port COM3 -b 9600
```

### net
O módulo `net` é responsável pelo gerenciamento das redes mesh bluetooth da ferramenta. Este módulo possui os seguintes comandos:

### *new*

Este comando cria uma nova rede mesh bluetooth. Este comando é necessário para a criação de aplicações e nós. Existe três argumentos possíveis:
* **nome**: Este argumento é passado após a flag `--name` (ou `-n`). Seu valor definirá o nome da rede que será criada. Caso uma rede com o mesmo nome já exista, então o comando retornará um erro. Este argumento é obrigatório (caso o argumento template não for especificado)
* **chave**: Este argumento é passado após a flag `--key` (ou `-k`). Seu valor definirá a chave de rede (_NetKey_) da rede que será criada. Este argumento é opcional. Se não for especificado, então um valor aleatório será disponibilizado para a chave de rede (_NetKey_) da rede que será criada. Esse argumento deve ser uma _hexstring_, contendo 16 bytes. Uma _hexstring_ é um valor hexadecimal no formato de string, sendo que cada par de caracteres representam um byte. O comando retornará um erro, se já existir uma rede com o mesmo valor da chave de rede (_NetKey_) especificado.
* **template**: Este argumento é passado após a flag `--template` (ou `-t`). O valor especificado deve ser um arquivo de template, para a criação da rede (veja [isto](https://github.com/matheuswhite/bluebees/wiki/Documenta%C3%A7%C3%A3o#templates) para mais informações sobre _arquivo de template_). As palavras chave utilizada neste arquivo de template são: `name` (representando o nome da aplicação) e `key` (representando a chave de rede). O comando retornará um erro, se:
  * Não existir a palavra-chave `name` no arquivo especificado;
  * Já existir uma rede com o nome especificado no arquivo;
  * Já existir uma rede com a chave especificada no arquivo.

Se a palavra chave `key` não for encontrada no arquivo especificado, então uma chave de rede (_NetKey_) aleatória será disponibilizada. A utilização deste argumento torna o argumento nome não obrigatório.

Alguns exemplos deste comando são mostrados abaixo:
```shell
(UNIX)
python3 bluebees.py net new --name rede-test
python3 bluebees.py net new --name rede-test --key 123456789012345678901234567890aa
python3 bluebees.py net new --template rede_template.yml
(Windows)
python bluebees.py net new --name rede-test
python bluebees.py net new --name rede-test --key 123456789012345678901234567890aa
python bluebees.py net new --template rede_template.yml
```
---
**NOTA:** Caso o número máximo de redes, que podem ser criadas, for alcançado, então o comando retornará um erro.

---
### *list*
Este comando lista o nome das redes mesh bluetooth criadas na ferramenta. Caso não exista nenhuma rede criada na ferramenta, então uma mensagem será mostrada, informando que não existe redes criadas. Este comando não recebe argumentos. Um exemplo do comando é mostrado abaixo:
```shell
(UNIX)
python3 bluebees.py net list
(Windows)
python bluebees.py net list
```

### *info*
Este comando apresenta as informações de uma rede mesh bluetooth criada na ferramenta. O único argumento que este comando recebe é o nome da rede. O nome da rede é passado após a flag `--name` (ou `-n`). Se não existir nenhuma rede com o nome especificado, então o comando retornará um erro. As informações apresentadas são:
* Nome da rede;
* Chave de rede (_NetKey_);
* Índice da chave (_NetKey Index_);
* Índex IV (_IV Index_);
* Uma lista com o nome das aplicações cadastradas nesta rede;
* Uma lista com o nome dos nós cadastrados nesta rede.

Um exemplo do comando é mostrado abaixo:
```shell
(UNIX)
python3 bluebees.py net info -n rede-test
(Windows)
python bluebees.py net info -n rede-test
```

### app
O módulo `app` é responsável pelo gerenciamento das aplicações dentro das redes mesh bluetooth. Este módulo possui os seguintes comandos:

### *new*

Este comando cria uma nova aplicação associada à uma rede mesh bluetooth. Existe quatro argumentos possíveis:
* **nome**: Este argumento é passado após a flag `--name` (ou `-n`). Seu valor definirá o nome da aplicação que será criada. Caso uma aplicação com o mesmo nome já exista, então o comando retornará um erro. Este argumento é obrigatório (caso o argumento template não for especificado)
* **rede**: Este argumento é passado após a flag `--network` (ou `-w`). Seu valor definirá o nome da rede, na qual a aplicação será cadastrada. Caso não exista uma rede com o nome especificado, então o comando retornará um erro. Este argumento é obrigatório (caso o argumento template não for especificado)
* **chave**: Este argumento é passado após a flag `--key` (ou `-k`). Seu valor definirá a chave de aplicação (_AppKey_) da aplicação que será criada. Este argumento é opcional. Se não for especificado, então um valor aleatório será disponibilizado para a chave de aplicação (_AppKey_) da aplicação que será criada. Esse argumento deve ser uma _hexstring_, contendo 16 bytes. Uma _hexstring_ é um valor hexadecimal no formato de string, sendo que cada par de caracteres representam um byte. O comando retornará um erro, se já existir uma aplicação com o mesmo valor da chave de aplicação (_AppKey_) especificado.
* **template**: Este argumento é passado após a flag `--template` (ou `-t`). O valor especificado deve ser um arquivo de template, para a criação da aplicação (veja [isto](https://github.com/matheuswhite/bluebees/wiki/Documenta%C3%A7%C3%A3o#templates) para mais informações sobre _arquivo de template_). As palavras chave utilizada neste arquivo de template são: `name` (representando o nome da aplicação), `network` (representando o nome da rede, na qual a aplicação será cadrastrada) e `key` (representando a chave de aplicação). O comando retornará um erro, se:
  * Não existir a palavra-chave `name` no arquivo especificado;
  * Não existir a palavra-chave `network` no arquivo especificado;
  * Já existir uma aplicação com o nome especificado no arquivo;
  * Não existir uma rede com o nome especificado no arquivo;
  * Já existir uma aplicação com a chave especificada no arquivo.

Se a palavra chave `key` não for encontrada no arquivo especificado, então uma chave de aplicação (_AppKey_) aleatória será disponibilizada. A utilização do argumento **template** torna os argumentos **nome** e **rede** não obrigatórios.

Alguns exemplos deste comando são mostrados abaixo:
```shell
(UNIX)
python3 bluebees.py app new --name app-test -w rede-test
python3 bluebees.py app new --name app-test -w rede-test --key 123456789012345678901234567890aa
python3 bluebees.py app new --template app_template.yml
(Windows)
python bluebees.py app new --name app-test -w rede-test
python bluebees.py app new --name app-test -w rede-test --key 123456789012345678901234567890aa
python bluebees.py app new --template app_template.yml
```
---
**NOTA:** Caso o número máximo de aplicações, que podem ser criadas, for alcançado, então o comando retornará um erro.

---
### *list*
Este comando lista o nome das aplicações criadas na ferramenta. Caso não exista nenhuma aplicação criada na ferramenta, então uma mensagem será mostrada, informando que não existe aplicações criadas. Este comando não recebe argumentos. Um exemplo do comando é mostrado abaixo:
```shell
(UNIX)
python3 bluebees.py app list
(Windows)
python bluebees.py app list
```

### *info*
Este comando apresenta as informações de uma aplicação criada na ferramenta. O único argumento que este comando recebe é o nome da aplicação. O nome da aplicação é passado após a flag `--name` (ou `-n`). Se não existir nenhuma aplicação com o nome especificado, então o comando retornará um erro. As informações apresentadas são:
* Nome da aplicação;
* Chave de aplicação (_AppKey_);
* Índice da chave (_AppKey Index_);
* Nome da rede, na qual a aplicação está cadastrada;
* Uma lista com o nome dos nós cadastrados nesta aplicação.

Um exemplo do comando é mostrado abaixo:
```shell
(UNIX)
python3 bluebees.py app info -n app-test
(Windows)
python bluebees.py app info -n app-test
```

### device
O módulo `device` é responsável pelos dispositivos não provisionados. Este módulo possui o comando _list_, detalhado a seguir:

### *list*
_**[CORE REQUIRED]**_
Este comando lista o _UUID_ dos dispositivos ativos e ainda não provisionados. Este comando é útil para descobrir o _UUID_ do dispositivo atual na etapa de provisionamento. Esse comando não possui fim e não retorna erro. Deste modo, para encerra-lo é necessário pressionar `Ctrl+C` no terminal que o comando estiver ativo. O formato do comando é demonstrado abaixo:
```
(UNIX)
python3 bluebees.py device list
(Windows)
python bluebees.py device list
```

### node
O módulo `node` é responsável pelo gerenciamento dos nós da rede mesh bluetooth. Este módulo possui os seguintes comandos:

### *new*
_**[CORE REQUIRED]**_
Este comando provisiona um dispositivo. Isto é, adiciona um novo nó na rede apartir de um dispositivo que não está na rede. Existem 5 argumrntos possíveis que este comando pode receber:

* **nome**: Este argumento é passado após a flag `--name` (ou `-n`). Seu valor definirá o nome do nó que será criado. Caso um nó com o mesmo nome já exista, então o comando retornará um erro. Este argumento é obrigatório (caso o argumento template não for especificado)
* **rede**: Este argumento é passado após a flag `--network` (ou `-w`). Seu valor definirá o nome da rede, na qual o nó será cadastrado. Caso não exista uma rede com o nome especificado, então o comando retornará um erro. Este argumento é obrigatório (caso o argumento template não for especificado)
* **UUID**: Este argumento é passado após a flag `--uuid` (ou `-i`). Seu valor definirá o UUID do dispositivo alvo do provisionamento. Este argumento é obrigatorio (caso o argumento template não for especificado). O UUID deve ser passado como uma _hexstring_, contendo no máximo 16 bytes. Uma _hexstring_ é um valor hexadecimal no formato de string, sendo que cada par de caracteres representam um byte. Se o valor do UUID possuir menos de 16 bytes, então a quatidade de bytes que falta para completar os 16 bytes serão preenchidos com `00h`.
* **endereço**: Este argumento é passado após a flag `--address` (ou `-a`). Seu valor definirá o endereço do nó que será criado. Este argumento é opcional. Se não for especificado, então um valor aleatório será disponibilizado para o endereço do nó que será criado. Esse argumento deve ser uma _hexstring_, contendo 2 bytes. Uma _hexstring_ é um valor hexadecimal no formato de string, sendo que cada par de caracteres representam um byte. O comando retornará um erro, se já existir um nó com o mesmo valor do endereço especificado.
* **template**: Este argumento é passado após a flag `--template` (ou `-t`). O valor especificado deve ser um arquivo de template, para a criação da rede (veja [isto](https://github.com/matheuswhite/bluebees/wiki/Documenta%C3%A7%C3%A3o#templates) para mais informações sobre _arquivo de template_). As palavras chave utilizada neste arquivo de template são: `name` (representando o nome do nó), `network` (representando o nome da rede, na qual o nó será cadrastrado), `address` (representando o endereço do nó) e `uuid` (representando o UUID do dispositivo alvo do provisionado). O comando retornará um erro, se:
  * Não existir a palavra-chave `name` no arquivo especificado;
  * Não existir a palavra-chave `network` no arquivo especificado;
  * Não existir a palavra-chave `uuid` no arquivo especificado;
  * Já existir um nó com o nome especificado no arquivo;
  * Não existir uma rede com o nome especificado no arquivo;
  * Já existir um nó com a chave especificada no arquivo.

Se a palavra chave `address` não for encontrada no arquivo especificado, então o endereço do nó será gerado aleatoriamente. A utilização deste argumento torna os argumentos nome e rede não obrigatórios.

O processo de provisionamento é composto por 11 etapas. Em cada etapa, várias tentativas são realizadas para garantir que o provisionamento seja concluído. Entretanto este processo pode falhar. Na presença de erros uma mensagem de erro será mostrada e o comando deverá ser reiniciado.

Alguns exemplos deste comando são mostrados abaixo:
```shell
(UNIX)
python3 bluebees.py node new --name no-test -w rede-test --uuid aabb
python3 bluebees.py node new --name no-test -w rede-test --uuid aabb --key 7aba
python3 bluebees.py node new --template no_template.yml
(Windows)
python bluebees.py node new --name no-test -w rede-test --uuid aabb
python bluebees.py node new --name no-test -w rede-test --uuid aabb --key 7aba
python bluebees.py node new --template no_template.yml
```
---
**NOTA:** Caso o número máximo de nós, que podem ser criadas, for alcançado, então o comando retornará um erro.

---
### *list*
Este comando lista o nome dos nós criados na ferramenta. Caso não exista nenhum nó criado na ferramenta, então uma mensagem será mostrada, informando que não existe nós criados. Este comando não recebe argumentos. Um exemplo do comando é mostrado abaixo:
```shell
(UNIX)
python3 bluebees.py node list
(Windows)
python bluebees.py node list
```

### *info*
Este comando apresenta as informações de um nó criado na ferramenta. O único argumento que este comando recebe é o nome do nó. O nome do nó é passado após a flag `--name` (ou `-n`). Se não existir nenhum nó com o nome especificado, então o comando retornará um erro. As informações apresentadas são:
* Nome da nó;
* Endereço do nó;
* O device UUID do dispositivo;
* Chave de dispositivo (_DevKey_);
* Sequence number (_SEQ number_);
* Nome da rede, na qual o nó está cadastrada;
* Uma lista com o nome das aplicações que o nó está cadastrado.

Um exemplo do comando é mostrado abaixo:
```shell
(UNIX)
python3 bluebees.py node info -n node-test
(Windows)
python bluebees.py node info -n node-test
```

### *send*
_**[CORE REQUIRED]**_

### *req*
_**[CORE REQUIRED]**_

### *config*
_**[CORE REQUIRED]**_

## Templates

## Arquivo de configuração
