# Sumário
- [Introdução](https://github.com/matheuswhite/bluebees/wiki/Documenta%C3%A7%C3%A3o#introdu%C3%A7%C3%A3o)
- [Instalação](https://github.com/matheuswhite/bluebees/wiki/Documenta%C3%A7%C3%A3o#instala%C3%A7%C3%A3o)
- [Uso](https://github.com/matheuswhite/bluebees/wiki/Documenta%C3%A7%C3%A3o#uso)
  - [Módulos](https://github.com/matheuswhite/bluebees/wiki/Documenta%C3%A7%C3%A3o#m%C3%B3dulos)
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

As partes do comando entre colchetes são variáveis. Isto é, dependendo do contexto estas partes terão valores diferentes. A parte `[MODULE]` representa os módulos da ferramenta. Os módulos existentes são: network, application, node e device. Estes módulos são descritos na seção **Módulos**. `[COMMAND]` representa os comandos disponíveis em cada módulo. `[ARGS]` representa os argumentos e opções dos comandos. Para obter mais informações acerca dos módulos e comandos dos módulos pode-se utilizar a flag `--help` ao final do comando.

## Módulos
### Core
Este módulo é o "coração" da ferramenta. Sem ele a ferramenta não conseguiria executar suas principais funções. Este módulo contém somente um comando, o comando `run`. Este comando é responsável por iniciar características fundamentais da ferramenta. Alguns comandos de outros módulos necessitam que este comando esteja executando concorrentemente, para funcionar corretamente. Esta dependência estará marcada, nesta documentação, como: `[CORE REQUIRED]`. O comando `run` deve ser executado em um terminal separado, pois sua execução não tem fim. Para encerrar a execução desse comando deve-se pressionar Ctrl+C (no terminal que este está executando). O formato do comando é o seguinte:
```shell
python3 bluebees.py core run
python bluebees.py core run
```

### Network
### Application
### Node
### Device

## Templates

## Arquivo de configuração
