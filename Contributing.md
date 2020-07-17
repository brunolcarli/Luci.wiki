Você pode contribuir no desenvolvimento da Luci de algumas formas:

- **Alimentando os datasets**:
    + Contribuir adicionando mais dados aos datasets que classificam as intenções do texto viabiliza o enriquecimento dos modelos de machine learning;

- **Arquitetura de projeto**:
    + Você pode contribuir dando sugestões de *features*, modelos, arquiteturas, algoritmos e qualquer outra forma de ideia para de prototipagem na Luci;
    + Para contribuir com ideias de projeto entre em contato com o desenvolvedor e os demais contribuidores no servidor de testes da Luci no Discord: https://discord.gg/d7RNt8

- **Código-fonte**:
    + Você pode contribuir com melhorias, otimização, refatoração e implementação do código fonte da Luci;
    + A Luci é desenvolvida em linguagem Python;


## Alimentando datasets

A principal demanda atualmente é a alimentação da corpora que compõe os dados de treinamento dos modelos de machine learning responsáveis pela classificação das intenções contidas no texto que é enviado ao chat que são processadas pela Luci.

Os datasets são arquivos no formato `.json` e devem conter o seguinte formato:

```json
[
    {"text": "Um texto de exemplo", "intention": 1},
    {"text": "Outro texto de exemplo", "intention": 1},
    {"text": "Ainda outro exemplo.", "intention": 2},
    {"text": "E assim vai...", "intention": 2}
]
```

Os dados são uma lista de **textos** que possuem relação com uma **intenção**. No exemplo acima o texto `E assim vai...` possui relação com a intenção de número `2`. Os modelos serão treinados para realizar esta classificação. 

