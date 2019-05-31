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
Os templates são arquivos que definem regras para a criação de redes, aplicações e nós dentro da ferramenta. O tipo dos arquivos de template são arquivos `YAML` e com a extensão `.yml`. Neste tipo de arquivo exitem as palavras-chave e os valores. As palavras chave representam uma descrição para o dado, enquanto os valores indicam o conteúdo do dado. Para exemplificar, imagine que deseja-se descrever as informações pessoais de um indivíduo. Para isso, é necessário obter: o nome, a idade, o estado civil, o número da identidade, etc (Esta lista são as palavras chave). Deste modo, pessoas diferentes possuem nomes diferentes (Cada nome diferente representa um valor diferente). O arquivo YAML deste exemplo ficaria da seguinte forma:
```YAML
nome: Joaquina
idade: 20
estado_civil: solteira
numero_id: 11259623
```
As palavras antes do dois pontos `:` são as palavras chave, enquanto o conteúdo depois dos dois pontos `:` são os valores.

Nos templates as palavras chave são definidas por cada comando. Os valores de cada palavra chave pode variar. A utilização desses arquivos é útil para paupar tempo na hora de escrever um comando. Assim, para facilitar ainda mais existe alguns caracteres especiais que podem ser utilizados nesses arquivos. O primeiro tipo são os **caracteres especiais aleatórios**. Esses caracteres são substituídos por algum tipo de caracter específico, de forma aleatória. As possíveis formas desses caracteres são:
* `\d`: É substituído por um dígito (na base 10) no intervalo de 0 à 9
* `\h`: É substituido por um dígito (na base 16) no intervalo de 0 à F
* `\c`: É substituido por um caracter da tabela ASCII no intervalo de 0x21 até 0x7e (Caracteres visíveis)
* `\a`: É substituido por uma letra minúscula do alfabelo romano (0x61 até 0x7a na tabela ASCII)
* `\A`: É substituido por uma letra maiúscula do alfabelo romano (0x41 até 0x5a na tabela ASCII)
* `\t`: É substituido por um caracter alfanumérico (Dígitos na base 10, letra maiúscula e minúscula)

Um exemplo deste tipo é mostrado a seguir:
```YAML
nome: lampada\d\d
```
No exemplo acima, um dos possíveis valores para a palavra-chave `nome` é `lampada23`.

O outro tipo de caracter especial são os **caracteres especiais sequenciais**. Estes caracteres são substituídos por um número sequencial dependendo do padrão no qual se encontram. As possíveis formas desses caracteres são:
* `\s`: É substituído por um número sequencial, na base 10.
* `\S`: É substituido por um número sequencial, na base 16.

Um exemplo para ilustrar melhor o uso desse caracter especial. Imagine que o template abaixo é utilizado no comando fictício `ligar`:
```YAML
nome: lampada-\s
```
O comando fictício `ligar` receberá o valor `lampada-0` da palavra-chave `nome` e a ferramenta guardará o padrão `lampada-` com o valor de sequência igual a `1`. Imagine agora que o mesmo comando fictício `ligar` será executando com o template abaixo:
```YAML
nome: lampada-\s
comodo: lampada-\s-sala
```
Agora neste caso o comando fictício `ligar` receberá o valor `lampada-1` da palavra-chave `nome` e receberá o valor `lampada-0-sala` da palavra chave `comodo`. A ferramenta guardará o padrão `lampada-` com o valor de sequência igual a `2` e o padrão `lampada--sala` com o valor de sequência igual a `1`. Como pode ser visto no exemplo, o padrão guardado é igual ao valor com o caracter especial removido.

---
**NOTA**: A utilização de templates com extensão `.yaml` pode causar confusão e incerteza na ferramenta, apesar de ser uma extensão válida para arquivos `YAML`. Assim, é recomendado sempre a extensão `.yml` nos templates.

---
**NOTA**: Os **caracteres especiais sequenciais** não podem ser utilizados em palavras chaves que requisitam uma _hexstring_.

---
**NOTA**: Não é recomendado utilizar mais de um **caracter especial sequencial** em um mesmo valor.

---
## Arquivo de configuração
Os arquivos de configração são utilizados como entrada no comando `config` do módulo `node`. Este tipo de arquivo determina quais configrações devem ser passadas para um determinado nó. Assim como nos templates, os arquivos de configuração são arquivos `YAML` e deve ser utilizado a extensão `.yml`. Neste arquivo existe três regiões, cada uma responsável por um tipo de configuração diferente. O arquivo deve possuir, pelo menos, uma das três regiões. As regiões são:

