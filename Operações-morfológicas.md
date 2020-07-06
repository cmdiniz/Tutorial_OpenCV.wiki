Na área de estudo sobre processamento de imagens, as operações morfológicas são operações que modificam o formato ou a estrutura dos objetos representados em uma imagem. Essas rotinas são aplicadas a qualquer tipo de imagem, entretanto, são mais frequentemente utilizadas em imagens binárias, com a finalidade de realçar o objeto de interesse, ou tratar ruídos provocados pelo processo de binarização.

Um exemplo em que se pode observar essas operações são em sistemas que realizem leitura de placas de veículos por imagem. É comum que as fotos	 capturadas das placas não apresentem, em um primeiro momento, a nitidez necessária para	que elas sejam	 lidas	 pelo sistema. O tratamento  dessas	 imagens	 com operações morfológicas, para realçar os	 caracteres	 representados	 na fotografia, servem como uma	solução	recorrente para	este tipo problema.

A figura a seguir exemplifica este processo. A imagem à esquerda apresenta a fotografia original da placa do veículo, e à
direita, a mesma fotografia após ser submetida ao procedimento de binarização. 

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/operacoes_morfologicas/placa2.png)
![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/operacoes_morfologicas/placa3.png)

Submetendo essa imagem a um tratamento com operações morfológicas, é possível corrigir as falhas nos caracteres. Compare visualmente ambas e observe que, após o tratamento, os caracteres estão corretamente preenchidos, podendo ser considerados como
regiões isoladas de pixels brancos.

### Elemento Estruturante

Esse elemento pode ser visualizado como sendo uma imagem binária, menor que a imagem original, armazenado de forma geral em uma
matriz quadrada. Desta forma, ele é utilizado como base para que qualquer operação morfológica seja executada.

Da mesma forma que os filtros espaciais, a matriz que representa o elemento estruturante percorrerá toda a imagem. No processo em questão, uma determinada operação morfológica será realizada pixel a pixel na imagem, alterando o valor de cada um deles para seguir o padrão definido por esse elemento.

Na figura seguinte, são ilustrados três desses padrões, ou seja, matrizes de elementos estruturante que são mais utilizadas, retangular, elipse e cruz.

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/operacoes_morfologicas/padroes_elemento_estruturante.jpg)

O OpenCV possui	esses três elementos estruturantes predefinidos, prontos para serem usados. O código abaixo mostra como é possível obter a matriz de cada um:

#### Exemplo
```python
# Retangular
>>> cv2.getStructuringElement(cv2.MORPH_RECT,(5,5))
array([ [1, 1, 1, 1, 1],
	[1, 1, 1, 1, 1],
	[1, 1, 1, 1, 1],
	[1, 1, 1, 1, 1],
	[1, 1, 1, 1, 1]], dtype=uint8)

# Elíptico
>>> cv2.getStructuringElement(cv2.MORPH_ELLIPSE,(5,5))
array([ [0, 0, 1, 0, 0],
	[1, 1, 1, 1, 1],
	[1, 1, 1, 1, 1],
	[1, 1, 1, 1, 1],
	[0, 0, 1, 0, 0]], dtype=uint8)

# Cruz
>>> cv2.getStructuringElement(cv2.MORPH_CROSS,(5,5))
array([ [0, 0, 1, 0, 0],
	[0, 0, 1, 0, 0],
	[1, 1, 1, 1, 1],
	[0, 0, 1, 0, 0],
	[0, 0, 1, 0, 0]], dtype=uint8)

```

Em muitos casos, quando se tem por objetivo o realce de objetos de interesse com formato predominantemente circular, o elemento estruturante elíptico apresenta melhores resultados. De outra forma, caso o objeto de interesse seja retangular, o elemento estruturante retangular será o mais indicado.

Em alguns casos especiais, quando nenhum dos elementos estruturante predefinidos apresentam bons resultados, é possível criar elementos estruturantes personalizados. 

A seguir é exemplificado um código desse procedimento.

#### Exemplo
```python

import cv2
import numpy as np

elementoEstruturante = np.matrix([
		[0, 0, 1, 0, 0],
		[0, 1, 1, 1, 0],
		[1, 1, 1, 1, 1],
		[0, 1, 1, 1, 0],
		[0, 0, 1, 0, 0]], np.uint8)

```

### Erosão e Dilatação 

