Esta página pretende descrever e ilustrar o comportamento e interação do sistema, tanto em uma visão interna relacionada a estrutura de seus componentes e algoritmos, como sua comunicação com atores externos como usuários e APIs. Ao longo deste documento irei me referir ao sistema em si como `a Luci` ou apenas `Luci`.

- [Visão global](https://github.com/brunolcarli/Luci/wiki/Arquitetura-do-sistema/#vis%C3%A3o-global)
- [Comunicação com usuário](https://github.com/brunolcarli/Luci/wiki/Arquitetura-do-sistema#comunica%C3%A7%C3%A3o-com-usu%C3%A1rio)
- [Arquitetura de intenções](https://github.com/brunolcarli/Luci/wiki/Arquitetura-do-sistema/#arquitetura-de-inten%C3%A7%C3%B5es)
- [Arquitetura emocional](https://github.com/brunolcarli/Luci/wiki/Arquitetura-do-sistema/#arquitetura-emocional)
    + [Ampulheta das emoções](https://github.com/brunolcarli/Luci/wiki/Arquitetura-do-sistema/#ampulheta-das-emo%C3%A7%C3%B5es)
    + [Variação de humor](https://github.com/brunolcarli/Luci/wiki/Arquitetura-do-sistema/#varia%C3%A7%C3%A3o-de-humor)
- Mecanismos de memória:
    + Memória de curto prazo
    + Memória de longo prazo
    + Blocos de conversa
- [Mecanismos de seleção de respostas](https://github.com/brunolcarli/Luci/wiki/Arquitetura-do-sistema#mecanismos-de-sele%C3%A7%C3%A3o-de-respostas)
- Modelos de machine learning

<hr />

## Visão global

A partir de uma visão global do sistema, pode-se dizer que a Luci depende em partes de outros atores externos para sua completude em termos de sistema. Um usuário, em princípio é o ator principal cujo não justificaria os fins deste projeto sem sua existência. Este (o Usuário) pode ser representado por inúmeras interfaces clientes que enviem uma mensagem de texto para um servidor Discord de qual Luci faça parte. As mensagens enviadas serão processadas por Luci, que poderá interpretar a mensagem de texto como:

- **Uma mensagem endereçada ao canal**;
- **Uma mensagem endereçada a Luci em um canal**;
- **Uma mensagem de cunho ofensivo em um canal**;
- **Um comando interno da Luci**;

#### Mensagens endereçadas ao canal

São mensagens **que não marcam a Luci no chat**. Entendendo-se aqui por "marcar", mencionar ou mesmo adicionar a tag discord que aponte para a Luci em uma mensagem de texto nos chats dos canais dos servidores em que a Luci esteja presente. Estas mensagens são atualmente ignoradas pela Luci, não resultando no retorno de uma mensagem de resposta para a interface do Discord, porém podem impactar diretamente na modificação de atributos emocionais e comportamentais da Luci.

#### Mensagens endereçadas a Luci em um canal

São mensagens que mencionam a Luci em uma mensagem de texto enviada em um canal de um servidor que Luci esteja presente.
Exemplo: 

> **Fulano**: **@Luci** fiquei sabendo que choveu muito ontem.

- Estas mensagens são mensagens que desencadeiam algoritmos de processamento de mensagens, que incluem classificação de intenções, sentimento do texto e contexto da frase;

- Estas mensagens podem depender de comunicação com APIs externas;

- Estas mensagens podem fazer com que Luci devolva uma resposta na interface do Discord;

#### Mensagem de cunho ofensivo

Mensagens que contém teor ofensivo, como palavrões e más intenções podem retornar uma resposta da Luci no canal onde a mensagem foi enviada, independente de possuir ou não uma menção à Luci.

- Estas mensagens dependem de comunicação com API externa.

#### Comandos internos

Luci compreende que uma mensagem pode ser um comando interno quando iniciado pelo prefixo `!`.

### Caso de uso global

O diagrama de caso de uso abaixo ilustra, de maneira global as interações que Luci possui e poderá vir a integrar:

![global_uc](https://i.ibb.co/wQ9pVSr/WEB-API-interactions.png)

Atualmente Luci comunica-se de maneira mais dependente da API [LISA](https://github.com/brunolcarli/Lisa) para realizar tarefas de processamento de linguagem natural. A API [Jion](https://github.com/brunolcarli/jion) disponibiliza um banco de dados para armazenamento e recuperação de quotes, emoções e tudo o mais que Luci aprender, representando sua memória de longo prazo.

Atualmente o estagio de desenvolvimento encontra-se no extremo início, podendo ainda ocultar possibilidades inexploradas que serão, no decorrer do desenvolvimento, apresentando suas resoluções.

## Comunicação com usuário

Entende-se por **usuário** aqui qualquer utilizador dos serviços Discord, devidamente cadastrado no Discord e reconhecido pela API como `guild.member`, pertencente à pelo menos um servidor em comum com a Luci.

A interação com o usuário é realizada, a priori, através da API do Discord, esta é o link entre as entradas de um usuário nos chats dos canais em servidores Discord e o sistema da Luci. Se ambos usuário e Luci compartilharem um mesmo servidor, Luci poderá processar as mensagens enviadas pelo usuário em um canal que ela possua autorização para ler as mensagens. Este procedimento é padrão no desenvolvimento de bots para esta plataforma, pois ambos dependem da comunicação via API da plataforma.

A prioridade de processamento é sempre dos comandos internos, que devem ser iniciados pelo prefixo `!`. Caso um comando seja enviado Luci verificará se é um comando reconhecido por ela, do contrário irá processar a mensagem de texto.

Se a mensagem possuir conteúdo ofensivo, Luci determinará uma probabilidade de 50% de chances de responder com uma frase adequada, como por exemplo, solicitar ao membro que por gentileza demonstre mais respeito.

Do contrário Luci somente responderá o chat se tiver sido devidamente *marcada* pelo usuário (**@Luci**), que deverá processar o texto buscando extrair a intenção da mensagem e retornando a resposta mais adequada.

O diagrama de caso de uso abaixo ilustra esta interação:


Uma vez recebida uma mensagem de um usuário através da API Luci irá processar a mensagem, que pode desencadear um comportamento, como uma resposta à mensagem ou comando.



![user interaction](https://i.ibb.co/bXfddHb/User-interaction-Usecase.png)


## Arquitetura de intenções

Uma das features que orientam o paradigma de processamento e resposta de uma mensagem de texto deste projeto é baseada na identificação da intenção da mensagem. Para tanto, foi definido no escopo do sistema duas camadas de intenção que Luci pode vir a identificar.

Em uma escala mais abrangente temos as intenções globais (**global intentions**) que caracterizam um tipo de intenção que por sua vez, pode se subdividir em outras intenções específicas (**specific intentions**), cujas trazem as especificidades de um determinando assunto ou contexto.

Supondo que o diagrama ilustrativo de atividades abaixo proponha que o sistema possui três intenções globais, `A`, `B` e `C`, podendo cada uma delas ter suas sub-intenções específicas. No caso da intenção geral `A`, ela subdivide-se nas intenções específicas `X`, `Y` e `Z`, enquanto a intenção geral `B` subdivide-se em `I`, `J` e `K`:

![abstract intention tree](https://cdn.discordapp.com/attachments/730553974591062018/730802246203342978/Abstract_Intention_Tree_example.png)


Para uma primeira intenção de release (`v1`) definiu-se as seguintes intenções que Luci poderá identificar, estas estão ilustradas no seguinte mapa mental:

![global intentions mindmap](https://cdn.discordapp.com/attachments/730553974591062018/730806690789720114/Luci_Intentions_mindmap.png)

Uma das possibilidades de resposta de uma mensagem de texto proposta é que Luci identifica a intenção específica e retorne uma resposta coerente à esta intenção.

Por exemplo se Luci recebe o texto:

> "Bom dia minha querida"

Luci deve entender que esta é uma **boa intenção** (Good intention) e diz respeito à um **cumprimento** (Greeting), devendo assim responder adequadamente algo como por exemplo:

> "Bom diaaa 😃 :"

## Mecanismos de seleção de respostas


### Respondendo intenções

A forma mais básica de seleção de resposta para a arquitetura de intenções é definida pela escolha aleatória de uma dentre **N** possibilidades de exemplos ja pré-definidos de respostas para uma determinada intenção. O exemplo ilustrado no diagrama de atividades a seguir propõe o mecanismo de escolha "inocente", pois escolhe inocentemente uma resposta conhecida para uma intenção identificada:

![random naive intention response](https://cdn.discordapp.com/attachments/730553974591062018/730864229275664518/Random_predefined_intention_response_abstract_example.png)

Desta forma, uma intenção `A` somente retornaria as respostas `this is cool`, `allright then` ou `sure i like`. Os vetores de saida devem ser mapeados no módulo `output_vectors.py`

#### Algoritmo encadeado simples

Se unirmos as peças construiremos o algoritmo de seleção de respostas de intenções simples, inocente, porém funcional até certo ponto.

![simple intention response mechanism](https://cdn.discordapp.com/attachments/730553974591062018/730875290397442113/Basic_naive_abstract_response_mechanism.png)

A ideia trata, em um âmbito geral, de receber uma mensagem de texto, classificar sua intenção, retornar uma resposta adequada para a intenção classificada. No diagrama abaixo, as linhas vermelhas indicam o caminho que a mensagem de exemplo faria pelo algoritmo:

![Example 1](https://cdn.discordapp.com/attachments/730553974591062018/730880188073639946/Example_simple_mechanism.png)

Ao analisar o algoritmo podemos modularizá-lo em camadas de processamento, sendo elas:

- **Camada de entrada**:
    + Esta camada pode ser definida como um input ou parâmetro de entrada, cujo possua como tipo de dado uma cadeia de caracteres, ou seja, um texto.
- **Camada classificação de intenção**:
    + Esta camada aplica modelos treinados sobre a forma vetorial do texto para classifica-los de acordo com as intenções definidas nos modelos de treinamento e reconhecimento de intenções projetado no sistema. Uma vez processada a forma vetorial da entrada esta é devolvida como número representando a resposta do algoritmo, o número é mapeado para um enumerador que designa a intenção.
- **Camada de seleção de resposta da intenção**:
    + Baseado na intenção devolvida pelo classificador, que nesta etapa deve ser um dado do tipo enumerador, representando uma das intenções definidas no código-fonte é mapeada para um vetor de possíveis respostas coerentes para esta intenção. Escolhe-se uma à critério aleatório e retorna como saída.
- **Camada de saída**:
    + Devolve para o módulo solicitante como saída o retorno obtido da camada de seleção da resposta.

#### Saída por LSTM

No contexto atual do sistema, a resposta do algoritmo acima não é mais sorteada, mas sim mapeada para uma rede geradora de previsão a nível de caracteres, cuja gera o output do texto baseado na intenção específica identificada pelo algoritmo acima. O fluxo inteiro pode ser ilustrado pelo diagrama abaixo:

![LSTMOut](https://media.discordapp.net/attachments/730553974591062018/829185289071099914/luci_response_network.png?width=875&height=402)


## Fluxo do processamento de mensagens

O fluxo do processamento de mensagens consistem primeiramente na execução dos comandos da da Luci. Por serem implícitos estes exercem maior prioridade de execução, logo, se uma mensagem enviada no chat for um comando interno, Luci logo deverá devolver o processamento do comando. DO contrário haverá a tentativa da alteração do humor baseado nas polaridades e ofensividade do texto.

A resposta ao chat somente se dará se Luci tiver sido mencionada ou se a o texto tiver cunho ofensivo e, neste caso, Luci decidirá sorteando um valor booleano (`True` ou `False`) ou seja 50% de chance, de responder a mensagem ofensiva, isto é, no caso do valor sorteado ser **verdadeiro**. O fluxo pode ser ilustrado através do diagrama de atividades abaixo:

![fluxo de processamento](https://i.ibb.co/3fTvRjV/response-mech.png)


## Arquitetura emocional

Uma das features propostas para este projeto é que Luci possa ter suas próprias emoções e mude seu humor dependendo do ambiente em que estiver inserida. O comportamento dos outros usuários do servidor influenciarão no humor de Luci, que por sua vez poderá influenciar os retornos de Luci como resposta para o chat.

### Ampulheta das emoções

Para medir e definir o humor de Luci foi-se inspirado na teoria da Ampulheta de emoções ([*The hourglass of emotions*](https://sentic.net/hourglass-of-emotions.pdf)) de E. Cambria, A. Livingstone, e A. Hussain (2012) apresentando o seguinte esquema:

![hourglass](https://cdn.discordapp.com/attachments/730553974591062018/730932636893315072/The-Hourglass-of-Emotions.png)

As emoções apresentadas nas faixas máximas (+3, -3) não serão consideradas para este projeto, representado demasiada complexidade e eticamente respeitando as proposições das leis da robótica. Portanto será utilizado como mapa de emoções os dados apresentados na tabela adaptada abaixo:

|    | Pleasantness | Attention    | Sensitivity  | Aptitude   |
|----|--------------|--------------|--------------|------------|
| 2  | joy          | anticipation | anger        | trust      |
| 1  | serenity     | interest     | annoyance    | acceptance |
| 0  | ok           | ok           | ok           | ok         |
| -1 | pensiveness  | distraction  | apprehension | boredom    |
| -2 | grief        | amazement    | terror       | loathing   |


Luci deve guardar uma tabela de emoções que é alterada conforma comunidade interage nos canais de chat.


### Variação de humor

O humor de Luci varia conforme suas emoções vão se modificando, isto é com base nos dados que ela recebe no chat. A modificação do humor se da conforma os seguintes acontecimentos:

- **Texto positivo** ➕ 
    + Quando Luci recebe um texto positivo os seguintes atributos são incrementados de acordo com a polaridade do texto:
        - ➕ `Pleasantness`;
        - ➕ `Attention`;

- **Texto de amigos** ➕ 
    + Quando Luci recebe um texto positivo ou neutro de usuários que ela considera amigo:
        - ➕ `Pleasantness`;
        - ➕ `Aptitude`;

- **Boa intenção** ➕ 
    + Quando Luci identifica uma boa intenção:
        - ➕ `Attention`;
        - ➕ `Aptitude`;

- **Textos negativos** ➖ 
    + Quando Luci recebe textos negativos:
        - ➖ `Pleasantness`;
        - ➖ `Attention`;

- **Texto negativo de amigos** ➖
    + Quando Luci recebe um texto negativo ou ofensivo de usuários que ela considera amigo:
        - ➖  `Pleasantness`;
        - ➖  `Aptitude`;

- **Texto ofensivo** ➖
    + Quando Luci recebe um texto que ela considerar ofensivo:
        - ➖  `Pleasantness`;
        - ➖  `Sensitivity`;

- **Má intenção** ➖ 
    + Quando Luci recebe um texto que ela identifique como má intenção:
        - ➖  `Sensitivity`;
        - ➖  `Attention`;
        - ➖  `Aptitude`;
