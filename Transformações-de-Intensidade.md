As transformações de intensidade são técnicas de processamento de imagem que operam no domínio espacial e atuam diretamente em cada pixel da imagem. Considerando _**r**_ o pixel original e _**s**_ o pixel resultante de uma transformação _**T**_, temos que uma transformação de intensidade pode ser descrita como:

```sh
s = T(r)
```

Considerando uma imagem em escala de cinza f(x,y) temos a equação equivalente:

```sh
g(x,y)= T[ƒ(x,y)]
```
Onde **_g(x,y)_** é a imagem processada.

Nesta seção veremos como funcionam as principais transformações de intensidade utilizando para isso, as funções já disponíveis na biblioteca do OpenCV.

## Limiarização
Esta função é conhecida por fazer a binarização de imagem, ou seja, ela tem a função de mapear uma imagem em dois níveis de cores (preto e branco).

Para aplicar a limiarização, basta utilizar o seguinte código:

```python3
_, imagem_2 = cv2.threshold(imagem_1, 128, 255, cv2.THRESH_TOZERO_INV)
```

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transforma%C3%A7%C3%B5es%20de%20intensidade/threshold.gif)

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