As operações de erosão e dilatação podem ser consideradas como duas operações primitivas que são a base para todas as outras existentes. Consequentemente, as demais operações podem ser reduzidas a uma sequência de erosões e dilatações.

#### Operação de Erosão

A operação de erosão pode ser caracterizada pela corrosão das arestas do objeto, resultando em uma imagem reduzida do objeto. A imagem a seguir ilustra esse tipo de operação.

A primeira imagem pode ser considerada como uma imagem binária, na seguinte vemos a representação de um elemento estruturante retangular e, na terceira, o resultado do procedimento de erosão da primeira imagem com o elemento estruturante apresentado na segunda.

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/operacoes_morfologicas/operacao_erosao.jpg)

Observe na figura anterior, que a terceira imagem apresenta o objeto de interesse encolhido. O algorítmo da operação de erosão sobrepõe cada pixel da imagem de entrada com o centro do elemento estruturante. Se todos os pontos do elemento estruturante coincidirem com os pontos do objeto de interesse, então, esse ponto torna-se parte do objeto na imagem de saída. É importante ressalter que a imagem de saída é inicializada apenas com o fundo, ou seja, sem nenhum objeto inicialmente apresentado.

A função erode, da biblioteca OpenCV, serve para aplicar a operação de erosão a uma imagem. São necessários três parâmetros: a imagem a ser tratada, o elemento estruturante e o número de iterações desejadas.

Abaixo consta um exemplo com elemento estruturante elíptico definido em uma matriz quadrada de 5 linhas e 5 colunas. O tamanho dessa matriz e o número de iterações são definidos por tentativa e erro até que o resultado esperado seja obtido. Uma sugestão é realizar o primeiro teste com apenas uma iteração e uma matriz de ordem 3 e, caso o resultado não seja satisfatório, aumentar esse valor de forma gradual.

#### Exemplo
```python
import cv2
import numpy as np

imagemOriginal = cv2.imread("rolamento.bmp",	0)
elementoEstruturante = cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (5,5))
imagemProcessada = cv2.erode(imagemOriginal, elementoEstruturante, iterations = 2)

cv2.imshow("Original",	imagemOriginal)
cv2.imshow("Resultado",	imagemProcessada)

cv2.waitKey(0)
cv2.destroyAllWindows()
```

A figura à seguir apresenta o resultado da execução do código anterior. Da esquerda para direita: imagem original, imagem após duas iterações da operação de erosão.

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/operacoes_morfologicas/circulos_erosao.jpg)

Se observarmos a figura podemos notar que a corrosão, além de reduzir a área do objeto, eliminou completamente o círculo de seu interior. A operação de erosão apresenta bons resultados no tratamento de imagens ruidosas, justamente por corroer também os pixels que podem representar ruídos na imagem.

Os métodos da função erode podem ser montados das seguintes formas:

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


#### Operação de Dilatação

A operação de dilatação exatamente o oposto da erosão. Nesse procedimento, a área do objeto de interesse será dilatada, ou  seja, o objeto do primeiro plano ficará maior do que era inicialmente. A figura a seguir ilustra esta operação.

A primeira imagem, da esquerda para a direita, apresenta uma imagem binária, a segunda, a representação de um elemento estruturante em forma de cruz, e a terceira, o resultado do procedimento de dilatação da primeira imagem com o elemento estruturante apresentado na segunda imagem.

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/operacoes_morfologicas/operacao_dilatacao.jpg)

O algoritmo da operação de dilatação, assim como o de erosão, consistem em sobrepor cada pixel da imagem de entrada com o centro do elemento estruturante. Se todos os pontos do elemento estruturante coincidirem com os pontos do objeto de interesse, então, esse ponto torna-se parte do objeto na imagem de saída. Diferente da operação de erosão, nesta, a imagem de saída é inicializada como uma cópia da imagem de entrada.

A função dilate, da biblioteca OpenCV, possibilita a execução dessa operação. Ela requer os mesmos parâmetros apresentados na função erode.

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

#### Resultado
![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/operacoes_morfologicas/letra_dilatacao.jpg)

### Abertura e Fechamento

#### Operação de Abertura

A operação de abertura tem como característica a operação de erosão seguida da operação de dilatação. Desta forma, assim como a operação de erosão, esta também é frequentemente usada para tratar ruídos.

