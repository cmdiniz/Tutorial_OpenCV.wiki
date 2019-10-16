Transformação Logaritma

Crie um arquivo com o código abaixo:

```python3
import cv2
import numpy as np

# Lemos com o OpenCv a imagem que desejamos aplicar a transformação
imagem_1 = cv2.imread('imag.png', 0)

# O código abaixo é responsável por aplicar a transformação a imagem lida acima
imag_2 = np.uint8(np.log1p(imag_1))
thresh = 1
imag_3 = cv2.threshold(imag_2, thresh, 255, cv2.THRESH_BINARY)[1]

# Essa parte é responsável por nos fornecer as imagens que vemos abaixo 
cv2.imshow('input image', imag_1)
cv2.imshow('log transform', imag_3)

# As imagens permanecerão disponíveis durante o tempo definido abaixo 
cv2.waitKey(1000000)
cv2.destroyAllWindows()
```

Agora execute no seu terminal:

```python3 nome_arquivo.py```

Nas imagens abaixo podemos ver a imagem original à esquerda e a imagem resultante da transformação à direita.

![](https://user-images.githubusercontent.com/7799840/66882570-52d56280-efa1-11e9-827c-2be33819dd1c.png)