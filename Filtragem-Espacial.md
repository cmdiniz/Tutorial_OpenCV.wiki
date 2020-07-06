Os filtros espaciais são matrizes que percorrem toda a imagem alterando os valores dos pixels, a fim de corrigir, suavizar ou realçar determinadas regiões. Essas matrizes, denominadas máscaras ou núcleos, atuam modificando os valores referentes ao nível de cinza de cada pixel da imagem.

Esse procedimento de deslocamento da máscara sobre a imagem que efetua as devidas operações é denominado convolução.

## Filtro de média (blur)

O filtro de média é um filtro linear, utilizado para suavização de imagens. Ele substitui cada pixel da imagem pelo valor médio de sua vizinhança. Quanto maior a ordem da matriz que representa a máscara, maior será o número de pixels vizinhos considerados, logo, mais intenso será o efeito de suavização.

O filtro de média pode ser aplicado pela função blur da biblioteca OpenCV, que requer apenas dois parâmetros. O primeiro refere-se à imagem que será submetida ao filtro, o segundo, à dimensão da máscara que será aplicada. 

O código seguinte exemplifica como realizar a aplicação do filtro de média:

```python3
import cv2
import matplotlib.image as image
import matplotlib.pyplot as plt

fig,axis = plt.subplots(figsize = (24,10))

imgOriginal = image.imread('woman_blonde.jpg')
imgTratada = cv2.blur(imgOriginal,(15, 15))
plt.style.use("dark_background")

plt.subplot(2,4,1)
plt.imshow(imgOriginal)
plt.title('Imagem Original')

plt.subplot(2,4,2)
plt.imshow(imgTratada)
plt.title('Imagem Tratada')

```

Resultado 

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Filtragem%20espacial/woman_blur.jpg)

## Filtro de Mediana (medianBlur)

O filtro de mediana é uma técnica de filtragem digital, geralmente usada para remover o ruído substituindo cada pixel de entrada pela mediana das entradas dos pixels vizinhos. Na maioria dos casos a mediana é fácil de ser definida, correspondendo ao valor do meio, para um número ímpar de entradas. Esse procedimento se mostra extremamente eficiente na remoção de ruídos do tipo "salt and pepper".
Outro fato interessante de ser mencionado é que, para o caso do filtro gaussiano, por exemplo, o valor filtrado para o elemento central pode ser um valor não existente na imagem original. No entanto, esse não é o caso na filtragem mediana, pois o elemento central é sempre substituído por algum valor de pixel da imagem. Isso reduz o ruído de maneira efetiva.
A função utilizada nesse exemplo é "cv2.medianBlur ()". Essa que calcula a mediana de todos os pixels sob a janela do kernel e o pixel central é substituído pelo valor mediano citado. Essa função conta com dois parâmetros de entrada: a imagem que irá ser processada e o tamanho do kernel. No caso do último parâmetro citado, este deve apresentar um número ímpar positivo. Isso porque, na ocorrência de um número par de entradas, há mais de uma mediana possível.
Observe o código do exemplo abaixo:

```python3
#importando bibliotecas#
import cv2
import matplotlib.pyplot as plt 

#funcao para redimensionar e exibir as imagens#
def display_img(img,cmap='gray'):
    fig = plt.figure(figsize=(12,10))
    ax = fig.add_subplot(111)
    ax.imshow(img,cmap)
    
#faz a leitura da imagem de entrada
img = cv2.imread("img.tif",0)
display_img(img)

#aplica o filtro de mediana na imagem#
median = cv2.medianBlur(img, 15)#numero de entradas ímpar positivo
display_img(median)

```
Resultado

<img src="https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Filtragem%20espacial/img.png" alt="Imagem original" width="300">
<img src="https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Filtragem%20espacial/img_median.png" alt="Imagem resultante" width="300">

## Filtragem Gaussiana (GaussianBlur) 

Assim como o filtro de média, o gaussiano também é um filtro linear. Este apresenta bons resultados no tratamento de imagens com ruído gaussiano. Sua aplicação com a biblioteca OpenCV pode ser realizada pelo método "GaussianBlur".