**1.** Adição de chaves de aplicação (_AppKey_) a um nó;
**2.** Atribuição de endereços de publicação e inscrição à modelos;
**3.** Envios de comandos pós-configração.

A primeira região é composta pela palavra-chave `applications` seguida por uma lista de nomes de aplicações. O nó alvo da configuração será cadastrado em todas as aplicações desta lista. Se uma dessas aplicações não existe então o comando retornará um erro. Um exemplo desta região é mostrado abaixo.
```YAML
applications:
  - luzes-app
  - ventiladores-app
  - eletronicos-app
```

A segunda região é responsável por configurar os endereços nos quais cada modelo (de um determinado nó) irá publicar e de inscrever. Ela começa com a palavra-chave `models` seguida de uma lista de modelos. Em cada um destes modelos é composto pelas seguintes palavras-chave:
* `id`: Esta palavra-chave indica a indentificação do modelo que se deseja configurar. O valor deve ser uma _hexstring_. Esta palavra-chave é obrigatória;
* `publication`: Esta palavra-chave indica o endereço que o modelo irá publicar. O valor deve ser uma _hexstring_. Esta palavra-chave não é obrigatória;
* `subscription`: Esta palavra-chave indica a lista de endereço que o modelo irá se inscrever. O valor deve ser uma lista de _hexstring_ (mesmo que exista somente um endereço). Observe que estes endereços devem ser endereços de grupo. Esta palavra-chave não é obrigatória;
* `application`: Esta palavra-chave indica a aplicação que o modelo estará associado. Caso a aplicação especificada não exista, o comando retornará um erro. Esta palavra-chave é obrigatória.

Um exemplo desta região é mostrado abaixo:
```YAML
models:
  - id: '1000' # generic onoff server
    publication: '6933'
    subscription: ['C933', 'C934']
    application: luzes-app
  - id: '1002' # generic level server
    publication: '6932'
    subscription: ['C935']
    application: eletronicos-app
```

Por último, mas não menos importante, a terceira região responsável por enviar mensagem após as configurações anteriores serem finalizadas. Esta região se inicia com a palavra-chave `post_cmds` e é seguida por uma lista de arquivos de comandos (que serão explicados na próxima subseção). Um exemplo desta região é mostrado a seguir:
```YAML
post_cmds:
  - lugar_luzes.yml
  - desligar_eletronicos.yml
  - definir_temperatura.yml
```

---
**NOTA**: Em todos os casos, o elemento utilizado é sempre o primário.

---
**NOTA**: A utilização de arquivos de configuração com extensão `.yaml` pode causar confusão e incerteza na ferramenta, apesar de ser uma extensão válida para arquivos `YAML`. Assim, é recomendado sempre a extensão `.yml` nos arquivos de configuração.

---

### Arquivos de comandos
Os arquivos de configuração são responsáveis por enviar mensagens após a configuração. Estes arquivos também são arquivos `YAML` e com a extensão `.yml`. Todos os arquivos de comandos iniciam com a palavra-chave `commands` seguidos por uma lista de comandos. Cada comando possui as seguintes palavras-chave:
* `opcode`: Esta palavra-chave especifica o opcode do comando que será enviado. O valor esperado é uma _hexstring_. Esta palavra-chave é obrigatória;
* `parameters`: Esta palavra-chave especifica os parametros do comando que será enviado. O valor esperado é uma _hexstring_. Esta palavra-chave é obrigatória;
* `application`: Esta palavra-chave indica qual será aplicação utilizada para enviar o comando. Caso a aplicação indicada não exista, então o comando retornará um erro. Esta palavra-chave não é obrigatória, se não for especificada então a primeira aplicação encontrada, no nó, será utilizada;
* `tries`: Esta palavra chave indica a quatidade de vezes o comando será enviado. O valor esperado é um número inteiro. Esta palavra-chave não é obrigatória, se não for especificada então o comando será enviado somente 1 vez.

Um exemplo de um arquivo de comandos é mostrado a seguir:
```YAML
commands:
  - opcode: 'C24502'
    parameters: '0175'
    application: 'luzes-app'
    tries: 1
  - opcode: 'C24503'
    parameters: '0125'
    tries: 3
```

---
**NOTA**: A utilização de arquivos de comandos com extensão `.yaml` pode causar confusão e incerteza na ferramenta, apesar de ser uma extensão válida para arquivos `YAML`. Assim, é recomendado sempre a extensão `.yml` nos arquivos de comandos.

---
