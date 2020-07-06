### Método Utilizado ###
Será abordado um método de restauração de imagens denominado __inpainting__.

### Objetivos ###
* Aprender como remover pequenos ruídos, pinceladas, etc. em fotografias antigas; e
* conhecer funcionalidades __inpainting__ no OpenCV.

### Idéia do Método ###
 A maioria das pessoas deve possuir algumas fotos antigas e degradadas, em suas casas, com algumas manchas pretas, alguns traços e outros pequenos defeitos quaisquer.

 Você já pensou em restaurar essas imagens? Não se pode, simplesmente, apagá-los em uma ferramenta de pintura, pois apenas substituirá estruturas pretas por estruturas brancas, que não têm utilidade. Nesses casos, é usada uma técnica chamada de pintura de imagem (__inpainting__). A idéia básica é simples: substituir essas marcas ruins pelos pixels vizinhos para que pareçam a vizinhança.

 Considere, como exemplo de aplicação do método, as imagens (original e restaurada) mostradas abaixo:

![Exemplo de uso do método](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/restauracao_exemplo.png)

### Algoritmos Utilizados ###
O OpenCV fornece 2 algoritmos projetados para este fim e ambos podem ser acessados pela mesma função ****cv.inpaint()****.

#### 1. Algoritmo cv.INPAINT_TELEA ####
O primeiro algoritmo é baseado no artigo ****"Uma técnica de pintura de imagens baseada no método de marcha rápida"****, de Alexandru Telea e publicado no ano de 2004.

Considere uma região na imagem a ser pintada. O algoritmo começa a partir do limite desta região e entra no interior da região, preenchendo gradualmente tudo primeiro. É necessário pintar uma pequena vizinhança ao redor do pixel na vizinhança. Esse pixel é substituído pela soma ponderada, normalizada, de todos os pixels conhecidos na vizinhança. 

A seleção dos pesos é uma questão importante. É dada maior ponderação aos pixels próximos ao ponto, próximos ao normal do limite e aos que estão nos contornos do limite. Depois que um pixel é pintado, ele passa para o próximo pixel mais próximo usando o "Método de Marcha Rápida", também conhecido como __Fast March Method - FMM__ . 

Este método garante que os pixels próximos aos pixels conhecidos sejam pintados primeiro, para que funcione como uma operação heurística manual. Esse algoritmo é ativado usando o sinalizador ****cv.INPAINT_TELEA**** .

#### 2. Algoritmo cv.INPAINT_NS ####
O segundo algoritmo é baseado no artigo ****"Navier-Stokes, Dinâmica de Fluidos e Pintura de Imagem e Vídeo"**** de Marcelo de Bertalmio, Andrea L. Bertozzi e Guillermo Sapiro, publicado em 2001. 

Esse algoritmo é baseado na dinâmica de fluidos e utiliza equações diferenciais parciais. O princípio básico é heurisítico. Primeiro, ele percorre as arestas das regiões conhecidas para as regiões desconhecidas (porque as arestas devem ser contínuas). Ele continua isofoto (linhas unindo pontos com a mesma intensidade, assim como contornos unem pontos com a mesma elevação), combinando vetores de gradiente no limite da região de pintura. 

Para isso, são utilizados alguns métodos da dinâmica de fluidos. Uma vez obtidas, as cores são preenchidas para reduzir a variação mínima nessa área. Esse algoritmo é ativado usando o sinalizador ****cv.INPAINT_NS**** .

### Código e Exemplos ###
Primeiramente, deve-se criar uma máscara do mesmo tamanho da imagem de entrada, em que pixels diferentes de zero correspondem à área a ser pintada. Todo o resto é simples. A imagem está degradada com alguns traços pretos (adicionados manualmente). Os traços correspondentes foram criados com a ferramenta ****Paint****.

#### Exemplo OpenCV ####
Na imagem abaixo, a foto 1 mostra a entrada degradada enquanto a foto 2 é a máscara. A terceira imagem é o resultado do primeiro algoritmo e a última imagem é o resultado do segundo algoritmo.

O código de implementação, como pode-se ver, também é apresentado na mesma imagem.

![Exemplo de aplicação](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/exemplo_opencv.png)

#### Novos Exemplos ####
Serão utilizadas duas imagens, uma em preto e branco e outra colorida. Seguem abaixo as imagens danificadas e suas respectivas máscaras:

![rosto_avariado](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/rosto_avariado.png) ![mascara](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/rosto_mascara.png)

![bigben_avariado](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/bigben_avariado.png) ![mascara](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/bigben_mascara.png)

A seguir são demonstrados os códigos para realizar a recuperação das duas imagens através do sinalizador ****cv.INPAINT_TELEA****:

```python3
import cv2 as cv

##imagem bigben

img = cv.imread('bigben_avariado.png')
cv.imshow('bigben_avariado.png', img)
cv.waitKey(0)
mask = cv.imread('bigben_mascara.png', 0)
cv.imshow('mask', mask)
cv.waitKey(0)

dst = cv.inpaint(img, mask, 3, cv.INPAINT_TELEA)

cv.imshow('resultado', dst)
cv.waitKey(0)
cv.destroyAllWindows()

##imagem rosto

img = cv.imread('rosto_avariado.png')
cv.imshow('rosto_avariado.png', img)
cv.waitKey(0)
mask = cv.imread('rosto_mascara.png', 0)
cv.imshow('mask', mask)
cv.waitKey(0)

dst = cv.inpaint(img, mask, 3, cv.INPAINT_TELEA)

cv.imshow('resultado', dst)
cv.waitKey(0)
cv.destroyAllWindows()
```
A seguir são demonstrados os códigos para realizar a recuperação das duas imagens através do sinalizador ****cv.INPAINT_NS****:
```python3
import cv2 as cv

##imagem bigben

img = cv.imread('bigben_avariado.png')
cv.imshow('bigben_avariado.png', img)
cv.waitKey(0)
mask = cv.imread('bigben_mascara.png', 0)
cv.imshow('mask', mask)
cv.waitKey(0)

dst = cv.inpaint(img, mask, 3, cv.INPAINT_NS)

cv.imshow('resultado', dst)
cv.waitKey(0)
cv.destroyAllWindows()

##imagem rosto

img = cv.imread('rosto_avariado.png')
cv.imshow('rosto_avariado.png', img)
cv.waitKey(0)
mask = cv.imread('rosto_mascara.png', 0)
cv.imshow('mask', mask)
cv.waitKey(0)

dst = cv.inpaint(img, mask, 3, cv.INPAINT_NS)

cv.imshow('resultado', dst)
cv.waitKey(0)
cv.destroyAllWindows()
```
#### Resultados ####
Através da utilização de ambos os algoritmos foi possível a restauração das duas imagens satisfatoriamente.

![bigben_final](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/bigben.png) ![rosto_final](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/rosto.png)

### Artigos citados ###
1. Bertalmio, Marcelo, Andrea L. Bertozzi e Guillermo Sapiro. ****"Navier-stokes, dinâmica de fluidos e pintura de imagem e vídeo"****. In Computer Vision and Pattern Recognition, 2001. CVPR 2001. Anais da Conferência da IEEE Computer Society de 2001, vol. 1, pp. I-355. IEEE, 2001.
[Artigo](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/artigo1.pdf)

2. Telea, Alexandru. ****"Uma técnica de pintura de imagem baseada no método de marcha rápida"****. Journal of graphics tools 9.1 (2004): 23-34.
[Artigo](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/artigo2.pdf)