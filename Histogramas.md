Um histograma é uma representação gráfica da distribuição de intensidade de pixels de uma imagem. Ele mostra a quantificação do número de pixels para cada valor de intensidade considerado (0-255, para uma imagem em escala de cinza, por exemplo). O valor da intensidade normalmente é representado no eixo x e a quantidade de pixels no eixo y, conforme o exemplo abaixo:

<img src="https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Histogramas/histogram_example.png" width="450" class="center">


Ao observar um histograma é possível inferir sobre o contraste, brilho, distribuição de intensidade, etc, de uma imagem. A região mais à esquerda do histograma representa os pixels mais escuros e a região da direita, os mais claros.

Além de obter informações é possível também modificar imagens através de alterações nos seus histogramas. O OpenCV fornece várias funções prontas para estes tipos de tratamento, conforme veremos a seguir.


## Calcular e Plotar Histogramas

Para calcular e plotar o histograma de uma imagem, o OpenCv fornece a função **_cv.calcHist()_**, cujos parâmetros são:

```python3
hist = cv.calcHist(images, channels, mask, histSize, ranges[, hist[, accumulate]])
```
* **images**: Tipo do array da imagem original: uint8(CV_8U), uint16(CV_U16) ou float32(CV_32F). Deve ser colocado entre colchetes “[]”;
* **channels**: É o índice do canal para o qual calculamos o histograma. Por exemplo, se a entrada for uma imagem em escala de cinza, seu valor será [0]. Para imagem colorida, você pode passar [0], [1] ou [2] para calcular o histograma dos canais azul, verde ou vermelho, respectivamente. O valor também deve ser passado entre colchetes.
* **mask**: parâmetro para aplicar uma máscara à imagem. Para calcular o histograma da imagem completa, basta passar o valor "None". Mas se você deseja encontrar o histograma de uma região específica da imagem, é necessário criar uma imagem de máscara (tipo InputArray) e passá-la neste parâmetro;
* **histSize**: Tamanho do “BIN” (número de intervalos, ou sub-partes, de intensidade dos pixels). O valor deve ser enviado entre colchetes. Para escala completa, considera-se [256].
* **range**: limite inferior e superior. Normalmente é [0,256].

Abaixo segue um exemplo de código para o cálculo de histograma de uma imagem em escala de cinza:

```python3
import cv2
from matplotlib import pyplot as plt

img = cv2.imread('lena_gray_256.tif')
hist = cv2.calcHist([img], [0], None, [256], [0, 256])
plt.plot(hist)
plt.show()
```
|Imagem em escala de cinza | Histograma  |
| ------ | ------ |
| ![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Histogramas/lena_gray_256.png)| ![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Histogramas/histogram_gray_2.png)|

Este outro exemplo demonstra como se calcula um histograma de uma imagem colorida, onde é gerado uma linha para cada cor RGB:

```python3
import cv2
from matplotlib import pyplot as plt

img = cv2.imread("lena_color_256.tif")
color = ('b', 'g', 'r')

for i, col in enumerate(color):
    hist = cv2.calcHist([img], [i], None, [256], [0,256])
    plt.plot(hist, color=col)
    plt.xlim([0,256])
plt.show()
```
|Imagem colorida | Histograma  |
| ------ | ------ |
| ![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Histogramas/lena_color_256.png)| ![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Histogramas/histogram_color.png)|

## Equalização de Histogramas

A equalização é um método utilizado para melhorar o contraste de uma imagem, aumentando sua faixa de intensidade. 

Se considerarmos uma imagem cujos valores de intensidade dos pixels estejam limitados apenas a um intervalo específico de valores, provavelmente não apresentará um bom contraste pois os pixels irão ter intensidades muitos semelhantes. Portanto um histograma de uma boa imagem deve ter pixels distribuídos em todas as regiões do gráfico.  A equalização é o processo de alongar o histograma de uma imagem para qualquer das extremidades do gráfico, melhorando o contraste da mesma conforme mostrado abaixo:

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Histogramas/histeq.jpg)

O OpenCV fornece uma função de equalização de imagens em escala de cinza:

```python3
dst=cv.equalizeHist(src[, dst])
```
* **src**: Imagem em escala de cinza  (8-bits/1 canal)
* **dst**: Imagem resultante de mesmo tamanho e tipo que a imagem original (src)

A função **_cv.equalizeHist()_** equaliza o histograma de uma dada imagem, seguindo o seguinte algoritmo:
1. Calcula o histograma **_H_** da imagem “src”;
2. Nomaliza o histograma de maneira que a soma de seus ‘BINs’ seja igual a 255;
3. Calcula a integral do histograma:

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Histogramas/equation1.png)

