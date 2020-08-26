Nessa seção você aprenderá como dar os primeiros passos utilizando a biblioteca OpenCV, fazendo uso dos comandos básicos disponíveis para o tratamento de imagens.

# O Básico

Ao iniciar um programa Python, a primeira coisa que você deverá fazer para utilizar a biblioteca OpenCV é importa-lá. Sua importação é obrigatória para utilizar suas funções. Para isso, no cabeçalho do seu arquivo Python você deverá inserir a seguinte linha de código:
```python
import cv2
``` 
Abaixo serão demostradas funções básicas para manipulação das imagens, bem como um código ao final demonstrando todas elas.

### Leitura
A leitura de uma imagem utilizando o OpenCV é feita utilizando a função cv2.imread(caminho, flag). A função retorna uma imagem que é atribuída a uma variável, a seguinte forma:

```python
imagem = cv2.imread('nome do arquivo da imagem', flag)
```
Se a imagem estiver em um diretório diferente do diretório do arquivo .py, você deverá passar junto com o nome da imagem o caminho completo da localização do arquivo de imagem. 

O segundo argumento da função cv2.imread() é uma flag que possui três opções:

```
cv2.IMREAD_COLOR : Lê uma imagem colorida. Qualquer transparência será eliminada. Esta é a flag padrão.
cv2.IMREAD_GRAYSCALE : Lê uma imagem em escala de cinza. Usar quando a imagem está em escala de cinza.
cv2.IMREAD_UNCHANGED : Lê uma imagem incluindo o canal alpha.
```

Exemplo de leitura de imagem em escala de cinza:

```python
imagem = cv2.imread('lena_gray_512.tif', cv2.IMREAD_GRAYSCALE)
```


### Escrita
A escrita de uma imagem utilizando o OpenCV é feita da seguinte forma: 
```python
cv2.imwrite('nome do arquivo da imagem', variável da imagem)
```
O primeiro argumento é o nome do arquivo da imagem e o segundo argumento é a variável onde está a imagem no programa, que você deseja salvar.

Exemplo de escrita de imagem:

```python
imagem = cv2.imwrite('lena.png', imagem)
```
Assumindo que a imagem foi lida e atribuída na variável imagem, ela será salva no arquivo lena.png.

### Visualização
A visualização de uma imagem utilizando o OpenCV é feita da seguinte forma: 
```python
cv2.imshow('nome que aparece na janela', imagem)
```

### Fechamento ao executar
Para evitar o fechamento de uma imagem ao executar o código, utiliza-se o seguinte código: 
```python
cv2.waitKey(0)
```

### Destruir janela(s)
Esses métodos servem para fechar janelas e desalocar qualquer uso de memória associado a elas.

#### destroyWindow()
Esse método destrói apenas uma janela. Como argumento passamos o nome da janela que queremos destruir.
```
cv2.destroyWindow(window_name)
```

#### destroyAllWindows()
Esse método destrói todas as janelas abertas e não é necessário passar nenhum argumento.
```python
cv2.destroyAllWindows()
```

Para um programa simples, não é necessário o uso destas funções visto que todos os recursos e janelas do aplicativo são fechados automaticamente pelo sistema operacional na saída.

### Código exemplo
```python3
import cv2

imagem_1 = cv2.imread('cameraman.tif') 
cv2.imshow('imagem', imagem_1) 
cv2.waitKey(0)
cv2.imwrite('imagem_2.png', imagem_1) 
cv2.destroyAllWindows()
```

Neste código, é importada em seu cabeçalho a biblioteca para uso de suas funções. Na sequência, a variável de nome `imagem_1` é utilizada para armazenar os dados que foram abertos do arquivo `cameraman.tif`. Esses dados foram armazenados na variável quando utilizamos a função `cv2.imread` para ler seus dados. A partir daí é feita a exibição da imagem em uma janela utilizando a função `cv.imgshow` e é definida a propriedade que fará com que a janela permaneça estática na tela. Para finalizar, é escrita em uma nova imagem os dados e, ao clicar em fechar nas funções disponíveis, todas as janelas são finalizadas e seus processos destruídos. 

### Resultado
![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Iniciando%20no%20OpenCV/example.gif)

### Informações Básicas de Imagens
Nesta seção, vamos aprender a acessar e modificar valores dos pixels, acessar propriedades das imagens, definir uma região de interesse(ROI) e por fim, dividir e mesclar imagens.
Quase todas as operações nesta seção estão relacionadas principalmente ao Numpy, e não ao OpenCV. É necessário um bom conhecimento do Numpy para escrever um código melhor otimizado com o OpenCV.

