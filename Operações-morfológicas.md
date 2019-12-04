### Método Erosion()
O método é montado da seguinte forma:

`dst = cv2.erode(src, kernel[, dst[, anchor[, iterations[, borderType[, borderValue]]]]])`

A idéia básica da erosão é exatamente como a erosão do solo, corroendo os limites do objeto em primeiro plano (tente sempre manter o primeiro plano em branco). Então o que isso faz? O kernel desliza pela imagem. Um pixel na imagem original (1 ou 0) será considerado 1 apenas se todos os pixels sob o kernel forem 1, caso contrário, ele será corroído (zerado).

Então, o que acontece é que todos os pixels próximos ao limite serão descartados, dependendo do tamanho do kernel. Portanto, a espessura ou o tamanho do objeto em primeiro plano diminui ou simplesmente a região branca diminui na imagem. É útil para remover pequenos ruídos brancos, desconectar dois objetos conectados etc.

**Parâmetros**

**src** - _imagem de entrada src; o número de canais pode ser arbitrário, mas a profundidade deve ser CV_8U, CV_16U, CV_16S, CV_32F ou CV_64F._

**dst** - _imagem de saída do mesmo tamanho e tipo que src._

**kernel** - _elemento estruturador do núcleo usado para erosão; se elemento = Mat (), um elemento estruturador retangular 3 x 3 é usado. O kernel pode ser criado usando getStructuringElement._

**anchor** - _posição da âncora dentro do elemento; o valor padrão (-1, -1) significa que a âncora está no centro do elemento._

**iterations** - _iterações é o número de vezes que a erosão deve ser aplicada._

**borderType** - _método de extrapolação de pixel, consulte BorderTypes_

**borderValue** - _valor da borda no caso de uma borda constante_

Aqui, como exemplo com um kernel 5x5 cheio de unidades. Vamos ver como funciona:

```python
mport cv2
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
### Método Dilatation()



Referências:
https://docs.opencv.org/4.1.2/db/df6/tutorial_erosion_dilatation.html
https://docs.opencv.org/4.1.2/d3/dbe/tutorial_opening_closing_hats.html
https://docs.opencv.org/4.1.2/db/d06/tutorial_hitOrMiss.html
https://docs.opencv.org/4.1.2/dd/dd7/tutorial_morph_lines_detection.html

***
[Anterior](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Imagens-coloridas) | 
[Próxima](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Segmenta%C3%A7%C3%A3o)