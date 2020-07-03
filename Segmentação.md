Nessa seção será demostrada a técnica para a detecção de bordas de uma imagem juntamente a biblioteca OpenCV.

## Detecção de Bordas

A detecção de bordas foi desenvolvida pelo professor John F. Canny da Universidade da Califórnia, e ele foi pioneiro no desenvolvimento do algoritmo capaz de detectar as bordas em uma imagem. O mesmo foi batizado como o "Algoritmo de Canny". Esta operação satisfaz três critérios básicos, sendo elas:

 - **Baixa taxa de erro:** Todas as bordas deverão ser encontradas e as bordas detectadas devem ser o mais próximo possível das bordas verdadeiras.
 - **Os pontos de borda devem estar bem localizados:** A distância entre um ponto marcado como uma borda pelo detector e o centro da borda verdadeira deve ser mínima.
 - **Resposta de um único ponto de borda:**  O detector deve retomar apenas um ponto para cada ponto de borda verdadeiro.
 
A detecção de bordas de uma imagem utilizando o algoritmo de Canny junto com o OpenCV é feita da seguinte forma:

```python3
imagem_2 = cv2.Canny(imagem_1, 100, 200)
```

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Segmenta%C3%A7%C3%A3o/canny.gif)

## Watershed

O Watershed é uma técnica de segmentação de imagens que utiliza gradientes descendentes para identificar regiões de fronteira e de convergência do gradiente. Desenvolvido por Beucher & Mathmatique, em 1991. o método tem como inspiração a geografia, onde a imagem a ser segmentada é tratada como um relevo, onde o valor de intensidade no nível de cinza é a altura de tal relevo. A parte mais baixa do relevo é tratada como uma bacia hidrográfica e, assim, particionando a imagem em duas regiões distintas, conclui o processo de segmentação.

As principais vantagens do método, em relação a linearização por exemplo, são:

 - Obtenção de imagens segmentadas em mais de duas regiões, algo que não é possível com a limearização, já que ela divide apenas em uma imagem superior e outra inferior.
 - O controle do modo como as regiões são formadas, segmentando a imagem.

A desvantagem da técnica é que normalmente precisa-se conhecer os pontos onde será considerado como as bacias hidrográficas. Se feito um posicionamento aleatório, a segmentação pode se tornar muito fragmentada, o que não é interessante.

Um exemplo de como utilizar a *Transformação de Distância* junto com o algoritmo Watershed para segmentar objetos que se tocam mutuamente, é visto na imagem das moedas abaixo, que estão se "tocando". Mesmo se você limiar, ela estará se tocando.

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Segmenta%C3%A7%C3%A3o/watershed1.jpg)

Primeiro, encontramos uma estimativa aproximada das moedas. Para isso, podemos usar a *binarização do Otsu's*, código abaixo.

```python3
import numpy as np
import cv2 as cv
from matplotlib import pyplot as plt
img = cv.imread('moedas.png')
gray = cv.cvtColor(img,cv.COLOR_BGR2GRAY)
ret, thresh = cv.threshold(gray,0,255,cv.THRESH_BINARY_INV+cv.THRESH_OTSU)
```
O Resultado é observado na imagem abaixo:

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Segmenta%C3%A7%C3%A3o/watershed2.jpg)

Agora é preciso remover pequenos ruídos brancos na imagem. Para isso, podemos usar a *abertura morfológica*. Para remover pequenos orifícios no objeto, podemos usar o *fechamento morfológico*. Portanto, agora sabemos com certeza que a região próxima ao centro dos objetos está em primeiro plano e a região muito distante do objeto está em segundo plano. Somente a região que não temos certeza é a região limite das moedas.

Então, precisamos extrair a área que temos certeza de que são moedas. A erosão remove os pixels do limite. Portanto, o que resta, podemos ter certeza de que é moeda. Isso funcionaria se os objetos não estivessem se tocando. Mas, como eles estão se tocando, outra boa opção seria encontrar a transformação de distância e aplicar um limite adequado. Em seguida, precisamos encontrar a área na qual temos certeza de que não são moedas. Para isso, dilatamos o resultado. A dilatação aumenta o limite do objeto para o fundo. Dessa forma, podemos garantir que qualquer região do plano de fundo seja realmente um plano de fundo, já que a região limite é removida. Veja a imagem abaixo.

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Segmenta%C3%A7%C3%A3o/watershed3.jpg)

As demais regiões são aquelas que não temos ideia, seja de moedas ou de fundo. O algoritmo Watershed deve encontrá-lo. Essas áreas são normalmente em torno dos limites das moedas onde o primeiro plano e o fundo se encontram (ou até duas moedas diferentes se encontram). Isso pode ser chamado de borda e pode ser obtido subtraindo a área *sure_fg* da área *sure_bg*, código abaixo.

