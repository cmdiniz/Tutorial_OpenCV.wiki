Os histogramas são ferramentas de extrema importância, pois a partir de um gráfico conseguimos adquirir muitas informações sobre determinada imagem, como por exemplo o nível de contraste, intensidade e etc.
 
O utilização do histograma irá demonstrar a distribuição de pixeis no gráficos. Sabendo-se que está distribuição é dada pelas cores da imagem RGB. 

```python3
histr = cv2.calcHist([img],[i],None,[256],[0,256]) 
```

Como resultado obtém-se o seguinte histograma resultante, assim é possível analisar a distribuição de cores RGB (Red, Green, Blue) da imagem.

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Histogramas/histograma.gif)

## Equalização de histograma

Nos dias de hoje, provavelmente todas as imagens digitais passa por uma equalização. A equalização permite melhorar os atributos de qualidade da imagem, um exemplo concreto do uso de equalização de histogramas é nos sistemas de câmeras para tornar as fotos melhores

O código para equalizar está imagem é simples e intuitivo.

```python3
imagem = cv2.cvtColor(imagem_1, cv2.COLOR_BGR2YUV)
imagem[:, :, 0] = cv2.equalizeHist(imagem[:, :, 0])
imagem_2 = cv2.cvtColor(imagem, cv2.COLOR_YUV2BGR)
```

É extremamente perceptível o aumento na qualidade da imagem após o uso da equalização, onde a primeira imagem é a original e a segunda é a mesma após a equalização.

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Histogramas/equalize.gif)

***
[Anterior](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Transforma%C3%A7%C3%B5es-de-intensidade) | 
[Próxima](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Filtragem-espacial)