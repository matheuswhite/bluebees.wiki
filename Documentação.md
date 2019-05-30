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
Para instalar a versão mais nova do Bluebees, é preciso clonar o repositório da branch master. Caso uma versão mais antiga for necessária, é possível alterar a branch atual para uma das tags disponível. As tags representam as versões do Blueebees.
```shell
git clone https://github.com/matheuswhite/bluebees.git
```

Após ter o repositório disponível localmente, é necessário instalar as dependências, através do pip3. Para isto, utilize os seguintes comandos:
```shell
cd bluebees
pip3 install -r requirements.txt
```
Após a execução dos comandos acima, a ferramenta Bluebees estará pronta para executar.

# Uso
A utilização desta ferramenta é feita através de comandos no terminal (prompt de comando, no Windows). Estes comandos possuem o seguinte formato:
```
(UNIX)
python3 bluesbees.py [MODULE] [COMMAND] [ARGS]
(Windows)
python bluesbees.py [MODULE] [COMMAND] [ARGS]
```
Se o sistema operacional utilizado for do tipo UNIX, então o comando deve seguir o primeiro formato. Caso o sistema operacional utilizado for Windows, então o comando deve seguir o segundo formato. 

As partes do comando entre colchetes são variáveis. Isto é, dependendo do contexto estas partes terão valores diferentes. A parte `[MODULE]` representa os módulos da ferramenta. Os módulos existentes são: core, net, app, node e device. Estes módulos são descritos na seção **Módulos**. `[COMMAND]` representa os comandos disponíveis em cada módulo. `[ARGS]` representa os argumentos e opções dos comandos. Para obter mais informações acerca dos módulos e comandos dos módulos pode-se utilizar a flag `--help` ao final do comando.

## Módulos
### core
Este módulo é o "coração" da ferramenta. Sem ele a ferramenta não conseguiria executar suas principais funções. Este módulo contém somente um comando, o comando `run`. Este comando é responsável por iniciar características fundamentais da ferramenta. Alguns comandos de outros módulos necessitam que este comando esteja executando concorrentemente, para funcionar corretamente. Esta dependência estará marcada, nesta documentação, como: `[CORE REQUIRED]`. O comando `run` deve ser executado em um terminal separado, pois sua execução não tem fim. Para encerrar a execução desse comando deve-se pressionar Ctrl+C (no terminal que este está executando). O formato do comando é o seguinte:
```shell
python3 bluebees.py core run
python bluebees.py core run
```

### net
O módulo network é responsável pelo gerenciamento das redes mesh bluetooth da ferramenta. Este módulo é representado por `net` e possui os seguintes comandos:

### *new*
Este comando cria uma nova rede mesh bluetooth. Este comando é necessário para a criação de aplicações e nós. Existe três argumentos possíveis:
* nome: Este argumento é passado após a flag `--name` (ou `-n`). Seu valor definirá o nome da rede que será criada. Caso uma rede com o mesmo nome já exista, então o comando retornará um erro. Este comando é obrigatório (caso o argumento template não for especificado)
* chave: Este argumento é passado após a flag `--key` (out `-k`). Seu valor definirá a chave de rede (NetKey) da rede que será criada. Este argumento é opcional. Se não for especificado, então um valor aleatório será disponibilizado para a chave de rede (NetKey) da rede que será criada. O comando retornará um erro, se já existir uma rede com o valor da chave de rede (NetKey) especificado.
* template: Este argumento é passado após a flag `--template` (ou `-t`). O valor especificado deve ser um arquivo de template, para a criação da rede (veja [isto]() para mais informações sobre arquivo de template). As palavras chave utilizada neste arquivo de template são: `name` e `key`. O comando retornará um erro, se:
  * Não existir a palavra-chave `name` no arquivo especificado;
  * Já existir uma rede com o nome especificado no arquivo;
  * Já existir uma rede com a chave especificada no arquivo.
Se a palavra chave `key` não for encontrada no arquivo especificado, então uma chave de rede (NetKey) aleatória será disponibilizada. A utilização deste argumento torna o argumento nome não obrigatório.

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
**NOTA:** Caso o número máximo de redes que podem ser criadas for alcançado, então o comando retornará um erro.

---
### *list*
Este comando lista o nome das redes mesh bluetooth criadas na ferramenta. Caso não existe nenhuma rede na ferramenta, então uma mensagem será mostrada, informando que não existe redes criadas. Este comando não recebe argumentos. Um exemplo do comando é mostrado abaixo:
```shell
(UNIX)
python3 bluebees.py net list
(Windows)
python bluebees.py net list
```

### *info*
Este comando apresenta as informações de uma rede mesh bluetooth criada na ferramenta. O único argumento que este comando recebe é o nome da rede. O nome da rede é passado após a flag `--name` (ou `-n`). Se não existir nenhuma rede com o nome especificado, então o comando retornará um erro. As informações apresentadas são:
* nome da rede;
* chave de rede (NetKey);
* Índice da chave (Key Index);
* Índex IV (IV Index);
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
### device
### node

## Templates

## Arquivo de configuração
