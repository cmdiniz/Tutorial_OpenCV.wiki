As transformações morfológicas são algumas operações simples baseadas na forma da imagem. É normalmente realizado em imagens binárias. Ele precisa de duas entradas, uma é a nossa imagem original, a segunda é chamada de elemento estruturante ou núcleo que decide a natureza da operação.
## Erosion() e Dilation()

Os métodos são montados das seguintes formas:

`dst = cv2.erode(src, kernel[, dst[, anchor[, iterations[, borderType[, borderValue]]]]])`

`dst = cv2.erode(src, kernel[, dst[, anchor[, iterations[, borderType[, borderValue]]]]])`

**Parâmetros**

**src** - _imagem de entrada src; o número de canais pode ser arbitrário, mas a profundidade deve ser CV_8U, CV_16U, CV_16S, CV_32F ou CV_64F._

**dst** - _imagem de saída do mesmo tamanho e tipo que src._

**kernel** - _elemento estruturador do núcleo usado pelos métodos; se ele, um elemento estruturador retangular 3 x 3 é usado. O kernel pode ser criado usando getStructuringElement._

**anchor** - _posição da âncora dentro do elemento; o valor padrão (-1, -1) significa que a âncora está no centro do elemento._

**iterations** - _iterações é o número de vezes que o método deve ser aplicado._

**borderType** - _método de extrapolação de pixel, consulte BorderTypes_

**borderValue** - _valor da borda no caso de uma borda constante_

### Erosion()

A idéia básica da erosão é exatamente como a erosão do solo, corroendo os limites do objeto em primeiro plano (tente sempre manter o primeiro plano em branco). Então o que isso faz? O kernel desliza pela imagem. Um pixel na imagem original (1 ou 0) será considerado 1 apenas se todos os pixels sob o kernel forem 1, caso contrário, ele será corroído (zerado).

Então, o que acontece é que todos os pixels próximos ao limite serão descartados, dependendo do tamanho do kernel. Portanto, a espessura ou o tamanho do objeto em primeiro plano diminui ou simplesmente a região branca diminui na imagem. É útil para remover pequenos ruídos brancos, desconectar dois objetos conectados etc.

#### Exemplo
```python
import cv2
import numpy as np

# Reading the input image
img = cv2.imread('image.png', 0) 

# Taking a matrix of size 5 as the kernel
kernel = np.ones((5,5), np.uint8)

img_erosion = cv2.erode(img, kernel, iterations=1)

cv2.imshow('Input', img)
cv2.imshow('Erosion', img_erosion)

cv2.waitKey(0)
```
----> Gif

### Dilatation()

É exatamente o oposto da erosão. Aqui, um elemento de pixel é '1' se pelo menos um pixel sob o kernel for '1'. Portanto, aumenta a região branca na imagem ou o tamanho do objeto em primeiro plano. Normalmente, em casos como remoção de ruído, a erosão é seguida por dilatação. Porque a erosão remove ruídos brancos, mas também reduz o nosso objeto. Então nós dilatamos. Como o ruído acaba, eles não voltam, mas nossa área de objetos aumenta. Também é útil para unir partes quebradas de um objeto.

#### Exemplo
```python
import cv2
import numpy as np

img = cv2.imread('image.png', 0)
kernel = np.ones((5,5), np.uint8)
img_dilation = cv2.dilate(img, kernel, iterations=1)

cv2.imshow('Input', img)
cv2.imshow('Dilation', img_dilation)

cv2.waitKey(0)
```

--> GIF

## Opening() e closing()

Esses dois métodos possuem a mesma estrutura, que é dada pela seguinte forma: 

`cv.morphologyEx (src, dst, op, kernel, anchor = new cv.Point(-1, -1), iterations = 1, borderType = cv.BORDER_CONSTANT, borderValue = cv.morphologyDefaultBorderValue())`

**Parâmetros**

**src** - _imagem de entrada src; o número de canais pode ser arbitrário, mas a profundidade deve ser CV_8U, CV_16U, CV_16S, CV_32F ou CV_64F._

**dst** - _imagem de saída do mesmo tamanho e tipo que src._

**op** - tipo de uma operação morfológica (consulte cv.MorphTypes).

**kernel** - _elemento estruturador do núcleo usado pelos métodos. O kernel pode ser criado usando getStructuringElement._

**anchor** - _posição da âncora dentro do elemento; os valores negativos significam que o kernel está no centro._

**iterations** - _iterações é o número de vezes que o método deve ser aplicado._

**borderType** - _método de extrapolação de pixel, consulte BorderTypes_

**borderValue** - _valor da borda no caso de uma borda constante_

### Opening

Opening é apenas outro nome que significa a aplicação de erosion() seguido de dilation(). Útil para remover objetos pequenos (presume-se que os objetos sejam brilhantes em um primeiro plano escuro). Aqui usamos a função da seguinte forma:

`cv2.morphologyEx(img, cv2.MORPH_OPEN, kernel)`

#### Exemplo:

```python
import cv2
import numpy as np

img = cv2.imread('image.png', 0)
kernel = np.ones((5,5), np.uint8)
img_opening = cv2.morphologyEx(img, cv2.MORPH_OPEN, kernel)

cv2.imshow('Input', img)
cv2.imshow('Opening', img_opening)

cv2.waitKey(0)
```

--> GIF

### Closing

O closing é inverso do opening, dilatação seguida pela erosão. É útil para fechar pequenos furos dentro dos objetos em primeiro plano ou pequenos pontos pretos no objeto. Aqui usamos a função da seguinte forma:

`cv2.morphologyEx(img, cv2.MORPH_CLOSE, kernel)``

#### Exemplo

```python
import cv2
import numpy as np

img = cv2.imread('image.png', 0)
kernel = np.ones((5,5), np.uint8)
img_closing = cv2.morphologyEx(img, cv2.MORPH_CLOSE, kernel)

cv2.imshow('Input', img)
cv2.imshow('Opening', img_closing)

cv2.waitKey(0)
```

--> GIF
Referências:
https://docs.opencv.org/4.1.2/db/df6/tutorial_erosion_dilatation.html
https://docs.opencv.org/4.1.2/d3/dbe/tutorial_opening_closing_hats.html
https://docs.opencv.org/4.1.2/db/d06/tutorial_hitOrMiss.html
https://docs.opencv.org/4.1.2/dd/dd7/tutorial_morph_lines_detection.html

***
[Anterior](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Imagens-coloridas) | 
[Próxima](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Segmenta%C3%A7%C3%A3o)