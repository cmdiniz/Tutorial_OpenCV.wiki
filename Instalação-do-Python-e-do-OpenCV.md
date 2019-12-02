# Python3
Alguns sistemas operacionais, como o Windows, o interpretador da linguagem de programação Python não vêm instalado por padrão. Todavia, existem instaladores disponíveis de versões pré-compiladas da linguagem para instalação. Nesta seção, você aprenderá como instalar a linguagem de programação nos três principais sistemas operacionais modernos: Windows, Linux e macOS.

<details><summary><strong>Windows</strong></summary>

- Faça o download da versão mais recente do instalador para o sistema operacional acessando este [link](www.python.org/downloads). A versão mais recente da linguagem de programação disponibilizada até a última edição deste documento é a do Python 3.7.4.
- Execute o arquivo de instalação e marque a opção “Add Python 3.x to PATH”, como mostra a figura abaixo.
![](https://i.imgur.com/E7bRnRe.png)
- Se tudo der certo, você deverá ver uma tela conforme a figura abaixo.
![](https://i.imgur.com/62usiEM.png)

</details>

<details><summary><strong>Linux (terminal)</strong></summary>

- Antes de mais nada, tenha certeza que o seu sistema operacional está atualizado. Para isso, execute como administrador o seguinte comando no terminal: `sudo apt update`.
- Assim que o sistema atualizar, execute o seguinte comando para fazer a instalação do Python: `sudo apt install python3.7`. Se tudo correr como planejado, o terminal não apresentará nenhum erro. Para verificar se a instalação teve êxito, execute o seguinte comando: `python3.7 --version`. Se tudo correu bem, o terminal deve exibir a versão instalada da linguagem de programação. 
- Como mostrado na figura abaixo.<br>
![](https://i.imgur.com/Nl9oQwb.png)

</details>

<details><summary><strong>Mac</strong></summary>

- Assim como o Windows, o macOS possui um instalador gráfico. Ele pode ser baixado acessando este [link](www.python.org/downloads) e escolhendo a opção referente ao macOS.
- Assim que o download for efetuado, você deverá executar o arquivo de instalação, que contém a extensão .dmg. A instalação será feita de maneira semelhante ao Windows, sem a necessidade de marcar a opção "Add Python 3.7 to PATH", visto que o sistema faz isso de forma automática.

</details>

Se tudo der certo, a partir de agora você poderá desenvolver utilizando a linguagem de programação e terá disponível o instalador de pacotes do Python, chamado de PIP. É por ele que a instalação de dependências necessárias é efetuada. Para instalar um pacote, utiliza-se o comando `pip3 install <nome do pacote>`. Uma busca na internet e você encontrará uma vasta gama de pacotes para as mais diversas aplicações. Neste caso, estamos tratando exclusivamente de imagens, então necessitamos de algumas dependências, bem como da biblioteca para tratamento de imagens do Python, chamada de OpenCV.


# OpenCV, Matplotlib e NumPy

### OpenCV
- `pip3 install opencv-python`

### Matplotlib 
- `pip3 install matplotlib`

### NumPy
- `pip3 install numpy`