**Atenção**: Os valores de intenção devem ser coerentes com as intenções projetadas, que **estão tabeladas [aqui](https://github.com/brunolcarli/Luci/wiki/Mapa-de-inten%C3%A7%C3%B5es), do contrário o bot poderá apresentar mal funcionamento em decorrência da classificação incorreta da intenção recebida.**

Os datasets devem estar em `luci/core/training/json/intentions/`no diretório correspondente a sua intenção:

```
.
├── core
│   ├── training
│   │   ├── json
│   │   │   └── intentions
│   │   │       ├── about_friends
│   │   │       │   ├── dataset_1.json
│   │   │       │   └── dataset_2.json
│   │   │       ├── about_myself
│   │   │       │   └── dataset_1.json
│   │   │       ├── about_parents
│   │   │       │   ├── dataset_1.json
│   │   │       │   └── dataset_2.json
│   │   │       ├── bad_intentions
│   │   │       │   └── dataset_1.json
│   │   │       ├── global_intentions
│   │   │       │   └── dataset_1.json
│   │   │       ├── good_intentions
│   │   │       │   └── dataset_1.json
│   │   │       └── stuff_i_like
│   │   │           └── dataset_1.json
├── luci/
│   ├── ...
├── main.py
├── Makefile
├── manage.py
└── README.md
```

Se você pretende adicionar mais dados relativos a más intenções, você poderá adicionar mais dados ao `dataset_1.json` ou poderá criar um novo `dataset_2.json`, respeitando sempre a sequencia crescente indicando a ordem de adição dos arquivos, apenas para questões de padronização.

```
.
├── core
│   ├── training
│   │   ├── json
│   │   │   └── intentions
│   │   │       ├── bad_intentions
│   │   │       │   ├── dataset_1.json
│   │   │       │   ├── dataset_2.json
│   │   │       │   ├── dataset_3.json
│   │   │       │   ├── dataset_4.json
│   │   │       │   └── dataset_N.json
...
```

Após adicionar seus dataset fresquinho ao conjunto de treinamento, é preciso treinar o modelo novamente. Retreinar os modelos irá **sobrescrever** os modelos atuais, que são arquivos binários em `luci/models/`:

```
.
├── core/
│   ├── 
├── luci
│   └── ...
│   ├── models
│   │   ├── bad_intentions
│   │   ├── friends_intentions
│   │   ├── global_intentions
│   │   ├── good_intentions
│   │   ├── myself_intentions
│   │   ├── parents_intentions
│   │   └── stuff_i_like_intentions
...
├── main.py
├── Makefile
├── manage.py
└── README.md
```

Para realizar o treinamento execute:

```
$ make train
```

Uma saída como esta deve ser impressa ao finalizar o procedimento, informando o número de amostras utilizadas para cada modelo:


```
INFO:Loading spacy...
INFO:... done!
INFO:Training global intentions
INFO:done! Trained 377 samples.
INFO:Training myself intentions
INFO:done! Trained 93 samples.
INFO:Training bad intentions
INFO:done! Trained 105 samples.
INFO:Training good intentions
INFO:done! Trained 89 samples.
INFO:Training friends intentions
INFO:done! Trained 123 samples.
INFO:Training parents intentions
INFO:done! Trained 58 samples.
INFO:Training stuff i like intentions
INFO:done! Trained 78 samples.
```

## Teste

Após treinar os modelos é preciso verificar que está correto. Há testes unitários mínimos que verificam a classificação de todas as intenções. Para executar o teste basta rodar:

```
$ make test
```

Uma saída com Falhas está retornando atualmente, indicando que os modelos ainda não estão ótimos, é preciso alimentar o sistema com mais dados:

```
FFF.F......F.F..FF.F.F....FF........F.....
======================================================================
FAIL: test_predict_forbidden (core.tests.test_bad_intentions.TestBadIntentionClassifier)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/Users/lem4fia/workspace/luci/core/tests/test_bad_intentions.py", line 102, in test_predict_forbidden
    BadIntentions.FORBIDDEN
AssertionError: <BadIntentions.SEXUAL_ABUSE: 'sex_abuse'> != <BadIntentions.FORBIDDEN: 'forbidden'>

======================================================================
FAIL: test_predict_illegal_stuff (core.tests.test_bad_intentions.TestBadIntentionClassifier)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/Users/lem4fia/workspace/luci/core/tests/test_bad_intentions.py", line 66, in test_predict_illegal_stuff
    BadIntentions.ILLEGAL_STUFF
AssertionError: <BadIntentions.SEXUAL_ABUSE: 'sex_abuse'> != <BadIntentions.ILLEGAL_STUFF: 'illegal_stuff'>

======================================================================
FAIL: test_predict_racism_and_xenophobia (core.tests.test_bad_intentions.TestBadIntentionClassifier)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/Users/lem4fia/workspace/luci/core/tests/test_bad_intentions.py", line 30, in test_predict_racism_and_xenophobia
    BadIntentions.RACISM_XENOPHOBIA
AssertionError: <BadIntentions.SEXUAL_ABUSE: 'sex_abuse'> != <BadIntentions.RACISM_XENOPHOBIA: 'xenophobia_and_xenophobia'>

======================================================================
FAIL: test_predict_suicide (core.tests.test_bad_intentions.TestBadIntentionClassifier)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/Users/lem4fia/workspace/luci/core/tests/test_bad_intentions.py", line 48, in test_predict_suicide
    BadIntentions.SUICIDE
AssertionError: <BadIntentions.SEXUAL_ABUSE: 'sex_abuse'> != <BadIntentions.SUICIDE: 'suicide'>

======================================================================
FAIL: test_predict_about_my_parents (core.tests.test_global_intention_classifiers.TestGlobalIntentionClassifier)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/Users/lem4fia/workspace/luci/core/tests/test_global_intention_classifiers.py", line 55, in test_predict_about_my_parents
    GlobalIntentions.ABOUT_MY_PARENTS
AssertionError: <GlobalIntentions.ABOUT_MYSELF: 'about_myself'> != <GlobalIntentions.ABOUT_MY_PARENTS: 'about_my_parents'>

======================================================================
FAIL: test_predict_about_sfuff_luci_likes (core.tests.test_global_intention_classifiers.TestGlobalIntentionClassifier)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/Users/lem4fia/workspace/luci/core/tests/test_global_intention_classifiers.py", line 73, in test_predict_about_sfuff_luci_likes
    GlobalIntentions.STUFF_I_LIKE
AssertionError: <GlobalIntentions.ABOUT_MYSELF: 'about_myself'> != <GlobalIntentions.STUFF_I_LIKE: 'stuff_i_like'>

======================================================================
FAIL: test_predict_acknowledgement (core.tests.test_good_intentions.TestGoodIntentionClassifier)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/Users/lem4fia/workspace/luci/core/tests/test_good_intentions.py", line 58, in test_predict_acknowledgement
    GoodIntentions.ACKNOWLEDGEMENT
AssertionError: <GoodIntentions.HELPFUL: 'helpful'> != <GoodIntentions.ACKNOWLEDGEMENT: 'acknowledgment'>

======================================================================
FAIL: test_predict_funny (core.tests.test_good_intentions.TestGoodIntentionClassifier)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/Users/lem4fia/workspace/luci/core/tests/test_good_intentions.py", line 84, in test_predict_funny
    GoodIntentions.FUNNY
AssertionError: <GoodIntentions.HELPFUL: 'helpful'> != <GoodIntentions.FUNNY: 'funny'>

======================================================================
FAIL: test_predict_greeting (core.tests.test_good_intentions.TestGoodIntentionClassifier)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/Users/lem4fia/workspace/luci/core/tests/test_good_intentions.py", line 39, in test_predict_greeting
    GoodIntentions.GREETING
AssertionError: <GoodIntentions.GOODBYE: 'goodbye'> != <GoodIntentions.GREETING: 'greeting'>

======================================================================
FAIL: test_predict_praise (core.tests.test_good_intentions.TestGoodIntentionClassifier)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/Users/lem4fia/workspace/luci/core/tests/test_good_intentions.py", line 11, in test_predict_praise
    GoodIntentions.PRAISE
AssertionError: <GoodIntentions.FUNNY: 'funny'> != <GoodIntentions.PRAISE: 'praise'>

======================================================================
FAIL: test_predict_users_i_dont_like (core.tests.test_my_friends_intentions.TestMyFriendsIntentionClassifier)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/Users/lem4fia/workspace/luci/core/tests/test_my_friends_intentions.py", line 51, in test_predict_users_i_dont_like
    AboutMyFriends.USERS_I_DONT_LIKE
AssertionError: <AboutMyFriends.BEST_FRIENDS: 'best_friends'> != <AboutMyFriends.USERS_I_DONT_LIKE: 'users_i_dont_like'>

======================================================================
FAIL: test_predict_users_i_like (core.tests.test_my_friends_intentions.TestMyFriendsIntentionClassifier)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/Users/lem4fia/workspace/luci/core/tests/test_my_friends_intentions.py", line 29, in test_predict_users_i_like
    AboutMyFriends.USERS_I_LIKE
AssertionError: <AboutMyFriends.BEST_FRIENDS: 'best_friends'> != <AboutMyFriends.USERS_I_LIKE: 'users_i_like'>

======================================================================
FAIL: test_predict_my_mom (core.tests.test_parents_intentions.TestMyParentsIntentionClassifier)
----------------------------------------------------------------------
Traceback (most recent call last):
  File "/Users/lem4fia/workspace/luci/core/tests/test_parents_intentions.py", line 23, in test_predict_my_mom
    AboutMyParents.MY_MOTHER
AssertionError: <AboutMyParents.GRANDMA: 'grandma'> != <AboutMyParents.MY_MOTHER: 'my_mother'>

----------------------------------------------------------------------
Ran 42 tests in 12.965s

FAILED (failures=13)
```

Nota: Alguns erros como:

```
RuntimeWarning: numpy.ufunc size changed, may indicate binary incompatibility. Expected 192 from C header, got 216 from PyObject
```

Podem aparecer no meio da execução do teste dificultando a visualização, mas não se preocupe com isso, a mensagem que queremos está no final:

```
Ran 42 tests in 12.965s

FAILED (failures=13)
```

O objetivo é fazer com que nenhuma falha seja retornada pelos testes, ou seja:


```
..........................................
----------------------------------------------------------------------
Ran 42 tests in 12.965s

```

Esta mensagem é a que queremos ver ao executar os testes automáticos. Isso indica que o modelo está ótimo e atende ao que foi proposto.

## Versionando

Antes de subir sua contribuição e solicitar o Pull Request (sempre apontando para branch *develop*) faça antes um

```
$ git pull
```

para garantir que seu repositório está sincronizado  com o repositório mãe no github.

Versione o bot com o comando:


```
$ bumpversion patch
```

Isso irá modificar os arquivos:

- `luci/settings.py`;
- `README.md`;
- `.bumversion.cfg`;

Faça o *commit* dos três arquivos com a mensagem `CHANGE version`;

Então poderás realizar o *push* e pedir o Pull Request para a branch develop. Aguardo suma contrib :)