Três parâmetros são necessários para execução desse método. O primeiro deles é a imagem a ser tratada; o segundo, a dimensão da matriz que representa a máscara de filtragem; e o último, o grau de suavização. É recomendado que a máscara seja uma matriz quadrada, com número ímpar de linhas e colunas. Quanto maior a dimensão da máscara, maior será o efeito do filtro sobre a imagem. 

O código seguinte exemplifica a aplicação do filtro gaussiano com o método GaussianBlur.

```python3
import cv2
import matplotlib.image as image
import matplotlib.pyplot as plt

fig,axis = plt.subplots(figsize = (24,10))

imgOriginal = image.imread('woman_blonde.jpg')
imgTratada = cv2.GaussianBlur(imgOriginal,(15,15), 0)
plt.style.use("dark_background")

plt.subplot(2,4,1)
plt.imshow(imgOriginal)
plt.title('Imagem Original')

plt.subplot(2,4,2)
plt.imshow(imgTratada)
plt.title('Imagem Tratada')

```
Resultado

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Filtragem%20espacial/woman_gaussianblur.jpg)

Diferente do filtro de média, o filtro gaussiano possui um parâmetro que define o grau de suavização. Esse parâmetro, denominado sigma, refere-se ao desvio padrão da função gaussiana. Na prática, quanto maior o valor desse parâmetro, mais intensa será a suavização. O valor de sigma é definido por um número inteiro positivo.

A figura a seguir demonstra como a variação do parâmetro de intensidade e a ordem da matriz que representa a máscara influenciam no efeito do filtro sobre a imagem.

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Filtragem%20espacial/woman_gaussianblur_2.jpg)

A primeira imagem da figura, da esquerda para a direita, apresenta o arquivo original. A segunda representa a imagem original após ser submetido ao filtro gaussiano, com máscara de ordem 41x41 e sigma igual 4. A última imagem demonstra a suavização desse mesmo arquivo, com a máscara de ordem 81x81 e sigma igual a 8.

A seguir será demonstrada a eficiência do filtro gaussiano para o tratamento de imagens com ruído. A figura seguinte apresenta duas imagens. A da esquerda exibe ema fotografia com ruído gaussiano e, a da direita, existe a mesma fotografia após o tratamento com o filtro com máscara 5x5 e sigma igual a 18.

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Filtragem%20espacial/boat_1.jpg)


## BilateralFilter

De todos os filtros que são utilizados, o filtro BiLateral é o mais utilizado para quem tem o objetivo de suavizar a imagem preservando seus detalhes de bordas e contornos. Seu processo de suavização é semelhante ao gaussiano,
O filtro pode ser aplicado utilizado o metodo bilateralfilter da biblioteca OpenCV. Para funcionar corretamete
é necessário passar 4 parâmetros: Primeiro é a imagem a ser tratada, tamanho do filtro (Quanto maior o tamanho
do filtro mais lento a execução do metodo), terceiro seria o sigma color e o quarto seria o sigma space. 

```python3
import cv2 
import matplotlib.image as image

import matplotlib.pyplot as plt


fig,axis = plt.subplots(figsize = (24,10))

imagem = image.imread('lena.tif') 
imgOriginal = cv2.cvtColor(imgOriginal, cv2.COLOR_BGR2RGB)
bilateralFilter = cv2.bilateralFilter(imgOriginal,35,70,50)

plt.subplot(2,4,1) 
plt.imshow(imgOriginal)
plt.title('Imagem Original')

plt.subplot(2,4,2) 
plt.imshow(bilateralFilter)
plt.title('Imagem bilateralFilter')
```

Resultado:
![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Filtragem%20espacial/lenabilateralfilter.PNG)

## Sobel
É um filtro utilizado para realçar os contornos da imagem. Esse filtro não linear realça linhas vertificais  e horizontais
mais escuras que o fundo, sem realçar pontos isolados.
o Fltro de Sobel pode ser aplicado pela Função Sobel da Biblioteca OpenCV. É requerido 5 parâmetros:
a imagem, varivel que armazenarrá o valor que representa o pixel,o terceiro e quarto parâmetro definem o realce que será aplicado e o quinto é o tamanho da mascara da filtragem.

