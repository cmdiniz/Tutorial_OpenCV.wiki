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
```
import cv2  # Importa o OpenCV

image = cv2.imread('imagem_1.png')  # Lê o arquivo
cv2.imshow('image', image)  # Exibe a imagem
cv2.waitKey(0)  # Evita que a imagem feche automaticamente
cv2.imwrite('imagem_2.png', image)  # Escreve no arquivo
```