4. Por fim, trasforma a imagem usando **_H’_** como uma Look-up table (LUT):

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Histogramas/equation2.png)

Abaixo segue um exemplo de código de aplicação da equalização mostrando as diferenças das imagens e de seus respectivos histogramas:

```python3
import cv2
from matplotlib import pyplot as plt

#Mostra imagem original
imagem_orig = cv2.imread('lena_gray_512.tif')
cv2.imshow('Imagem original', imagem_orig)
cv2.waitKey(0)
cv2.destroyAllWindows()

#Mostra histograma original
plt.hist(imagem_orig.ravel(),256,[0,256])
plt.show()

#Equalização
imagem = cv2.cvtColor(imagem_orig, cv2.COLOR_BGR2YUV)
imagem[:, :, 0] = cv2.equalizeHist(imagem[:, :, 0])
imagem_eq = cv2.cvtColor(imagem, cv2.COLOR_YUV2BGR)

#Mostra imagem equalizada
cv2.imshow('Imagem equalizada', imagem_eq)
cv2.waitKey(0)
cv2.destroyAllWindows()

#Mostra histograma equalizado
plt.hist(imagem_eq.ravel(),256,[0,256])
plt.show()
```
|Imagem original| Histograma original |
| ------ | ------ |
| ![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Histogramas/lena_gray_512.png)| ![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Histogramas/histograma_original.png)|

|Imagem equalizada| Histograma equalizado |
| ------ | ------ |
| ![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Histogramas/img_equalizada.png)| ![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Histogramas/histograma_equalizado.png)|

## CLAHE (Contrast Limited Adaptive Histogram Equalization)

O método de equalização de histograma mostrado anteriormente considera para os cálculos o contraste global da imagem. Em casos onde há uma região específica onde a intensidade dos pixels difere bastante do restante da imagem, a equalização global do histograma pode piorar a visualização desta região.

Este caso pode ser evidenciado no exemplo abaixo, onde percebe-se que a equalização tirou os detalhes da estátua no plano frontal da imagem:

|Imagem original| Histograma original |
| ------ | ------ |
| ![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Histogramas/room.png)| ![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Histogramas/room_hist.png)|

|Imagem equalizada| Histograma equalizado |
| ------ | ------ |
| ![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Histogramas/room_eq.png)| ![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Histogramas/room_hist_eq.png)|

Para esses casos pode-se utilizar o algoritmo de equalização de histograma adaptativo (CLAHE). Nele, a imagem é dividida em pequenos blocos chamados "tiles" que, no OpenCV possuem o tamanho padrão de 8x8. Então é feita a equalização de histograma em cada um desses pequenos blocos da imagem. Um dos problemas que poderia surgir disso é a amplificação de ruído então, para evitar essa amplificação é aplicada uma limitação de contraste em cada bloco logo após a geração do histograma (pré-equalização).
Se qualquer ‘BIN’ (ver definição acima) do histograma estiver acima do limite de contraste especificado (por padrão 40 no OpenCV), esses pixels são cortados e distribuídos uniformemente para outros BINs antes da equalização do histograma. Após a equalização, para remover artefatos nas bordas do bloco, é aplicada a interpolação bilinear.

No OpenCV, a função **_cv.createCLAHE()_** pode ser utilizada para gerar um objeto CLAHE, que será aplicado a uma imagem.

```python3
retval = cv.createCLAHE([, clipLimit[, tileGridSize]])
```
* **clipLimit**: Valor limite de contraste (padrão = 40.0)
* **tileGridSize**: Tamanho dos 'tiles' que serão equalizados individualmente (padrão = Size(8,8))

O trecho de código abaixo mostra como aplicar o CLAHE no OpenCV:

```python3
import cv2
import numpy as np

img = cv2.imread('room.tif',0)

# Cria um objeto CLAHE e aplica-o à imagem
clahe = cv2.createCLAHE(clipLimit=2.0, tileGridSize=(8,8))
cl1 = clahe.apply(img)

cv2.imshow('Imagem pós-CLAHE', cl1)
cv2.waitKey(0)
```
O resultado final mostra uma melhora na equalização, especialmente na região da estátua:

|Imagem pós-CLAHE| Histograma pós-CLAHE|
| ------ | ------ |
| ![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Histogramas/room_clahe.png)| ![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Histogramas/room_hist_clahe.png)|

***
[Anterior](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Transforma%C3%A7%C3%B5es-de-intensidade) | 
[Próxima](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Filtragem-espacial)