```python3
# Remoção de ruído
kernel = np.ones((3,3),np.uint8)
abertura = cv.morphologyEx(thresh,cv.MORPH_OPEN,kernel, iterations = 2)

# Área de fundo certo (sure background area)
sure_bg = cv.dilate(abertura,kernel,iterations=3)

# Encontrar uma área segura em primeiro plano (Finding sure foreground area)
dist_transform = cv.distanceTransform(abertura,cv.DIST_L2,5)
ret, sure_fg = cv.threshold(dist_transform,0.7*dist_transform.max(),255,0)

# Localizando regiões desconhecidas (Finding unknown region)
sure_fg = np.uint8(sure_fg)
unknown = cv.subtract(sure_bg,sure_fg) 
```

Veja o resultado. Na imagem limiar, obtemos algumas regiões de moedas que temos certeza de que são moedas e que agora são destacadas. (Em alguns casos, você pode estar interessado apenas na segmentação de primeiro plano, não na separação de objetos que se tocam mutuamente. Nesse caso, você não precisa usar a *transformação de distância*, apenas a erosão é suficiente. A erosão é apenas outro método para extrair uma área segura do primeiro plano.)

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Segmenta%C3%A7%C3%A3o/watershed4.jpg)

Após saber com certeza quais são as regiões das moedas, quais são os antecedentes e tudo, criamos o marcador (uma matriz do mesmo tamanho da imagem original, mas com o tipo de dados int32) e rotulamos as regiões dentro dela. As regiões que sabemos com certeza (em primeiro plano ou em segundo plano) são rotuladas com números inteiros positivos, mas com números diferentes e a área que não sabemos com certeza é deixada como zero. Para isso, usamos *cv.connectedComponents()*. Ele rotula o fundo da imagem com 0 e outros objetos são rotulados com números inteiros a partir de 1.

Mas sabemos que se o fundo estiver marcado com 0, Watershed considerará como área desconhecida. Então, queremos marcá-lo com um número inteiro diferente. Então, marcaremos a região desconhecida, com 0, código abaixo.

```python3
# Rotulando o marcador
ret, markers = cv.connectedComponents(sure_fg)

# Adicione 1 a todos os marcadores para garantir que o plano de fundo não seja 0, mas 1
markers = markers+1

# Agora, marque a região desconhecida com zero
markers[unknown==255] = 0 
```
Veja o resultado mostrado no mapa de cores do *JET*. A região azul escura mostra a região desconhecida. Moedas seguras são coloridas com valores diferentes. A área restante com certeza de fundo é exibida em azul mais claro em comparação com a região desconhecida.

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Segmenta%C3%A7%C3%A3o/watershed5.jpg)

Agora nosso marcador está pronto. É hora da etapa final, aplique o Watershed. A imagem do marcador será modificada. A região do limite será marcada com -1, código abaixo.

```python3
markers = cv.watershed(img,markers)
img[markers == -1] = [255,0,0]
```

Veja o resultado abaixo. Para algumas moedas, a região em que se tocam é segmentada corretamente e, para algumas, não.

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Segmenta%C3%A7%C3%A3o/watershed6.jpg)

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Segmenta%C3%A7%C3%A3o/watershed.gif)

***
[Anterior](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Opera%C3%A7%C3%B5es-morfol%C3%B3gicas)



## Thresholding (Limiar)

É uma técnica no OpenCV, que é a atribuição de valores de pixel em relação ao valor limite fornecido. No limiar, cada valor de pixel é comparado com o valor limite. Se o valor do pixel for menor que o limite, ele será definido como 0; caso contrário, será definido como um valor máximo (geralmente 255). O limiar é uma técnica de segmentação muito popular, usada para separar um objeto considerado como primeiro plano e seu plano de fundo. Um limite é um valor que possui duas regiões em ambos os lados, ou seja, abaixo do limite ou acima dele.

Uma das derivações do Limiar é o Limiar Binário onde os pixels são 255 ou 0. Em vários casos, preto ou branco.
Parâmetros da Imagem:

- O primeiro parâmetro aqui é a imagem;
- O próximo parâmetro é o limite, estamos escolhendo 200;
- O próximo é o valor máximo, que escolhemos como 255;
- O ultimo temos o tipo de limite, que escolhemos como THRESH_BINARY;

- Código Abaixo Explicando como é aplicado  o THRESH_BINARY :

```python3

from matplotlib import pyplot as plt
import cv2 
import numpy as np
import imageio

fig,axis = plt.subplots(figsize = (16,8))
img = imageio.imread('children.jpg')
orginal = cv2.cvtColor(img, cv2.COLOR_BGR2BGRA)

retval, threshold = cv2.threshold(img, 200, 255, cv2.THRESH_BINARY)
imagemajustada = np.hstack((img, threshold))
 
plt.imshow(imagemajustada)


```

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Segmentação/ThreshHoldBinary.PNG)