```python3
import cv2 
import matplotlib.image as image

import matplotlib.pyplot as plt


fig,axis = plt.subplots(figsize = (24,10))

imagem = image.imread('lena.tif') 
imgOriginal = cv2.cvtColor(imgOriginal, cv2.COLOR_BGR2RGB)
Sobel = cv2.Sobel(imgOriginal,0,0,1,ksize=5)

plt.subplot(2,4,1) 
plt.imshow(imgOriginal)
plt.title('Imagem Original')

plt.subplot(2,4,2) 
plt.imshow(Sobel)
plt.title('Imagem Sobel')
```
Resultado:
![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Filtragem%20espacial/lenasobel.PNG)

## Operado Canny de detecção de bordas ("Filtro" de Canny)

Esse operador é amplamente utilizado e ainda é considerado "estado da arte" na detecção de bordas. O método tenta alcançar uma boa localização das arestas, além de fornecer apenas uma única marcação em cada borda. Em sua essência, o "filtro" Canny é um método de gradiente, baseado em derivadas usando também o método de zero crossing
para localizar as borda. De certa forma, o detector Canny usa um conjunto de filtros orientados, mesclando várias resoluções de imagem e os resultados individuais em um mapa de borda comum. Além disso, o algoritmo não apenas gera um mapa de borda binário, bem como também cadeias conectadas de pixels de borda, o que simplifica bastante as etapas de processamento. Assim, mesmo em sua forma básica (de escala única), o operador Canny é frequentemente preferido em relação a outros métodos de detecção de borda.

```python3
#importando bibliotecas#
import cv2
import matplotlib.pyplot as plt 

#funcao para redimensionar e exibir as imagens#
def display_img(img,cmap='gray'):
    fig = plt.figure(figsize=(12,10))
    ax = fig.add_subplot(111)
    ax.imshow(img,cmap)
    
#leitura da imagem de entrada
img = cv2.imread("img.tif",0)
display_img(img)

#Operador Canny
edges = cv2.Canny(img,100,200)
#exibe os resultados
plt.subplot(121),plt.imshow(img,cmap = 'gray')
plt.title('Imagem Original'), plt.xticks([]), plt.yticks([])
plt.subplot(122),plt.imshow(edges,cmap = 'gray')
plt.title('Imagem Resultante'), plt.xticks([]), plt.yticks([])
```
Resultado

<img src="https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Filtragem%20espacial/canny.png" alt="Imagem original" width="800">



## Laplacian
O Filtro Laplaciano é utilizada para realçar as border ou descontinuidades na imagem, porém ameniza regiões com nivel cinza constante.
A primeira imagem a da figura da esquerda é a original e a da direita representa a imagem que foi tratada juntamente com o filtro.
Para utilizar esse filtro é necessário dois parâmetros: A  imagem e o grau de realce.
```python3
import cv2 
import matplotlib.image as image

import matplotlib.pyplot as plt


fig,axis = plt.subplots(figsize = (24,10))

imagem = image.imread('lena.tif') 
imgOriginal = cv2.cvtColor(imgOriginal, cv2.COLOR_BGR2RGB)
Laplacian = cv2.Laplacian(imgOriginal,5)

plt.subplot(2,4,1) 
plt.imshow(imgOriginal)
plt.title('Imagem Original')

plt.subplot(2,4,2) 
plt.imshow(Laplacian)
plt.title('Imagem Laplacian')
```
Resultado:
![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Filtragem%20espacial/lenalaplacian.PNG)
## Filtro2D

Para a utilização deste metodo é utilizado 3 parâmetros : A imagem de entrada, profundidade desejada da imagem de saida 
e o kernel da imagem.

```python3
import cv2 
import matplotlib.image as image

import matplotlib.pyplot as plt


fig,axis = plt.subplots(figsize = (24,10))

imagem = image.imread('lena.tif') 
imgOriginal = cv2.cvtColor(imgOriginal, cv2.COLOR_BGR2RGB)
filter2D = cv2.filter2D(imgOriginal,-25,5)

plt.subplot(2,4,1) 
plt.imshow(imgOriginal)
plt.title('Imagem Original')

plt.subplot(2,4,2) 
plt.imshow(filter2D)
plt.title('Imagem filter2D')
```

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Filtragem%20espacial/lenafiltro2D.PNG)
***
[Anterior](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Histogramas) | 
[Próxima](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Transformada-de-Fourier-e-filtragem-no-dom%C3%ADnio-da-frequ%C3%AAncia)