Um histograma é uma representação gráfica da distribuição de intensidade de pixels de uma imagem. Ele mostra a quantificação do número de pixels para cada valor de intensidade considerado (0-255, para uma imagem em escala de cinza, por exemplo). O valor da intensidade normalmente é representado no eixo x e a quantidade de pixels no eixo y, conforme o exemplo abaixo:

<img src="https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Histogramas/histogram_example.png" width="450" class="center">


Ao observar um histograma é possível inferir sobre o contraste, brilho, distribuição de intensidade, etc, de uma imagem. A região mais à esquerda do histograma representa os pixels mais escuros e a região da direita, os mais claros.

Além de obter informações é possível também, modificar imagens, através de alterações nos seus histogramas. O OpenCV fornece várias funções prontas para estes tipos de tratamento, conforme veremos a seguir.


## Calcular e Plotar Histogramas

Para calcular e plotar o histograma de uma imagem, o OpenCv fornece a função **_cv.calcHist()_**, cujos parâmetros são:

```python3
hist = cv.calcHist(images, channels, mask, histSize, ranges[, hist[, accumulate]])
```
* **images**: Tipo do array da imagem fonte uint8(CV_8U), uint16(CV_U16) ou float32(CV_32F). Deve ser colocado entre colchetes “[]”;
* **channels**: É o índice do canal para o qual calculamos o histograma. Por exemplo, se a entrada for uma imagem em escala de cinza, seu valor será [0]. Para imagem colorida, você pode passar [0], [1] ou [2] para calcular o histograma dos canais azul, verde ou vermelho, respectivamente. O valor também deve ser passado entre colchetes.
* **mask**: parâmetro para aplicar uma máscara à imagem. Para calcular o histograma da imagem completa, basta passar o valor "None". Mas se você deseja encontrar o histograma de uma região específica da imagem, é necessário criar uma imagem de máscara (tipo InputArray) e passá-la neste parâmetro;
* **histSize**: Tamanho do “BIN” (número de intervalos, ou sub-partes, de intensidade dos pixels). O valor deve ser enviado entre colchetes. Para escala completa, considera-se [256].
* **range**: limite inferior e superior. Normalmente é [0,256].

Abaixo segue um exemplo de código para o cálculo de histograma de uma imagem em escala de cinza:

```python3
import cv2
from matplotlib import pyplot as plt

img = cv2.imread('lena_gray_256.tif',0)
plt.hist(img.ravel(),256,[0,256])
plt.show()
```
|Imagem em escala de cinza | Histograma  |
| ------ | ------ |
| ![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Histogramas/lena_gray_256.png)| ![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Histogramas/histogram_gray.png)|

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

--------------
Os histogramas são ferramentas de extrema importância na análise de uma determinada imagem, visto que a partir do gráfico conseguimos adquirir muitas informações, como o nível de contraste, intensidade e etc.
 
A utilização do histograma irá demonstrar a distribuição de pixeis em forma de gráfico e utilizando a distribuição de cores RGB.

Para gerar o histograma de uma imagem, basta utilizar o seguinte código:

```python3
histr = cv2.calcHist([img],[i],None,[256],[0,256]) 
```

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Histogramas/histograma.gif)

## Equalização de histogramas

Nos dias de hoje, provavelmente todas as imagens digitais passam por uma equalização. A equalização permite melhorar os atributos de qualidade da imagem. Um exemplo concreto do uso de equalização de histogramas é nos sistemas de câmeras, onde é utilizado para melhorar a qualidade das fotos.

Para realizar a equalização do histograma de uma imagem, basta utilizar o seguinte código:

```python3
imagem = cv2.cvtColor(imagem_1, cv2.COLOR_BGR2YUV)
imagem[:, :, 0] = cv2.equalizeHist(imagem[:, :, 0])
imagem_2 = cv2.cvtColor(imagem, cv2.COLOR_YUV2BGR)
```

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Histogramas/equalize.gif)

***
[Anterior](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Transforma%C3%A7%C3%B5es-de-intensidade) | 
[Próxima](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Filtragem-espacial)