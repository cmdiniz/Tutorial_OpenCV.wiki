## Filtragem espacial

### Filtragem Gaussiana (blur) 

```python 
import cv2
import numpy

#ler imagem
img_1 = cv2.imread('gui.png', cv2.IMREAD_UNCHANGED)

# aplicando gaussiano blur na img_1, com uma maskara do tamanho 5x5 
img_2 = cv2.GaussianBlur(img_1,(5,5),cv2.BORDER_DEFAULT)

# mostra o input e output das imagens
cv2.imshow('input image', img_1)
cv2.imshow('gaussian transform', img_2)
cv2.waitKey(1000000)
cv2.destroyAllWindows()
```
Em seu terminal, rode o comando abaixo:

`python3 nome_arquivo.py`

Imagem de entrada *vs* imagem resultante:

![img_filter](https://user-images.githubusercontent.com/7799840/67171506-c73b4780-f38d-11e9-90f4-200c61b758c6.png)