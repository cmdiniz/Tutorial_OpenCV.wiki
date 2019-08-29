# Leitura e escrita de imagens

### Leitura
```
import cv2  # Importa o OpenCV

cv2.imread('nome da imagem.png')  # Lê o arquivo
```

### Escrita
```
import cv2  # Importa o OpenCV

cv2.imwrite('nome da imagem.png')  # Escreve no arquivo
```

### Visualização da imagem
```
import cv2  # Importa o OpenCV

image = cv2.imread('img.png')  # Lê o arquivo
cv2.imshow('image', image)  # Exibe a imagem
cv2.waitKey(0)  # Evita que a imagem feche automaticamente
```