A operação de erosão, quando aplicada com este propósito, além de eliminar ruídos, corrói as arestas do objeto de interesse. Pode se aplicar esta operação na sequência, a fim de recuperar essas arestas corroídas. O mesmo resultado obtido na execução dessas duas operações pode ser obtido com a operação de abertura.

A função morphologyEx da biblioteca OpenCV nos permite executar a operação de abertura rapidamente. 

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


### Exemplo
```python
import cv2
import numpy as np

imagemOriginal = cv2.imread("rolamento-ruido-externo.bmp", 0)
elementoEstruturante = cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (3,3))
imagemProcessada = cv2.morphologyEx(imagemOriginal, cv2.MORPH_OPEN, elementoEstruturante)

cv2.imshow("Original",	imagemOriginal)
cv2.imshow("Resultado",	imagemProcessada)

cv2.waitKey(0)
cv2.destroyAllWindows()
```

A figura a seguir apresenta o resultado da execução do código anterior. A imagem à direita ilusta o arquivo original carregado e à esquerda, o resultado após a operação de abertura ser realizada.

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/operacoes_morfologicas/operacao_abertura.jpg)

Observe que o ruído foi totalmente eliminado após a execução da operação de abertura.

#### Operação de Fechamento

A operação de fechamento é usada para preencher a imagem corrigindo pontos no objeto de interesse que foram danificados durante o processo de binarização. 

#### Exemplo:
```python
import cv2
import numpy as	np

imagemOriginal = cv2.imread("rolamento-ruido-interno.bmp", 0)
elementoEstruturante = cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (5,5))
imagemProcessada = cv2.morphologyEx(imagemOriginal, cv2.MORPH_CLOSE, elementoEstruturante)

cv2.imshow("Original",	imagemOriginal)
cv2.imshow("Resultado",	imagemProcessada)

cv2.waitKey(0)
cv2.destroyAllWindows()

```

A figura seguinte apresenta o resultado dessa execução do código. A imagem à direita mostra o arquivo original carregado e, à esquerda, o resultado após a operação de fechamento ser realizada.

#### Resultado
![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/operacoes_morfologicas/operacao_fechamento.jpg)

Observe na figura que os pontos pretos, presentes no interior do objeto de interesse, foram completamente preenchidos após a execução dessa operação.

### Abertura e fechamento em tons de cinza

Apesar de ser uma técnica pouco utilizada, as operações morfológicas podem ser aplicadas também à imagens em tons de cinza. O procedimento para realizar esse processamento é o mesmo, entretanto, em vez de carregar uma imagem binária, basta carregar uma em tons de cinza.

Quando aplicada a uma imagem em tons de cinza, a operação de abertura, tende a suprimir pequenas regiões brilhantes. De maneira oposta, a operação de fechamento tenda a suprimir pequenas regiões escuras. 

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/operacoes_morfologicas/abertura_tons_cinza.jpg)

A primeira imagem, apresenta o arquivo original carregado. A segunda exibe o resultado da operação de abertura na primeira imagem. Observe que a segunda representa informações sobre a iluminação da primeira.

Subtraindo a segunda imagem da primeira, obtemos a terceira imagem. Esta nova, obtida com a operação de subtração, apesar de mais escura que a original, apresenta os grãos uniformemente iluminados. Para que um resultado ainda melhor seja alcançado, basta submeter a terceira imagem a um procedimento de ajuste de contraste, por exemplo, somá-la com ela mesma.


### Exemplo
```python
import cv2
import numpy as	np

imagemOriginal = cv2.imread("arroz.bmp", 0)

elementoEstruturante = cv2.getStructuringElement(cv2.MORPH_CROSS, (100,	100))
imagemProcessada = cv2.morphologyEx(imagemOriginal, cv2.MORPH_OPEN, elementoEstruturante)
imagemSubtraida	= cv2.subtract(imagemOriginal,	imagemProcessada)

#Ajuste de contraste
imagemTratada =	cv2.add(imagemSubtraida, imagemSubtraida)
cv2.imshow("Original", imagemOriginal)
cv2.imshow("Resultado",	imagemProcessada)
cv2.imshow("Subtraida",	imagemSubtraida)
cv2.imshow("Tratada", imagemTratada)

cv2.waitKey(0)
cv2.destroyAllWindows()
```

A imagem à seguir apresenta o resultado da execução desse código. A imagem da esquerda apresenta o arquivo original carregado, na segunda, à direita, temos o resultado final do tratamento para corrigir a variação de iluminação.

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/operacoes_morfologicas/abertura_tons_cinza_2.jpg)