#### Acessando e modificando valores dos pixels
Primeiro vamos carregar uma imagem colorida:
```python3
import numpy as np
import cv2 as cv

img = cv.imread('messi5.jpg')
```
Você pode acessar o valor de um pixel por suas coordenadas de linha e coluna. Para imagem BGR, ele retorna uma matriz de valores azul, verde e vermelho. Para imagem em escala de cinza, apenas a intensidade correspondente é retornada.

```python3
px = img[100,100]
print( px )
#saída: [157 166 200]

# acessando somente o pixel azul
azul = img[100,100,0]
print( azul )
#saída: 157
```
Você pode modificar os valores dos pixels da mesma maneira.
```python3
img[100,100] = [255,255,255]
print( img[100,100] )
#saída:[255 255 255]
```
##### Atenção
Numpy é uma biblioteca otimizada para cálculos rápidos de vetores (array). Portanto, basta acessar cada valor de pixel e modificá-lo, sendo um processo muito lento.

##### Nota
O método acima é normalmente utilizado para selecionar uma região de uma matriz, digamos as 5 primeiras linhas e as 3 últimas colunas. Para acesso individual dos pixels, os métodos de array Numpy, array.item() e array.itemset() são considerados melhores. No entanto, eles sempre retornam um escalar. Portanto, se você quiser acessar todos os valores B, G, R, precisará chamar array.item() separadamente para cada valor.

#### Melhor método de acesso e edição de pixels

```python3
# acessando o valor vermelho
img.item(10,10,2)
#saída: 59

# modificando valor vermelho
img.itemset((10,10,2),100)
img.item(10,10,2)
#saída: 100
```

#### Acessando as Propriedades da Imagem
As propriedades da imagem incluem número de linhas, colunas e canais; tipo de dados da imagem; número de pixels; etc.
O formato de uma imagem é acessado por img.shape. Este, retorna uma tupla do número de linhas, colunas e canais (se a imagem for colorida):

```python3
print(img.shape)
#saída: (342, 548, 3)
```
##### Nota
Se uma imagem estiver em escala de cinza, a tupla retornada conterá apenas o número de linhas e colunas. Portanto, é um bom método para verificar se a imagem carregada é em escala de cinza ou em cores.

##### O número total de pixels é acessado por img.size
```python3
print(img.size)
#saída: 562248
```

##### O tipo de dados da imagem é obtido por img.dtype
```python3
print(img.dtype)
#saída: uint8
```
##### Nota
img.dtype é muito importante durante a depuração, porque um grande número de erros no código OpenCV-Python é causado por tipo de dados inválidos.

#### Imagem ROI (Region of Interest / Região de interesse)
Às vezes, você terá que manipular com certas regiões das imagens. Para a detecção dos olhos nas imagens, a primeira detecção de rosto é feita em toda a imagem. Quando um rosto é obtido, selecionamos a região do rosto sozinha e procuramos olhos dentro dela, em vez de pesquisar a imagem inteira. Melhora a precisão (porque os olhos estão sempre nos rostos, óbvio) e o desempenho (porque procuramos em uma área pequena).

O ROI é obtido novamente usando a indexação Numpy. Aqui selecionamos a bola e copiamos para outra região da imagem:
```python3
bola = img[280:340, 330:390]
img[273:333, 100:160] = bola
```
##### Resultado
![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/Informa%C3%A7%C3%B5es-B%C3%A1sicas-de-Imagens/Iniciando%20no%20OpenCV/roi.jpg)

#### Divisão e mesclagem de canais de imagem
Às vezes, você precisará trabalhar separadamente nos canais B, G, R de uma imagem. Nesse caso, você precisa dividir a imagem BGR em canais únicos. Em outros casos, pode ser necessário ingressar nesses canais individuais para criar uma imagem BGR. Você pode fazer isso com o código abaixo

```python3
b,g,r = cv.split(img)
img = cv.merge((b,g,r))
```
ou

```python3
b = img[:,:,0]
```
Suponha que você queira definir todos os pixels vermelhos como zero - não é necessário dividir os canais primeiro. A indexação numpy é mais rápida:

```python3
img[:,:,2] = 0
```
##### Atenção
cv.split() é uma operação de muito custo (em termos de tempo). Portanto, use-o apenas se necessário. Caso contrário, vá para a indexação do Numpy.

***
[Anterior](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Como-Instalar%3F) | 
[Próxima](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Operações-Aritméticas-e-Lógicas)