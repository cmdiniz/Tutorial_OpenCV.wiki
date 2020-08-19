Nessa seção você aprenderá como fazer a instalação do compilador da linguagem de programação Python, assim como a biblioteca OpenCV e alguns de seus utilitários.

# Python 3
Em alguns sistemas operacionais, como o Windows, o interpretador da linguagem não vem instalado por padrão. Todavia, existem instaladores disponíveis de versões pré-compiladas do Python para instalação. A seguir você aprenderá como instalar o compilador da linguagem nos três principais sistemas operacionais modernos: Windows, Linux e macOS.

<details><summary><strong>Windows</strong></summary>

- Faça o download da versão mais recente do instalador para o sistema operacional clicando [aqui](http://www.python.org/downloads). A versão mais recente da linguagem disponibilizada até a última edição deste documento é a 3.8.
- Execute o arquivo de instalação e marque a opção “Add Python 3.x to PATH”, como mostra a figura abaixo.
![](https://i.imgur.com/E7bRnRe.png)
- Se tudo der certo, você deverá ver a tela conforme a figura abaixo.
![](https://i.imgur.com/62usiEM.png)

</details>

<details><summary><strong>Linux (terminal)</strong></summary>

Ubuntu:

- Antes de mais nada, tenha certeza que o seu sistema operacional está atualizado. Para isso, execute como administrador o seguinte comando no terminal: 

`sudo apt update`.

- Algumas distribuições, como Ubuntu, já vem com o Python 3 instalado por padrão. Para descobrir, basta executar o seguinte comando no modo usuário:

`which python`

ou

`python3 --version`

- Se seu sistema operacional não tiver o Python 3 instalado, após que o sistema atualizar, execute o seguinte comando para fazer a instalação do Python 3: 

`sudo apt install python3`. 

Se tudo correr como planejado, o terminal não apresentará nenhum erro. Para verificar se a instalação teve êxito, execute o seguinte comando: 

`python3 --version`. 

Se tudo correu bem, o terminal deve exibir a versão instalada do Python 3.<br>

É necessário também realizar a instalação, ou fazer a atualização, do sistema de gerenciamento de pacotes do Python, o pip.

Para realizar a instalação do pip, digite o seguinte comando no modo usuário:

`sudo apt install python3-pip`

Para realizar a atualização do pip, digite o seguinte comando no modo usuário:

`pip3 install --upgrade pip`

</details>

<details><summary><strong>MacOS</strong></summary>

- Assim como o Windows, o macOS possui um instalador gráfico. Ele pode ser baixado [aqui](http://www.python.org/downloads), escolhendo a opção referente ao macOS.
- Ao finalizar o download do arquivo, você deverá executar o arquivo de instalação que contém a extensão .dmg. A instalação será feita de maneira semelhante ao Windows, sem a necessidade de marcar a opção "Add Python 3.7 to PATH", visto que o sistema faz isso de forma automática. 

_Note que, se você estiver rodando a última versão do sistema, o macOS 10.15 (Catalina), você não necessita fazer o download do Python visto que ele já vem instalado por padrão._

</details>

Se tudo der certo, a partir de agora você poderá desenvolver aplicações utilizando a linguagem e terá disponível o instalador de pacotes do Python, chamado de PIP, a disposição. É por ele que a instalação de pacotes e dependências necessárias é efetuada. Para instalar um pacote, utiliza-se o comando `pip3 install <nome do pacote>`. Uma busca na internet e você encontrará uma vasta gama de pacotes para as mais diversas aplicações. Neste caso, estamos tratando exclusivamente de imagens, então necessitamos de algumas dependências, bem como da biblioteca para tratamento de imagens do Python, chamada de OpenCV.

# OpenCV, Matplotlib e NumPy

Para fazer a instalação dos seguintes pacotes, basta executar os comandos a seguir no prompt de comando do Windows ou nos terminais do macOS ou Linux.

### OpenCV
- `pip3 install opencv-python`

### Matplotlib 
- `pip3 install matplotlib`

### NumPy
- `pip3 install numpy`

***
[Próxima](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Iniciando-no-OpenCV)