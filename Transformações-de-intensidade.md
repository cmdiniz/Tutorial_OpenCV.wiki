Nessa seção você verá como funcionam as três principais transformações de intensidade, sendo elas a limiarização, a transformação logarítmica e a transformação exponencial.

## Limiarização

Esta função é conhecida por fazer a binarização de imagem, ou seja, ela é responsável por mapear uma imagem em dois níveis de cores (preto e branco). A seguir é apresentado um exemplo para melhor visualização. Vamos utilizar a seguinte imagem:

![](https://i.imgur.com/VUrgbBu.png)

A limiarização nesta imagem é aplicada utilizado o seguinte código:

```python3
import cv2  

img = cv2.imread('mandril_color.tif', 0)  
limiar, imgLimiar = cv2.threshold(img, 128, 255, cv2.THRESH_TOZERO_INV)  
cv2.imshow('Limiar', imgLimiar)  
cv2.waitKey(0)  
cv2.destroyAllWindows()
```

Como resultado, podemos perceber uma binarização da imagem colorida mostrada no exemplo acima. 

![](https://i.imgur.com/T01xAxk.png)

## Transformação Logarítmica 

A transformação logarítmica tem como principal objetivo comprimir a faixa de valores de pixeis mais claros e expandir a faixa de valores de pixeis mais escuros. A seguir é apresentado um exemplo para melhor visualização. Vamos utilizar a seguinte imagem:

![](https://i.imgur.com/edLRfBn.png)

Para aplicarmos o logaritmo em uma imagem utilizamos a seguinte equação:

> s = c*log (1 + r)
	
Transcrevendo para a linguagem, tal equação é aplicada utilizado o seguinte código:

```python3
import cv2  
import numpy as np  
  
img = cv2.imread('cameraman.tif')
img_log = (np.log(img+1)/(np.log(1+np.max(img))))*255
img_log = np.array(img_log, dtype=np.uint8)
cv2.imshow('log_image',img_log )  
cv2.imshow('original_img',img)  
cv2.waitKey(0)
```

Após a execução do código, obteve-se o resultado exibido a direita na imagem a seguir:

![](https://i.imgur.com/y9GhxnO.png)

## Transformação Exponencial

A transformação exponencial tem como principal objetivo expandir a faixa de valores de pixel mais claros e comprimir a faixa de valores de pixel mais escuros. Sendo assim, é possível normalizarmos as cores de uma determinada imagem. Utilizando o seguinte código:
 
```python3
import cv2

img = cv2.imread('pirate.tif')  
x = cv2.normalize(img.astype('double'), None, 0.0, 1.0, cv2.NORM_MINMAX)  
cv2.imshow('result', x)  
cv2.waitKey(0)  
cv2.destroyAllWindows()
```

Obtivemos o seguinte resultado normalizando a imagem de 0.0 à 1.0, como mostra um resultado satisfatório a seguir.
![](https://i.imgur.com/xacmmpT.png)
	 
 