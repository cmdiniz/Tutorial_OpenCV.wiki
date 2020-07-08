As transformações de intensidade são técnicas de processamento de imagem que operam no domínio espacial e atuam diretamente em cada pixel da imagem. Considerando _**r**_ o pixel original e _**s**_ o pixel resultante de uma transformação _**T**_, temos que uma transformação de intensidade pode ser descrita como:

```sh
s = T(r)
```

Considerando uma imagem em escala de cinza **_f(x,y)_** temos a equação equivalente:

```sh
g(x,y)= T[ƒ(x,y)]
```
Onde **_g(x,y)_** é a imagem processada.

Nesta seção veremos como funcionam as principais transformações de intensidade utilizando para isso, as funções já disponíveis na biblioteca do OpenCV.

## Limiarização (Thresholding)

É a técnica de transformação mais simples onde cada pixel de uma imagem (em escala de cinza) é alterado para “0” caso seu valor seja menor que um valor limite e, caso contrário, o pixel é alterado para um valor máximo pré-definido. Deste modo teremos uma imagem processada com apenas 2 níveis (binária), por isso essa técnica também é chamada de **_binarização_**.

No OpenCV utilizamos a função **_cv.threshold_** para a limiarização. Esta função possui os seguintes parâmetros:
```python3
retval, dst = cv.threshold(src, thresh, maxval, type[, dst])
```

* **src**: imagem de origem (em escala de cinza);
* **thresh**: valor limite usado para classificar os valores do pixel [0-255];
* **maxval**: valor máximo atribuído para os valores que excedem o valor limite [0-255];
* **type**: tipo de função de limiarização aplicada (ver abaixo);
* **dst**:  imagem de destino processada (opcional);

O tipo de função padrão para a binarização é a **cv.THRESH_BINARY**. No exemplo abaixo, transformamos todos os pixels que estão acima de 50% da escala de cinza (>128) para preto (255) e os que estão abaixo (<=128) em um pixel branco (0):

```python3
import cv2

#Lê e mostra imagem original
img1 = cv2.imread('lena_gray_512.tif', cv2.IMREAD_GRAYSCALE)
cv2.imshow('image', img1)
cv2.waitKey(0)
cv2.destroyAllWindows()

#Aplica limiarização, mostra e salva imagem
ret, img2 = cv2.threshold(img1, 128, 255, cv2.THRESH_BINARY)
cv2.imshow('image2', img2)
cv2.imwrite('lena_gray_limiarizada.png', img2)
cv2.waitKey(0)
```

O resultado da binarização da imagem pode ser observado a seguir:

|Imagem original (escala de cinza) | type = THRESH_BINARY  |
| ------ | ------ |
| ![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transforma%C3%A7%C3%B5es%20de%20intensidade/lena_gray_512.png)| ![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transforma%C3%A7%C3%B5es%20de%20intensidade/THRESH_BINARY.png)|

Pode-se observar que a curva **_g(x,y)_** do filtro acima é uma função binária conforme abaixo:

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transforma%C3%A7%C3%B5es%20de%20intensidade/binary.png)

O OpenCV fornece outros tipos de limiarização, que podem ser configurados através do parâmetro **_type_**. Abaixo, estão os possíveis tipos de filtros e as imagens processadas por eles, utilizando os mesmos parâmetros de **_thresh_** e **_maxval_** do código anterior:

| type = THRESH_BINARY_INV | |
| ------ | ------ |
| ![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transforma%C3%A7%C3%B5es%20de%20intensidade/bin_inv.png) |![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transforma%C3%A7%C3%B5es%20de%20intensidade/THRESH_BINARY_INV.png)|

| type = THRESH_TRUNC | |
| ------ | ------ |
|![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transforma%C3%A7%C3%B5es%20de%20intensidade/trunc.png)|![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transforma%C3%A7%C3%B5es%20de%20intensidade/THRESH_TRUNC.png)|

| type = THRESH_TOZERO| |
| ------ | ------ |
|![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transforma%C3%A7%C3%B5es%20de%20intensidade/tozero.png)|![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transforma%C3%A7%C3%B5es%20de%20intensidade/THRESH_TOZERO.png)|

| type = THRESH_TOZERO_INV| |
| ------ | ------ |
|![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transforma%C3%A7%C3%B5es%20de%20intensidade/tozero_inv.png)|![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transforma%C3%A7%C3%B5es%20de%20intensidade/THRESH_TOZERO_INV.png)|

## Limiarização Adaptativa (Adaptative Thresholding)

