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

Nos dias de hoje, provavelmente todas as imagens digitais passa por uma equalização. A equalização permite melhorar os atributos de qualidade da imagem, um exemplo concreto do uso de equalização de histogramas é nos sistemas de câmeras para tornar as fotos melhores. Neste exemplo utilizaremos a seguinte imagem.

![Imgur](https://i.imgur.com/BFJN6vZ.png)

O código para equalizar está imagem é simples e intuitivo.

    # Autor: Victor  
	import cv2  
  
	img = cv2.imread('/home/victor/Documentos/standard_test_images/lena_gray_512.tif')  
	img_to_yuv = cv2.cvtColor(img, cv2.COLOR_BGR2YUV)  
	img_to_yuv[:, :, 0] = cv2.equalizeHist(img_to_yuv[:, :, 0])  
	hist_equalization_result = cv2.cvtColor(img_to_yuv, cv2.COLOR_YUV2BGR)  
  
	cv2.imwrite('/home/victor/Documentos/standard_test_images/result2.jpg', hist_equalization_result)

## Resultado

É extremamente perceptível o aumento na qualidade da imagem após o uso da equalização, onde a imagem da esquerda é a imagem original e a imagem da direita é a mesma após a equalização.

![Imgur](https://i.imgur.com/rn2QZRo.jpg)
