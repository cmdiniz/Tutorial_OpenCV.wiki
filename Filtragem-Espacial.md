Os filtros espaciais são matrizes que percorrem toda a imagem alterando os valores dos pixels, a fim de corrigir, suavizar ou realçar determinadas regiões. Essas matrizes, denominadas máscaras ou núcleos, atuam modificando os valores referentes ao nível de cinza de cada pixel da imagem.

Esse procedimento de deslocamento da máscara sobre a imagem que efetua as devidas operações é denominado convolução.

## Filtro de média (blur)

O filtro de média é um filtro linear, utilizado para suavização de imagens. Ele substitui cada pixel da imagem pelo valor médio de sua vizinhança. Quanto maior a ordem da matriz que representa a máscara, maior será o número de pixels vizinhos considerados, logo, mais intenso será o efeito de suavização.

O filtro de média pode ser aplicado pela função blur da biblioteca OpenCV, que requer apenas dois parâmetros. O primeiro refere-se à imagem que será submetida ao filtro, o segundo, à dimensão da máscara que será aplicada. O código seguinte exemplifica como realizar a aplicação do filtro de média:

```python3
import cv2
import matplotlib.image as image
import matplotlib.pyplot as plt

fig,axis = plt.subplots(figsize = (24,10))

imgOriginal = image.imread('crianca.jpg')
imgTratada = cv2.blur(imgOriginal,(50,50))
plt.style.use("dark_background")

plt.subplot(2,4,1)
plt.imshow(imgOriginal)
plt.title('Imagem Original')

plt.subplot(2,4,2)
plt.imshow(imgTratada)
plt.title('Imagem Tratada')

```

## Filtragem Gaussiana (blur) 

```python3
imagem_2 = cv2.GaussianBlur(imagem_1, (5, 5), cv2.BORDER_DEFAULT)
```

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Filtragem%20espacial/blur.gif)

## medianBlur




## bilateralFilter
Completar
## Sobel
Completar
## Laplacian
Completar
## filter2D
Completar

***
[Anterior](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Histogramas) | 
[Próxima](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Transformada-de-Fourier-e-filtragem-no-dom%C3%ADnio-da-frequ%C3%AAncia)