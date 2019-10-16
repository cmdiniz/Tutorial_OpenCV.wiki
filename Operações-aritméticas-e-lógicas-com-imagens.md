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

