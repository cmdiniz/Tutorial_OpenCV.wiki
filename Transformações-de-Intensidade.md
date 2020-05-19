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

## Transformação Logarítmica 

Esta transformação tem como objetivo principal principal comprimir a faixa de valores de pixeis mais claros e expandir a faixa de valores de pixeis mais escuros.

Para aplicarmos o logaritmo em uma imagem utilizamos a seguinte equação:

> S = C*log (1 + R)
	
Transcrevendo a equação em código, a transformação e feita da seguinte forma:
	
```python3
imagem_2 = (np.log(imagem_1+1)/(np.log(1+np.max(imagem_1))))*255
imagem_2 = np.array(imagem_2, dtype=np.uint8)
```

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transforma%C3%A7%C3%B5es%20de%20intensidade/log.gif)

## Transformação Exponencial

Esta transformação tem como objetivo principal expandir a faixa de valores de pixeis mais claros e comprimir a faixa de valores de pixeis mais escuros, ou seja, o contrário da transformação exponencial. 

A transformação exponencial de uma imagem utilizando o OpenCV é feita da seguinte forma:
 
```python3
imagem_2 = cv2.normalize(imagem_1.astype('double'), None, 0.0, 1.0, cv2.NORM_MINMAX)
```

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transforma%C3%A7%C3%B5es%20de%20intensidade/normalize.gif)

***
[Anterior](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Opera%C3%A7%C3%B5es-Aritm%C3%A9ticas-e-L%C3%B3gicas) | 
[Próxima](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Histogramas)