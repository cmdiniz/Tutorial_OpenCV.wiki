Nesta seção será abordado as três principais transformações de intensidade, sendo eles a Limiarização, a Transformação Logarítmica e a Transformação Exponencial.

## Limiarização
Esta função é conhecida por fazer uma binarização de imagem, ou seja, é responsável por mapear uma imagem em dois níveis (Preto e Branco).

Para aplicar a limiarização, basta utilizar o seguinte código:

```python3
_, imagem_2 = cv2.threshold(imagem_1, 128, 255, cv2.THRESH_TOZERO_INV)
```

Como resultado podemos perceber uma binarização da imagem colorida mostrada no exemplo acima. 
![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transforma%C3%A7%C3%B5es%20de%20intensidade/threshold.gif)

## Transformação Logarítmica 
Esta transformação tem como principal objetivo comprimir a faixa de valores de pixel mais claros e expandindo a faixa de valores de pixel mais escuros.

Para aplicarmos o logaritmo em uma imagem utilizamos a seguinte equação:

> s = c*log (1 + r)
	
Transcrevendo este conceita para o código em Python:
	

```python3
imagem_2 = (np.log(imagem_1+1)/(np.log(1+np.max(imagem_1))))*255
imagem_2 = np.array(imagem_2, dtype=np.uint8)
```
Após rodar o código, obteve-se o seguinte resultado, onde na esquerda é a imagem original e na esquerda a imagem logarítmica:
![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transforma%C3%A7%C3%B5es%20de%20intensidade/log.gif)

## Transformação Exponencial
Esta transformação tem como principal objetivo expandir a faixa de valores de pixel mais claros e comprimir a faixa de valores de pixel mais escuros. Sendo assim, é possível normalizarmos as cores de uma determinada imagem. Utilizando o seguinte código:
 
```python3
imagem_2 = cv2.normalize(imagem_1.astype('double'), None, 0.0, 1.0, cv2.NORM_MINMAX)
```

Obtivemos o seguinte resultado normalizando a imagem de 0.0 à 1.0, como mostra um resultado satisfatório a seguir.
![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transforma%C3%A7%C3%B5es%20de%20intensidade/normalize.gif)

***
[Anterior](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Opera%C3%A7%C3%B5es-Aritm%C3%A9ticas-e-L%C3%B3gicas) | 
[Próxima](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Histogramas)