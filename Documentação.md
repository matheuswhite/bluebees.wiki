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

* [core](https://github.com/matheuswhite/bluebees/wiki/core_ptbr)
* [net](https://github.com/matheuswhite/bluebees/wiki/net_ptbr)
* [app](https://github.com/matheuswhite/bluebees/wiki/app_ptbr)
* [node](https://github.com/matheuswhite/bluebees/wiki/node_ptbr)
* [device](https://github.com/matheuswhite/bluebees/wiki/device_ptbr)

## Templates

## Arquivo de configuração
