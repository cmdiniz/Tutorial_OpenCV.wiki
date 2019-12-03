Nessa seção você verá como funcionam as três principais transformações de intensidade, sendo elas a limiarização, a transformação logarítmica e a transformação exponencial.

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