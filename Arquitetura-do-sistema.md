Esta página pretende descrever e ilustrar o comportamento e interação do sistema, tanto em uma visão interna relacionada a estrutura de seus componentes e algoritmos, como sua comunicação com atores externos como usuários e APIs.

- [Visão global](https://github.com/brunolcarli/jion)
- Comunicação com usuário
- Comunicação com APIs
- [Arquitetura de intenções](https://github.com/brunolcarli/Luci/wiki/Arquitetura-do-sistema/_edit#arquitetura-de-inten%C3%A7%C3%B5es)
- Arquitetura emocional
    + Ampulheta das emoções
    + Variação de humor
- Mecanismos de memória:
    + Memória de curto prazo
    + Memória de longo prazo
    + Blocos de conversa
- Mecanismos de seleção de respostas
- Modelos de machine learning

<hr />

## Visão global

A partir de uma visão global do sistema, pode-se dizer que a Luci (irei me referir ao sistema em si como `a Luci` ou apenas `Luci`)
 depende em partes de outros atores externos para sua completude em termos de sistema. Um usuário, em princípio é o ator principal cujo não justificaria os fins deste projeto sem sua existência. Este (o Usuário) pode ser representado por inúmeras interfaces clientes que enviem uma mensagem de texto para um servidor Discord de qual Luci faça parte. As mensagens enviadas serão processadas por Luci, que poderá interpretar a mensagem de texto como:

- **Uma mensagem endereçada ao canal**;
- **Uma mensagem endereçada a Luci em um canal**;
- **Uma mensagem de cunho ofensivo em um canal**;
- **Um comando interno da Luci**;

#### Mensagens endereçadas ao canal

São mensagens **que não marcam a Luci no chat**. Entendendo-se aqui por "marcar", mencionar ou mesmo adicionar a tag discord que aponte para a Luci em uma mensagem de texto nos chats dos canais dos servidores em que a Luci esteja presente. Estas mensagens são atualmente ignoradas pela Luci, não resultando no retorno de uma mensagem de resposta para a interface do Discord.

#### Mensagens endereçadas a Luci em um canal

São mensagens que mencionam a Luci em uma mensagem de texto enviada em um canal de um servidor que Luci esteja presente.
Exemplo: 

> **Fulano**: **@Luci** fiquei sabendo que choveu muito ontem.

- Estas mensagens são mensagens que desencadeiam algoritmos de processamento de mensagens, que incluem classificação de intenções, sentimento do texto e contexto da frase;

- Estas mensagens podem depender de comunicação com APIs externas;

- Estas mensagens podem fazer com que Luci devolva uma resposta na interface do Discord;

#### Mensagem de cunho ofensivo

Mensagens que contém teor ofensivo, como palavrões e más intenções sempre retornam uma resposta da Luci no canal onde a mensagem foi enviada, independente de possuir ou não uma menção à Luci.

- Estas mensagens dependem de comunicação com API externa.

#### Comandos internos

Luci compreende que uma mensagem pode ser um comando interno quando iniciado pelo prefixo `!`.

### Caso de uso global

O diagrama de caso de uso abaixo ilustra, de maneira global as interações que Luci possui e poderá vir a integrar:

![global_uc](https://i.ibb.co/syKQvSH/Global-usecase.png)

Atualmente Luci comunica-se de maneira mais dependente da API [LISA](https://github.com/brunolcarli/Lisa) para realizar tarefas de processamento de linguagem natural. A API BotsBackend disponibiliza um banco de dados para armazenamento e recuperação de quotes, podendo ser futuramente substituída completamente pela memória de longo prazo, representada por uma [API](https://github.com/brunolcarli/jion) onde ficarão armazenados os esquemas de bancos de memória e aprendizagem da Luci.

Atualmente o estagio de desenvolvimento encontra-se no extremo início, podendo ainda ocultar possibilidades inexploradas que serão, no decorrer do desenvolvimento, apresentando suas resoluções.

## Arquitetura de intenções

Uma das features que orientam o paradigma de processamento e resposta de uma mensagem de texto deste projeto é baseada na identificação da intenção da mensagem. Para tanto, foi definido no escopo do sistema duas camadas de intenção que Luci pode vir a identificar.

Em uma escala mais abrangente temos as intenções globais (**global intentions**) que caracterizam um tipo de intenção que por sua vez, pode se subdividir em outras intenções específicas (**specific intentions**), cujas trazem as especificidades de um determinando assunto ou contexto.

Supondo que o diagrama ilustrativo de atividades abaixo proponha que o sistema possui três intenções globais, `A`, `B` e `C`, podendo cada uma delas ter suas sub-intenções específicas. No caso da intenção geral `A`, ela subdivide-se nas intenções específicas `X`, `Y` e `Z`, enquanto a intenção geral `B` subdivide-se em `I`, `J` e `K`:

![abstract intention tree](https://cdn.discordapp.com/attachments/730553974591062018/730802246203342978/Abstract_Intention_Tree_example.png)


Para uma primeira intensão de release (`v1`) definiu-se as seguintes intenções que Luci poderá identificar, estas estão ilustradas no seguinte mapa mental:

![global intentions mindmap](https://cdn.discordapp.com/attachments/730553974591062018/730806690789720114/Luci_Intentions_mindmap.png)

Uma das possibilidades de resposta de uma mensagem de texto proposta é que Luci identifica a intenção específica e retorne uma resposta coerente à esta intenção.

Por exemplo se Luci recebe o texto:

> "Bom dia minha querida"

Luci deve entender que esta é uma **boa intenção** (Good intention) e diz respeito à um **cumprimento** (Greeting), devendo assim responder adequadamente algo como por exemplo:

> "Bom diaaa 😃 :"