### Gradiente Morfológico

A operação de gradiente morfológico pode ser considerada como a diferença entre a operação de dilatação e erosão de uma imagem. O resultado da operação de gradiente morfológico é uma imagem que representa a borda do objeto de interesse. 

### Exemplo
```python
import cv2
import numpy as	np

imagemOriginal = cv2.imread("rolamento.bmp", 0)
elementoEstruturante = cv2.getStructuringElement(cv2.MORPH_ELLIPSE, (3,3))
imagemProcessada = cv2.morphologyEx(imagemOriginal, cv2.MORPH_GRADIENT, elementoEstruturante)

cv2.imshow("Original",	imagemOriginal)
cv2.imshow("Resultado",	imagemProcessada)

cv2.waitKey(0)
cv2.destroyAllWindows()
```

A figura a seguir mostra as imagens obtidas com a execução do código acima. A imagem da direita ilusta o arquivo original carregado e a da esquerda o resultado após a operação de gradiente morfológico ser realizada.

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/operacoes_morfologicas/gradiente_morfologico.jpg)

### Acertar ou Perder

A transformação Acertar ou Perder é útil para encontrar padrões em imagens binárias. Em particular, encontra os pixels cuja vizinhança corresponde à forma de um primeiro elemento estruturador B1, enquanto não corresponde à forma de um segundo elemento estruturante B2 ao mesmo tempo. Matematicamente, a operação aplicada a uma imagem A pode ser expressa da seguinte maneira:

**A⊛B = (A⊖B1) ∩ (Ac⊖B2)**

Portanto, a operação de hit ou miss compreende três etapas:

**1** - _Aplica erode() a imagem A com o elemento estruturador B1._

**2** - _Aplica erode() no complemento da imagem A (Ac) com o elemento estruturador B2._

**3** - _AND dos resultados das etapas 1 e 2._

#### Exemplo
```python
import cv2 as cv
import numpy as np
input_image = np.array((
    [0, 0, 0, 0, 0, 0, 0, 0],
    [0, 255, 255, 255, 0, 0, 0, 255],
    [0, 255, 255, 255, 0, 0, 0, 0],
    [0, 255, 255, 255, 0, 255, 0, 0],
    [0, 0, 255, 0, 0, 0, 0, 0],
    [0, 0, 255, 0, 0, 255, 255, 0],
    [0,255, 0, 255, 0, 0, 255, 0],
    [0, 255, 255, 255, 0, 0, 0, 0]), dtype="uint8")
kernel = np.array((
        [0, 1, 0],
        [1, -1, 1],
        [0, 1, 0]), dtype="int")
output_image = cv.morphologyEx(input_image, cv.MORPH_HITMISS, kernel)
rate = 50
kernel = (kernel + 1) * 127
kernel = np.uint8(kernel)
kernel = cv.resize(kernel, None, fx = rate, fy = rate, interpolation = cv.INTER_NEAREST)
cv.imshow("kernel", kernel)
cv.moveWindow("kernel", 0, 0)
input_image = cv.resize(input_image, None, fx = rate, fy = rate, interpolation = cv.INTER_NEAREST)
cv.imshow("Original", input_image)
cv.moveWindow("Original", 0, 200)
output_image = cv.resize(output_image, None , fx = rate, fy = rate, interpolation = cv.INTER_NEAREST)
cv.imshow("Hit or Miss", output_image)
cv.moveWindow("Hit or Miss", 500, 200)
cv.waitKey(0)
cv.destroyAllWindows()
```
#### Resultado
<img src="https://github.com/cmdiniz/Tutorial_OpenCV/blob/3966fc45b5d7cdf9e1c50a8a6f42db63ef1435c7/operacoes_morfologicas/hit.png" height="400" width="700"/>


Referências:
https://docs.opencv.org/4.1.2/db/df6/tutorial_erosion_dilatation.html
https://docs.opencv.org/4.1.2/d3/dbe/tutorial_opening_closing_hats.html
https://docs.opencv.org/4.1.2/db/d06/tutorial_hitOrMiss.html
https://docs.opencv.org/4.1.2/dd/dd7/tutorial_morph_lines_detection.html

***
[Anterior](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Imagens-coloridas) | 
[Próxima](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Segmenta%C3%A7%C3%A3o)