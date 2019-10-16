# Leitura e escrita de imagens

### Leitura
`imagem = cv2.imread('nome da imagem')`

### Escrita
`cv2.imwrite('nome da imagem', imagem)`

### Visualização da imagem
`cv2.imshow('nome que aparece na janela', imagem)`

### Evita o fechamento da imagem
`cv2.waitKey(0)`

### Código exemplo
```python3
import cv2  # Importa o OpenCV

imagem_1 = cv2.imread('imagem_1.png')  # Lê o arquivo
cv2.imshow('imagem', imagem_1)  # Exibe a imagem
cv2.waitKey(0)  # Evita que a imagem feche automaticamente
cv2.imwrite('imagem_2.png', imagem_1)  # Escreve no arquivo
```
### Resultado
![](https://i.imgur.com/sg5x2GC.png)


[Link](https://pypi.org/project/opencv-python/) com as instruções para download da biblioteca cv2.