Quando uma imagem apresenta diferentes condições de iluminação em diferentes áreas, utilizar apenas um limiar para todos os pixels pode não gerar bons resultados. Para esses casos, o OpenCV oferece funções de limiar adaptativo, onde o algoritmo calcula o limiar para pequenas regiões ao invés de calcular para toda a imagem. Portanto, obtemos limites diferentes para diferentes regiões da mesma imagem e isso nos dá melhores resultados quando a iluminação é variável.

A função **_cv2.adaptiveThreshold_** possui os seguintes parâmetros:
```python3
dst = cv.adaptiveThreshold(src, maxValue, adaptiveMethod, thresholdType, blockSize, C[, dst])
```

* **src**: imagem de origem (em escala de cinza);
* **maxval**: valor máximo atribuído para os valores que excedem o valor limite [0-255];
* **adaptiveMethod**: método do algoritmo a ser utilizado para calcular a limiarização. Pode-se optar por dois valores:
  * **_cv2.ADAPTIVE_THRESH_MEAN_C_**: o valor do limiar do pixel é a média do valor dos seus vizinhos;
  * **_cv2.ADAPTIVE_THRESH_GAUSSIAN_C_**: o valor do limiar do pixel é a soma gaussiana ponderada dos valores dos seus vizinhos;
* **thresholdType**: tipo de função de limiarização aplicada (como visto anteriormente);
* **blocksize**: tamanho da janela de vizinhança do pixel (3, 5, 7, etc)
* **C**: constante subtraída da média ou da média ponderada;
* **dst**:  imagem de destino processada (opcional);

No código abaixo foi aplicado um _blur_ a uma imagem com diferentes regiões de iluminação. Depois foi mostrado a aplicação de uma limiarização binária, uma adaptativa sobre a média e uma adaptativa sobre a gaussiana ponderada, para demonstrar os diferentes resultados dos métodos.

```python3

import cv2
import numpy as np

#Lê e mostra imagem original
img1 = cv2.imread('sudoku.jpg', cv2.IMREAD_GRAYSCALE)
img1 = cv2.medianBlur(img1,5)

#Limiarização binária
ret, img2 = cv2.threshold(img1, 128, 255, cv2.THRESH_BINARY)

#Limiarizações adaptativas
img3 = cv2.adaptiveThreshold(img1,255,cv2.ADAPTIVE_THRESH_MEAN_C,\
           cv2.THRESH_BINARY,11,2)
img4 = cv2.adaptiveThreshold(img1,255,cv2.ADAPTIVE_THRESH_GAUSSIAN_C,\
           cv2.THRESH_BINARY,11,2)

cv2.imshow('Imagem original com blur', img1)
cv2.waitKey(0)
cv2.destroyAllWindows()
cv2.imshow('Limiarização Binária', img2)
cv2.waitKey(0)
cv2.destroyAllWindows()
cv2.imshow('Limiarização Adaptativa Média', img3)
cv2.waitKey(0)
cv2.destroyAllWindows()
cv2.imshow('Limiarização Adaptativa Gaussiana', img4)
cv2.waitKey(0)
cv2.destroyAllWindows()
```

|Imagem original (com blur)| Limiarização Binária |
| ------ | ------ |
|![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transforma%C3%A7%C3%B5es%20de%20intensidade/sod_blur.png)|![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transforma%C3%A7%C3%B5es%20de%20intensidade/sod_lim_bin.png)|

|Lim. Adaptativa Média (ADAPTIVE_THRESH_MEAN_C)|Lim. Adaptativa Gaussiana (ADAPTIVE_THRESH_GAUSSIAN_C)|
| ------ | ------ |
|![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transforma%C3%A7%C3%B5es%20de%20intensidade/sod_med.png)|![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transforma%C3%A7%C3%B5es%20de%20intensidade/sod_gau.png)|


## Transformação Logarítmica 

Esta transformação tem como objetivo principal principal comprimir a faixa de valores de pixels mais claros e expandir a faixa de valores de pixels mais escuros.

A  transformação logarítmica pode ser equacionada da seguinte maneira:

```sh
S = C*log(1+R)
```
Onde **_R_** é o pixel original, **_S_** o pixel processado e **_C_** uma constante.

Não há uma função pronta no OpenCV para a transformação logarítmica, entretanto é possível facilmente transcrever a equação em código conforme mostrado abaixo:
	
```python3
c = 255 / (np.log(1 + np.max(img1)))
img2 = c * np.log(1 + img1)
```
Abaixo é mostrada a aplicação deste método em uma imagem, para fins de comparação:

