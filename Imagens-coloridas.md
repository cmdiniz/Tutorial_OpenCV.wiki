## Apresentação:
A utilização da cor no processamento de Imagem é motivado por dois fatores principais. Para começar, a cor é um poderoso descritor que muitas vezes simplifica a identificação do objeto e sua extração de uma cena. Em segundo lugar, os seres humanos são capazes de discernir milhares de tons e intensidade de cor, em comparação com apenas duas duzias de tons de cinza. Esse segundo fator é particularmente importante na análise manual (isto é, realizada por seres humanos) de imagem.

## Métodos de Crescimento de Regiões:

### Merging e Splint

Primeiro importar as Bibliotecas, e leremos uma imagem usando cv2.imread.

![](https://i.imgur.com/aTKRVKd.png)

Agora, como é uma imagem colorida, ela consiste em três canais, a saber, RGB (vermelho, verde e azul), mas no caso do OpenCV, será BGR, pois o OpenCV usa esse formato de cor.
Agora podemos dividir esta imagem em canais individuais usando o comando cv2.imsplit.

![](https://i.imgur.com/WWzV4DX.png)

O código acima divide a imagem colorida em canais individuais e exibe cada imagem de canal.
Observe que usamos b, g, r em vez de r, b, g ao salvar os canais individuais do comando split, pois o OpenCV usa esse formato de cor.
Agora também podemos mesclar canais de cores individuais para formar uma imagem colorida.

![](https://i.imgur.com/BauKXZs.png)

O código acima mesclará canais individuais em uma única imagem colorida e exibirá a imagem.

# Imagem Original
![](https://i.imgur.com/boLwrFA.png)

## B
![](https://i.imgur.com/ptwKPoa.png)

## G
![](https://i.imgur.com/KStKmLQ.png)

## R
![](https://i.imgur.com/7Ahnwqt.png)

## Funções:
__________________________________________
### Função cvtColor

Função Utilizada para converter de BGR para RGB Importaremos a biblioteca PILL e leremos a Imagem.

![](https://i.imgur.com/RdXdTRA.png)

Vários espaços de cores como RGB, BGR, HSV podem ser mutuamente convertidos usando a função OpenCV cvtColor().
A função cv2.COLOR_BGR2RGB converte BGR em RGB, quando convertido em RGB, a imagem será salva na pasta selecionada.

![](https://i.imgur.com/12sq1ny.png)

## Imagem em RGB.

![](https://i.imgur.com/S79sFQP.png)


_________________________________________________________________________

### Função imshow e imwrite
A função imwrite()é usada para gravar uma imagem na memória no disco e a função imshow() e usada para exibir uma imagem na memória.

Carrega uma imagem usando 'imread' especificando o caminho para a imagem 

![](https://i.imgur.com/v8ejkqE.png)

Nosso arquivo 'teste.png' agora está carregado e armazenado em uma variável.
Para exibir nossa variável, usamos 'imshow' 
O primeiro parâmetro será título mostrado na janela da imagem, o segundo parâmetro é a variável da imagem. 

![](https://i.imgur.com/E3qqJ4e.png)

A função 'waitKey' nos permite aguardar um pressionamento de tecla  quando uma janela de imagem é aberta ao deixá-la em branco, ela apenas espera que qualquer tecla seja pressionada antes de continuar. 
Colocando números (exceto 0), podemos especificar um atraso para quanto tempo você mantém a janela aberta (o tempo está em milissegundos aqui.

A função destroyAllWindows fecha todas as janelas abertas 

![](https://i.imgur.com/eveaQSC.png)

Imprimi cada dimensão da imagem

![](https://i.imgur.com/N0jGNCw.png)

Salva a Imagem

![](https://i.imgur.com/jLqklc2.png)

# Resultado

![](https://i.imgur.com/Sev9u1q.png)

![](https://i.imgur.com/IT3GmmA.png)

## Identificação de Cores:

As imagens coloridas são representadas primordialmente por espaço de cores. Esses padrões basicamente descrevem o intervalo de cores através de coordenadas numéricas. Dois dos principais espaços de cores que podemos citar, são: RGB (vermelho, verde, azul) e HSV (matiz, saturação, valor).

O espaço RGB basicamente descreve as cores como uma tupla de três componentes. Cada componente pode assumir um valor entre 0 e 255. Para as coordenadas (0, 0, 0), temos a representação de preto, enquanto para (255, 255, 255) representa-se o branco. Com base nessas lógica, para representar apenas uma cor, o valor de uma das coordenadas deve ser máximo, enquanto o restante deve ser nulo. Por exemplo, para retratar apenas azul na tela, precisaríamos das cordenadas (0,0,255), ou seja, R (Red) = 0, G (Green) = 0 e B (Blue) = 255.

No caso do espaço HSV, a componente de Matiz (Hue), define qual será a cor dentro de um amplo espectro, podendo atingir valores de 0 a 360 ou variando de 0 a 100% dependendo da aplicação. Para a Saturação (saturation), temos um mecanismo de controle da adição de tom de cinza na imagem, ou seja, quanto menor esse valor, maior será a mistura de cinza na cor. Essa propriedade varia em uma escala de 0 a 100%. Por fim, temos o controle de brilho (brightness). Esse que, como sugere o nome, define o brilho da cor escolhida, em uma escala que também varia de 0 a 100%.

### Limiarização de cores em HSV

Abaixo seguem o código utilizado, bem como a imagem original e a máscara resultante do procedimento.

```python3
#importando bibliotecas#
import cv2
import numpy as np

#Faz a leitura da imagem
img = cv2.imread('FigP0606(color_bars).tif')
#Converte a imagem das coordenadas BGR para HSV
hsv = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)
#Define os limites inferiores e superiores (respectivamente)
#Para detectar a cor azul
lower_range = np.array([110,50,50])
upper_range = np.array([130,255,255])
#Cria a máscara da Imagem
mask = cv2.inRange(hsv, lower_range, upper_range)
#Exibe a imagem original e a máscara de "detecção"
cv2.imshow('image', img)
cv2.imshow('mask', mask)
#Permite visualizar e fechar as imagens 
cv2.waitKey(0)
cv2.destroyAllWindows()

```
<img src="https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Imagem%20colorida/img.png" alt="Imagem original" width="300">
<img src="https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Imagem%20colorida/mask.png" alt="Imagem original" width="300">

Outra maneira de realizar a limiarização de imagens coloridas e exibir o objeto de interesse com a cor original é utilizando a função cv2.inRange(imagem, lower_range, lower_range). Conforme ilustrado dentro dos parâmetros, o primeiro argumento é a imagem de entrada, enquanto os dois parâmetros seguintes referem-se aos limites inferior e superior para a cor desejada. 
Para esse exemplo, iremos usar a cor verde. Abaixo podemos observar um exemplo de código, bem como a imagem resultante considerando a mesma imagem de entrada do exemplo anterior.

```python3
#importando bibliotecas#
import cv2
import numpy as np

#Faz a leitura da imagem
img = cv2.imread("img.png")
#Converte a imagem das coordenadas BGR para HSV
hsv = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)
#Cria a máscara com base na função cv2.inRange para os limites estabelecidos
mask = cv2.inRange(hsv, (36, 25, 25), (70, 255,255))
#Remove o segmento verde da imagem usando a máscara como referência
imask = mask>0
img_green = np.zeros_like(img, np.uint8)
img_green[imask] = img[imask]
#Salva a imagem resultante em um arquivo separado
cv2.imwrite("img_resulante.png", img_green)

```
<img src="https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Imagem%20colorida/green.png" alt="Imagem original" width="300">

É possível que esses limites sejam ajustados para que consigam abranger uma variedade maior de cores. Por exemplo, apenas alterando os valores da linha de código abaixo, podemos definir um limite inferior diferente, direcionando a região de interesse para tons de amarelo também.

```python3
#Altera o limite para ajustar uma nova região de interesse.
mask = cv2.inRange(hsv, (10, 10, 10), (70, 255,255))
```
<img src="https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Imagem%20colorida/yellow_green.png" alt="Imagem original" width="300">

O mesmo pode ser feito trabalhando no limite superior das tonalidades "toleradas" pela limiarização.

```python3
#Altera o limite para ajustar uma nova região de interesse.
mask = cv2.inRange(hsv, (10, 10, 10), (140, 255,255))
```
<img src="https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Imagem%20colorida/img_resulante.png" alt="Imagem original" width="300">

***
[Anterior](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Transformada-de-Fourier-e-filtragem-no-dom%C3%ADnio-da-frequ%C3%AAncia) | 
[Próxima](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Opera%C3%A7%C3%B5es-morfol%C3%B3gicas)