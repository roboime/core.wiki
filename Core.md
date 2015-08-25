## RoboIME Core

O **Core** é responsável por tratar as informações recebidas (como os dados da visão e o estado do juíz), atualizar a inteligência com o estado do jogo e rodar o controle de cada robô.

O **Core** é composto por vários componentes:

- Vision
- Game State
- Intel I/O
- Control

### [[Vision|Core Vision]]

O componente de visão é responsável por receber os dados da _SSL-Vision_, unir os dados das 4 câmeras e aplicar filtros (como os para reduzir o ruído).

### Game State

O Game State é responsável por armazenar o estado do jogo (posição e orientação dos robôs, posição da bola e estimativa da velocidade de cada objeto), o estado do juíz e as _skills_ de cada robô controlável.
O Game State é compartilhado com a _Vision_, _Intel I/O_ e _Control_.

### [[Intel I/O|Core Intel I/O]]

Esse componente é responsável por iniciar e se comunicar com o(s) processo(s) de **inteligência**.
A comunicação é feita através de _pipe_ (_fork_ + _exec_ + _dup2_) e é projetada, inicialmente, para funcionar somente no \*nix.

### [[Control|Core Control]]

Esse componente é responsável por controlar os robôs, fazendo o cálculo de _path planning_ e de controle, e enviar os dados para a transmissão (Tx).
O _Control_ deve ter um _"clock"_ de 60 Hz, para que os robôs sempre estejam executando as ações com o estado do jogo mais atual sempre.

-----------------------------

## Tecnologias

O **Core** necessita de várias tecnologias para que seja manutenível, rápido e bem feito.

As tecnologias que usamos são:
- Software de versionamento: Git
- Serviço de gerenciamento de projeto: Trello
- Software de comunicação: Slack
- Software de automação de _build_: CMake
- Software de serialização: Protocol Buffers

Algumas tecnologias que são bem específicas e mais difíceis de se obter referências:
- (Intel I/O) fork/[pipe](http://linux.die.net/man/7/pipe)/exec/dup2
- (Vision input) UDP ([Tutorial básico e didático de TCP/IP](https://vcansimplify.wordpress.com/2013/03/14/c-socket-tutorial-echo-server/))
- (Control e Intel I/O) [Thread](http://baptiste-wicht.com/posts/2012/03/cpp11-concurrency-part1-start-threads.html)