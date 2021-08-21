Visto que a cada dia, o sistema tem se expandido mais, outros desenvolvedores vem tentando executar a LUCI e seus componentes em suas próprias maquinas, para fins de estudo, exploração e contribuição. Dada a complexidade que envolve sincronizar todos os serviços que juntos e integrados, formam o sistema LUCI, aqui é apresentado um tutorial co objetivo de ajudar a todos aqueles que gostariam de executar o sistema em sua máquina local, para assim, poderem testar e validar alterações em código-fonte e no corpus.

# Parte 1 - Configurando as dependências

Primeiramente, antes de tudo e qualquer coisa, você **deve** ter instalado em seu sistema/máquina local:

- Uma versão do python3 > 3.5 (exemplo: `3.8.2`);
- [Virtualev python](https://docs.python.org/pt-br/3/library/venv.html);
    + Nos exemplos eu estarei utilizando o [virtualenvwrapper](https://virtualenvwrapper.readthedocs.io/en/latest/) portante **presta atenção** quando eu der um comando **workon** ou **mkvirtualenv** quer dizer que estou a utilizar um comando de entrar ou criar uma *virtual env python*, portante se você não estiver utilizando o virtualenvwrapper, qvc precisa reescrever esse comando adaptando para sua forma de criar e acessar virtualenvs como `python3 -m venv /path/to/new/virtual/environment` e `python -m venv c:\path\to\myenv`;
    + Se você entendeu pouco ou não entendeu o tópico acima, cujo menciono o virtualenv e virtualenvwrapper, sugiro que, antes de continuar, de uma revisada a respeito da crianção de ambientes virtuais com python e virtualenv/virtualenvwrapper;
- Um banco de dados [Redis](https://redis.io/) executando em localhost;
- Uma conta no [portal de desenvolvedores do Discord](https://discord.com/developers/docs/intro):
    + um bot com token para testes;
    + um servidor discord para testes;
        + Contendo o bot de testes como membro;

A instalação destas dependências não será coberta neste tutorial, sugere-se que você desenvolvedor acesse as documentações das ferramentas citadas acima e realize a instalação e configuração pro conta própria.

# Parte 2 - Clonando os serviços

A princípio, LUCI é composta dos seguintes serviços que deve estar sincronizados e executando em sua máquina ou em algum ambiente de núvem cujo lhe disponibilize endereço de acesso ao serviço:

- LISA: https://github.com/brunolcarli/LISA
- JION: https://github.com/brunolcarli/jion


## 2.1 LISA

LISA é o serviço de backend que disponibiliza processamento de linguagem natural através de uma API GraphQL.

Aqui você terá duas opções, clonar e executar localmente o serviço ou utilizar a demo hospedada no replit: https://lisa--brunolcarli.repl.co/graphql/

A demo do replit **pode** sofrer instabilidade, onde o acesso pode ser temporariamente interrompido devido as reinicializações de ambiente do próprio replit. A demo também é recomendada caso você desenvolvedor, não tenha pretensão de realizar alterações no próprio serviçod e NLP LISA. Caso contrário seguimos para a configuração da LISA

## 2.1.1 LISA - instalação e configuração.

Acesse o repositório da LISA em https://github.com/brunolcarli/LISA e crie um **fork** clicando n botão *fork* do repositório:


![fork](https://i.ibb.co/3kSPGbj/Captura-de-Tela-2021-08-21-a-s-13-04-56.png)

Vá para seu github, nos seus repositórios onde a LISA estará presente na sua lista de repositórios

Em seu terminal no seu computador, mova para um diretório da sua preferência no qual possa clonar o serviço e entrar no diretório de arquivos do mesmo.

```
$ cd workspace
$ git clone https://github.com/<SEU_USERNAME>/Lisa.git
$ cd Lisa
```

Aqui será necessário criar um novo ambiente virtual python, neste ambiente virtual deve-se instalar as dependências do serviço LISA, que pdoe ser feito através do Makefile (para sistemas Unix [i.e. Linux e Mac] ) ou pelo proprio pip (para sistemas Windows):


Unix
```
$ mkvirtualenv lisa -p python3
$ (lisa) make install
```

Windows
```
> mkvirtualenv lisa -p python3
> (lisa) pip install -r lisa/requirements/development.txt
```

Um log de instalação das dependências deverá correr pelo terminal, isso pode levar algum tempo.

Assim que for finalizado exporte uma chave secreta (qualquer valor de sua preferência) para o django, e execute as migrações:

- Unix

```
$ (lisa) export DJANGO_SECRET_KEY=foo
$ (lisa) make migrate
```

- Windows

```
> (lisa) export DJANGO_SECRET_KEY=foo
> (lisa) python manage.py migrate --settings=lisa.settings.development
```

Execute o serviço:

Unix:
```
$ (lisa) make run
```

Windows:
```
> (lisa) python manage.py runserver 0.0.0.0:2154 --settings=lisa.settings.development
```

Se tudo ocorrer bem, seu terminal deve exibir algo como:

```

====================
╦  ╦╔═╗╔═╗  ╔═╗╔═╗╦
║  ║╚═╗╠═╣  ╠═╣╠═╝║
╩═╝╩╚═╝╩ ╩  ╩ ╩╩  ╩
====================
  Lexical Interface
for Sentiment Analysis

Application Programming
      Interface

 Version: 1.1.2

====================

Watching for file changes with StatReloader
[2021-08-21 16:23:56,649] INFO [django.utils.autoreload:597] Watching for file changes with StatReloader
Performing system checks...

System check identified no issues (0 silenced).
August 21, 2021 - 16:23:56
Django version 2.2.24, using settings 'lisa.settings.development'
Starting development server at http://0.0.0.0:2154/
Quit the server with CONTROL-C.
```

E você poderá acessar a interface da LISA em `localhost:2154/graphql/`:

![lisa localhost](https://i.ibb.co/k4CSxkJ/Captura-de-Tela-2021-08-21-a-s-13-49-10.png)


**Deixe executando e abra outro terminal!**

2.2 JION

Jion é o banco de dados permanente, cujo representa a memória de longo prazo da LUCI. Da mesma forma que você realizou o **fork** da Lisa no passo `2.1.1` é necessário que você realize o *fork* do Jion em: https://github.com/brunolcarli/jion

Clone o Jion do seu repositório em um novo diretório, crie um novo ambiente virtual para o serviço e instale as dependências no ambiente virtual:


```
$ cd workspace
$ git clone https://github.com/<SEU_USERNAME>/jion.git
$ cd jion
$ mkvirtualenv jion -p python 3
$ (jion) make install
```

Exporte uma chave secreta para o django e execute as migrações:


- Unix

```
$ (jion) export DJANGO_SECRET_KEY=baz
$ (jion) make migrate
```

- Windows

```
> (jion) export DJANGO_SECRET_KEY=baz
> (jion) python manage.py migrate --settings=jion.settings.development
```


Execute o serviço:

Unix:
```
$ (jion) make run
```

Windows
```
> (jion) python manage.py runserver 0.0.0.0:6500 --settings=jion.settings.development
```

O serviço também deve estar disponível em `localhost:6500/graphql/`

**Não encerre este terminal também!**

![jion localhost](https://i.ibb.co/Pc74d20/Captura-de-Tela-2021-08-21-a-s-14-06-00.png)

Você deve ter dois servidores em execução agora:


![terminais 1](https://i.ibb.co/5Yjr9wB/Captura-de-Tela-2021-08-21-a-s-14-09-52.png)

# 3 Luci

A luci é o componente final || até o momento || e sua instalação não é muito diferente. Faça um **fork** deste repositório, assim como nos outros serviços. Clone o repositório em um novo diretório e instancie um novo ambiente virtual python. Quando tudo estiver configurado, Luci deve estar se comunicando com os dois serviços que acabamos de executar (LISA e Jion).



```
$ cd workspace
$ git clone https://github.com/<SEU_USERNAME>/luci.git
$ cd luci
$ mkvirtualenv jion -p python 3
$ (luci) make install
```

A luci não precisa de migrações, mas vamos escrever um novo arquivo que contem as variáveis de ambiente, então crie um novo arquivo chamado `.env` e adicione a ele o conteúdo:

```
TOKEN=seu_token
LISA_URL=https:localhost:2156/graphql/
BACKEND_URL=http://localhost:6500/graphql/
SETTINGS_MODULE=development
REDIS_HOST=localhost
REDIS_PORT=6379
MAIN_CHANNEL=
```

O `TOKEN` é claro, você deve utilizar um token próprio gerado para um bot de testes seu no portal de [desenvolvedores do Discord](https://discord.com/developers/docs/intro), que também deve estar em um servidor pessoal de testes.


Isso deve ser suficiente para executar a Luci.

Execute o serviço:

Unix
```
$ (luci) make run
```

Windows:
```
> python main.py
```

# 4 Testando a integração

Você deve estar com todos os serviços em execução agora:

![terminais 2](https://i.ibb.co/9w0QGLL/Captura-de-Tela-2021-08-21-a-s-14-21-57.png)

No seu servidor discord no qual o bot seja membro, envie um comando para armazenar um `quote`:

```
!quote minha primeira mensagem
```

Sugestão: Gravar como primeira mensagem algo mais significativo e criativo do que "minha primeira mensagem"; 🔍 


![luci quote](https://i.ibb.co/d59WrVR/Captura-de-Tela-2021-08-21-a-s-14-31-43.png)