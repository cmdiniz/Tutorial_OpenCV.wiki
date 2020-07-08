Um histograma é uma representação gráfica da distribuição de intensidade de pixels de uma imagem. Ele mostra a quantificação do número de pixels para cada valor de intensidade considerado (0-255, para uma imagem em escala de cinza, por exemplo). O valor da intensidade normalmente é representado no eixo x e a quantidade de pixels no eixo y, conforme o exemplo abaixo:


<img src="https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Histogramas/histogram_example.png" width="400" class="center">


Ao observar um histograma é possível inferir sobre o contraste, brilho, distribuição de intensidade, etc, de uma imagem. A região mais à esquerda do histograma representa os pixels mais escuros e a região da direita, os mais claros.

Além de obter informações é possível também, modificar imagens, através de alterações nos seus histogramas. O OpenCV fornece várias funções prontas para estes tipos de tratamento, conforme veremos a seguir.


## Histogramas

Os histogramas são ferramentas de extrema importância na análise de uma determinada imagem, visto que a partir do gráfico conseguimos adquirir muitas informações, como o nível de contraste, intensidade e etc.
 
A utilização do histograma irá demonstrar a distribuição de pixeis em forma de gráfico e utilizando a distribuição de cores RGB.

Para gerar o histograma de uma imagem, basta utilizar o seguinte código:

```python3
histr = cv2.calcHist([img],[i],None,[256],[0,256]) 
```

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Histogramas/histograma.gif)

## Equalização de histogramas

Nos dias de hoje, provavelmente todas as imagens digitais passam por uma equalização. A equalização permite melhorar os atributos de qualidade da imagem. Um exemplo concreto do uso de equalização de histogramas é nos sistemas de câmeras, onde é utilizado para melhorar a qualidade das fotos.

Para realizar a equalização do histograma de uma imagem, basta utilizar o seguinte código:

```python3
imagem = cv2.cvtColor(imagem_1, cv2.COLOR_BGR2YUV)
imagem[:, :, 0] = cv2.equalizeHist(imagem[:, :, 0])
imagem_2 = cv2.cvtColor(imagem, cv2.COLOR_YUV2BGR)
```

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Histogramas/equalize.gif)

***
[Anterior](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Transforma%C3%A7%C3%B5es-de-intensidade) | 
[Próxima](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Filtragem-espacial)