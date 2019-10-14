# Transformação de Intensidade

### Transformação de Intensidade

Nesta seção será abordado as três principais transformações de intensidade, sendo eles a Limiarização, a Transformação Logarítmica e a Transformação Exponencial.

 - **Limiarização:** Esta função é conhecida por fazer uma binarização de imagem, ou seja, é responsável por mapear uma imagem em dois níveis (Preto e Branco). Para um melhor esclarecimento vamos analisar o exemplo a seguir. Vamos utilizar a seguinte imagem.
![Imgur](https://i.imgur.com/VUrgbBu.png)

Para aplicar a limiarização, basta utilizar o seguinte código:

	    # Autor: Victor  
		import cv2  
  
		img = cv2.imread('/home/victor/Documentos/standard_test_images/mandril_color.tif', 0)  
		limiar, imgLimiar = cv2.threshold(img, 128, 255, cv2.THRESH_TOZERO_INV)  
		cv2.imshow('Limiar', imgLimiar)  
		cv2.waitKey(0)  
		cv2.destroyAllWindows()
		
	### Resultado
	Como resultado podemos perceber uma binarização da imagem colorida mostrada no exemplo acima. 
	![Imgur](https://i.imgur.com/T01xAxk.png)

 -  **Transformação Logarítmica:** Esta transformação tem como principal objetivo comprimir a faixa de valores de pixel mais claros e expandindo a faixa de valores de pixel mais escuros. Vamos analisar um exemplo com a seguinte imagem. 
 ![Imgur](https://i.imgur.com/edLRfBn.png)

	 Para aplicarmos o logaritmo em uma imagem utilizamos a seguinte equação:

	> s = c*log (1 + r)
	
	Transcrevendo este conceita para o código em python:
	

	    # Autor: Victor  
		import cv2  
		import numpy as np  
  
		img = cv2.imread('/home/victor/Documentos/standard_test_images/cameraman.tif')  
		img_log = (np.log(img+1)/(np.log(1+np.max(img))))*255  
		img_log = np.array(img_log, dtype=np.uint8)  
		cv2.imshow('log_image',img_log )  
		cv2.imshow('original_img',img)  
		cv2.waitKey(0)
	 
	 ### Resultado
	 Após rodar o código, obteve-se o seguinte resultado, onde na esquerda é a imagem original e na esquerda a imagem logarítmica:
	 ![Imgur](https://i.imgur.com/y9GhxnO.png)

 - **Transformação Exponencial:** Esta transformação tem como principal objetivo expandir a faixa de valores de pixel mais claros e comprimir a faixa de valores de pixel mais escuros. Sendo assim, é possível normalizarmos as cores de uma determinada imagem. Utilizando o seguinte código:
 
		#Autor: Victor 
		import cv2  
		img = cv2.imread('/home/victor/Documentos/standard_test_images/pirate.tif')  
		x = cv2.normalize(img.astype('double'), None, 0.0, 1.0, cv2.NORM_MINMAX)  
		cv2.imshow('result', x)  
		cv2.waitKey(0)  
		cv2.destroyAllWindows()
	

	### Resultado	
	Obtivemos o seguinte resultado normalizando a imagem de 0.0 à 1.0, como mostra um resultado satisfatório a seguir.
	![Imgur](https://i.imgur.com/xacmmpT.png)
	 
 