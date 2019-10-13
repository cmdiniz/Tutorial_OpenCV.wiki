# Histogramas

### Histograma
Os histogramas é uma ferramenta muito importante, pois a partir de um gráfico conseguimos adquirir muitas informações sobre determinada imagem, como por exemplo o nível de contraste, intensidade e etc.
Neste exemplo iremos usar a seguinte imagem colorida como exemplo.

![Imgur](https://i.imgur.com/w0xRel2.png)
 
 O utilização do histograma irá demonstrar a distribuição de pixeis no gráficos. Sabendo-se que está distribuição é dada pelas cores da imagem RGB. 

    # Autor: Victor  
	import cv2  
	import numpy as np  
	from matplotlib import pyplot as plt  
  
	img = cv2.imread('/home/victor/Documentos/standard_test_images/lena_color_256.tif')  
	cv2.imshow('Lena', img)  
	color = ('b', 'g', 'r')  
  
	for i,col in enumerate(color):  
    histr = cv2.calcHist([img],[i],None,[256],[0,256])  
    plt.plot(histr,color = col)  
    plt.xlim([0,256])  
	plt.show()
### Resultado
  Como resultado obtém-se o seguinte histograma resultante, assim é possível analisar a distribuição de cores RGB (Red, Green, Blue) da imagem.

![Imgur](https://i.imgur.com/w0xRel2.png)

![Imgur](https://i.imgur.com/QffDAwD.png)

### Equalização de histograma