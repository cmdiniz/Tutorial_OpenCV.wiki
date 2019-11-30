# Operações aritméticas e lógicas com imagens

### Adição
`cv2.add(imagem_1, imagem_2)`
### Subtração
`cv2.subtract(imagem_1, imagem_2)`
### Multiplicação
`cv2.multiply(imagem_1, imagem_2)`
### Divisão
`cv2.divide(imagem_1, imagem_2)`
### Complemento
`cv2.invert(imagem_1)`
### AND
`cv2.bitwise_and(imagem_1, imagem_2)`
### OR (União)
`cv2.bitwise_or(imagem_1, imagem_2)`
### XOR
`cv2.bitwise_xor(imagem_1, imagem_2)`
### NOT
`cv2.bitwise_not(imagem_1)`

### Código exemplo
```python3
import cv2  # Importa o OpenCV

imagem_1 = cv2.imread('img.png')  # Lê a imagem 1
imagem_2 = cv2.imread('img.png')  # Lê a imagem 2

imagem_1_add_imagem_2 = cv2.add(imagem_1, imagem_2)
cv2.imshow('imagem 1 add imagem 2', imagem_1_add_imagem_2)  # Exibe a imagem
cv2.waitKey(0)  # Evita que a imagem feche automaticamente

imagem_1_sub_imagem_2 = cv2.subtract(imagem_1, imagem_2)
cv2.imshow('imagem 1 sub imagem 2', imagem_1_sub_imagem_2)  # Exibe a imagem
cv2.waitKey(0)  # Evita que a imagem feche automaticamente

imagem_1_mult_imagem_2 = cv2.multiply(imagem_1, imagem_2)
cv2.imshow('imagem 1 multi imagem 2', imagem_1_mult_imagem_2)  # Exibe a imagem
cv2.waitKey(0)  # Evita que a imagem feche automaticamente

imagem_1_div_imagem_2 = cv2.divide(imagem_1, imagem_2)
cv2.imshow('imagem 1 div imagem 2', imagem_1_div_imagem_2)  # Exibe a imagem
cv2.waitKey(0)  # Evita que a imagem feche automaticamente

imagem_1_inv = cv2.invert(imagem_1)
cv2.imshow('imagem 1 inv', imagem_1_inv)  # Exibe a imagem
cv2.waitKey(0)  # Evita que a imagem feche automaticamente

imagem_1_and_imagem_2 = cv2.bitwise_and(imagem_1, imagem_2)
cv2.imshow('imagem 1 and imagem 2', imagem_1_and_imagem_2)  # Exibe a imagem
cv2.waitKey(0)  # Evita que a imagem feche automaticamente

imagem_1_or_imagem_2 = cv2.bitwise_or(imagem_1, imagem_2)
cv2.imshow('imagem 1 or imagem 2', imagem_1_or_imagem_2)  # Exibe a imagem
cv2.waitKey(0)  # Evita que a imagem feche automaticamente

imagem_1_xor_imagem_2 = cv2.bitwise_xor(imagem_1, imagem_2)
cv2.imshow('imagem 1 xor imagem 2', imagem_1_xor_imagem_2)  # Exibe a imagem
cv2.waitKey(0)  # Evita que a imagem feche automaticamente

imagem_1_not = cv2.bitwise_not(imagem_1)
cv2.imshow('imagem 1 not', imagem_1_not)  # Exibe a imagem
cv2.waitKey(0)  # Evita que a imagem feche automaticamente
```

### Exemplos
### Imagens Usadas
![](https://i.imgur.com/PyYIX3z.png)
![](https://i.imgur.com/MmIKZLN.png)

Adição:

![](https://i.imgur.com/IYYmtWf.png)

Subtração:

![](https://i.imgur.com/egnW388.png)

Multiplicação

![](https://i.imgur.com/1X2dgq5.png)

Divisão

![](https://i.imgur.com/K5NG6LK.png)

AND

![](https://i.imgur.com/UX9F6rR.png)

OR

![](https://i.imgur.com/czYzcX2.png)

XOR

![](https://i.imgur.com/N0Xil7a.png)

NOT

![](https://i.imgur.com/RwWVBV2.png)

### AddWeighted

Esse método é formado da seguinte forma:

`dst = cv2.addWeighted(src1, alpha, src2, beta, gamma[, dst[, dtype]])`

Ele é calculado de acordo com os parâmetros.

`dst = src1 * alpha + src2 * beta + gamma`

**Paremêtros**

**src1** - _primeira matriz de entrada._

**alpha** - _peso dos primeiros elementos da matriz._

**src2** - _segunda matriz de entrada do mesmo tamanho e número de canal que src1._

**beta** - _peso dos segundos elementos da matriz._

**gama** - _escalar adicionado a cada soma._

**dtype** - _profundidade opcional da matriz de saída; quando as duas matrizes de entrada têm a mesma profundidade, o dtype pode ser definido como -1, o que será equivalente a src1.depth ()._

 
**Código:**

```python
import cv2
import numpy as np
# leitura das matrizes (imagens)
src1 = cv2.imread('img_A.jpg')
src2 = cv2.imread('img_B.jpg')
# Para ser feito esse calculo é necessário que as imagens (matrizes) tenham o mesmo tamanho. 
# Por isso aqui redimensionamos a src2 com o tamanho da src1
src2 = cv2.resize(src2, src1.shape[1::-1])
# chamamos o método com seus respectivos paramêtros
dst = cv2.addWeighted(src1, 0.2, src2, 0.4, 128)
# criamos outra imagem para guardar o resultado gerado pelo cálculo das matrizes acima.
img_3 = cv2.imwrite('opencv_add_weighted.jpg', dst)

```
**Imagens:**

<img src="https://user-images.githubusercontent.com/7799840/69905099-0ea1f400-138e-11ea-9e17-01416d9ffe56.png" width="700" heigth="1000"/>

<img src="https://user-images.githubusercontent.com/7799840/69904961-7e16e400-138c-11ea-8772-294374395ad4.jpg" width="400" heigth="500"/>