```python3
import cv2
import numpy as np

img1 = cv2.imread('boathouse.png')
cv2.imshow('Imagem original', img1)
cv2.waitKey(0)
cv2.destroyAllWindows()

#Transformação logarítmica
c = 255 / (np.log(1 + np.max(img1)))
img2 = c * np.log(1 + img1)

#Converte o tipo
img2 = np.array(img2, dtype=np.uint8)

#Mostra a imagem processada
cv2.imshow('Transfomacao logaritimica', img2)
cv2.waitKey(0)
cv2.destroyAllWindows()
```
|Imagem original (escala de cinza) | Transformação Logarítmica |
| ------ | ------ |
|![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transforma%C3%A7%C3%B5es%20de%20intensidade/boathouse.png)|![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transforma%C3%A7%C3%B5es%20de%20intensidade/boathouse_2.png)|

## Transformação Exponencial

Esta transformação tem como objetivo principal expandir a faixa de valores de pixels mais claros e comprimir a faixa de valores de pixels mais escuros, ou seja, fazer o contrário da transformação exponencial.

Podemos transformar uma imagem exponencialmente utilizando a função:

```python3
dst = cv2.normalize(src, dst[, alpha[, beta[, norm_type[, dtype[, mask]]]]])
```
* **alpha**: valor de normalização ou limite inferior do intervalo no caso de normalização de intervalo;
* **beta**: limite superior do intervalo em caso de normalização de intervalo; não é usado para a normalização da norma;
* **norm_type**: tipo de normalização;

O código abaixo aplica a transformação exponencial e exibe as imagens de antes/depois:

```python3
import cv2
import numpy as np

img1 = cv2.imread('pirate.tif')
cv2.imshow('Imagem original', img1)
cv2.waitKey(0)
cv2.destroyAllWindows()

#Transformação exponencial
img2 = cv2.normalize(img1.astype('double'), None, 0.0, 1.0, cv2.NORM_MINMAX)

#Mostra a imagem processada
cv2.imshow('Transfomacao exponencial', img2)
cv2.waitKey(0)
cv2.destroyAllWindows()
```
|Imagem original (escala de cinza) | Transformação Exponencial|
| ------ | ------ |
|![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transforma%C3%A7%C3%B5es%20de%20intensidade/pirate.png)|![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transforma%C3%A7%C3%B5es%20de%20intensidade/pirate_2.png)|

## Transformação Gama

A correção gama é uma transformação muito utilizada para a exibição de imagens na tela, evitando o branqueamento ou o escurecimento excessivo quando apresentada em monitores de diferentes tecnologias e/ou configurações. Sua equação é basicamente a mesma da _Lei de Potência_, que é dada por:

```sh
S = C*R^g
```
Onde **_R_** é o pixel original, **_S_** o pixel processado, **_C_** uma constante e **_g_** o fator de correção gama.

O código abaixo implementa a equação acima e demonstra o resultado de diferentes valores de gama para a mesma imagem de entrada:
```python3
import cv2
import numpy as np

img1 = cv2.imread('mandril_gray.tif')
cv2.imshow('Imagem original', img1)
cv2.waitKey(0)
cv2.destroyAllWindows()

#Testaremos 5 valores de gama
for gamma in [0.1, 0.5, 1.2, 2.2, 3.0]:
    #Transformação Gama
    img_gamma = np.array(255 * (img1 / 255) ** gamma, dtype='uint8')

    #Mostra imagem processada
    cv2.imwrite('img_gamma_' + str(gamma) + '.png', img_gamma)
    cv2.imshow('Transformacao Gama '+ str(gamma), img_gamma)
    cv2.waitKey(0)
    cv2.destroyAllWindows()
```
Resultados:

|Imagem original (escala de cinza) | Transformação Gama (g = 0.1)|
| ------ | ------ |
|![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transforma%C3%A7%C3%B5es%20de%20intensidade/mandril_gray.png)|![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transforma%C3%A7%C3%B5es%20de%20intensidade/img_gamma_0.1.png)|

| Transformação Gama (g = 0.5)| Transformação Gama (g = 1.2)|
| ------ | ------ |
|![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transforma%C3%A7%C3%B5es%20de%20intensidade/img_gamma_0.5.png)|![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transforma%C3%A7%C3%B5es%20de%20intensidade/img_gamma_1.2.png)|

| Transformação Gama (g = 2.2)| Transformação Gama (g = 3.0)|
| ------ | ------ |
|![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transforma%C3%A7%C3%B5es%20de%20intensidade/img_gamma_2.2.png)|![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transforma%C3%A7%C3%B5es%20de%20intensidade/img_gamma_3.0.png)|

***
[Anterior](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Opera%C3%A7%C3%B5es-Aritm%C3%A9ticas-e-L%C3%B3gicas) | 
[Próxima](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Histogramas)