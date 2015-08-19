## O que é a RoboCup?

A [RoboCup](https://en.wikipedia.org/wiki/RoboCup) é uma competição anual de robótica fundada em 1997 com o objetivo de estimular pesquisas em robótica e inteligência artificial oferecendo um desafio público.

O desafio proposto pela RoboCup tem como objetivo principal:

    "No meio do século 21, uma equipe de futebol de robôs
     autônomos humanóides deve ganhar um jogo de futebol,
     seguindo as regras oficiais da FIFA, contra o vencedor
     da Copa do Mundo mais atual."

A competição possui 5 grandes competições principais, cada uma com suas ligas e subligas. A RoboIME participa somente da Small Size League.

## O que é a Small Size League?

A [Small Size League](http://robocupssl.cpe.ku.ac.th/) (SSL), também conhecida como F180, é uma competição com foco no problema da cooperação e no controle multi-agente inteligente em um ambiente altamente dinâmico com um sistema híbrido (centralizado/distribuído).

![Kick Off](http://robocupssl.cpe.ku.ac.th/_media/kickoff.png)

O jogo de futebol de robôs da SSL acontece com dois times de 6 robôs cada. Cada robôs com dimensões de acordo com as regras especificadas no [site da competição](http://robocupssl.cpe.ku.ac.th/rules:main). Os robôs têm que tem no máximo 180mm de diâmetro e não mais que 150mm de altura. Os robôs jogam futebol com uma bola de golf laranja em um campo de carpete verde de 6m de largura por 9m de comprimento.

Todos os objetos no campo são rastreados por um sistema de visão padronizado que processa os dados fornecidos pelas quatro câmeras localizadas 4m acima do campo. O sistema de visão, chamado [SSL-Vision](http://robocupssl.cpe.ku.ac.th/sslvision), é um projeto open-source mantido pela comunidade da SSL.

Cada equipe deve ter um computador que vai receber os comandos do juíz (à partir de agora chamado de _referee_) e as informações de posição dos robôs via Ethernet. Em geral esses computadores fazem todo o processamente necessário para a coordenação e controle dos robôs. A comunicação com os robôs é feita via wireless.

![Data Flow](http://robocupssl.cpe.ku.ac.th/_media/dataflow.png)