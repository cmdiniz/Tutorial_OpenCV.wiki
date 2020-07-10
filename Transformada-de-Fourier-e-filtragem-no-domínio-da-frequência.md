Nessa seção você aprenderá como utilizar a Transformada de Fourier e a filtragem no domínio da frequência juntamente a biblioteca OpenCV.

## **Transformada de Fourier - Espectro de frequência**
De acordo com a teoria de Fourier, qualquer função periódica f(x) pode ser expressa como a soma de funções senoidais de diferentes frequências com coeficientes adequados. A mesma ideia se aplica a funções bidimensionais f(u,v) as quais podem ser obtidas através da superposição ponderada de funções harmônicas 2D. 

Conforme já comentado, imagens são representadas em seu domínio espacial através de uma função bidimensional f(u,v) que expressa a intensidade da imagem no ponto (u,v). A transformada de Fourier de uma imagem por sua vez produz uma representação da taxa de variação na intensidade da imagem em ambas as direções u e v. O resultado da transformada de Fourier de uma imagem também é denominado de espectro de frequência da imagem. 

O exemplo abaixo exemplifica a obtenção do espectro de frequência de uma imagem através do OpenCV no Python. 

```python3
import cv2
import numpy as np # inclusão do pacote que implementa a FFT
from matplotlib import pyplot as plt

img = cv2.imread('fig_1.tif',0)
f = np.fft.fft2(img) # calcula a FFT
fshift = np.fft.fftshift(f) # efetua um deslocamento para centralizar a imagem
magnitude_spectrum = 20*np.log(np.abs(fshift)) # Obtém a magnitude do espectro -> amplitude para cada uma das frequências

plt.subplot(121),plt.imshow(img, cmap = 'gray')
plt.title('Imagem de Entrada'), plt.xticks([]), plt.yticks([])
plt.subplot(122),plt.imshow(magnitude_spectrum, cmap = 'gray')
plt.title('Espectro de Frequência'), plt.xticks([]), plt.yticks([])
plt.show()
```
<p align="center">
  <img width="1024" height="391" src="https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transformada%20de%20Fourier%20e%20filtragem%20no%20dom%C3%ADnio%20da%20frequ%C3%AAncia/espectro_de_imagem.png">
</p>


Devido a listra vertical na origem (u = 0) do espectro é possível detectar uma predominância das baixas frequências na imagem de entrada, por outro lado a listra horizontal na origem (v = 0) possui uma amplitude menor e representa a existência de componentes em todas as frequências porém com intensidade reduzida. A existência de componentes em todas as frequências se dá em função da variação abrupta de intensidade na imagem que ocorre nas bordas dos quadrados, este efeito é semelhante ao ocorrido na transformada de Fourier da função degrau.    

## Filtragem no domínio da frequência
A maior contribuição da transformada de Fourier para o processamento de imagens se dá na facilidade de criação de filtros no domínio da frequência. Devido a característica bidimensional do espectro da imagem os filtros no domínio da frequência são representados através de circunferências centradas na origem do espectro. 

A elaboração de um filtro se dá primeiramente pela obtenção do espectro da imagem T(u,v) = F{f(x,y)}, posteriormente através da análise do espectro é possível verificar quais são as frequências dominantes na imagem, assim como um eventual ruído que precisa ser removido. Após a determinação do filtro H(u,v) o mesmo é multiplicado no domínio da frequência (operação equivalente a convolução no domínio espacial) pelo espectro da imagem H(u,v)*T(u,v), por fim é calculada a transformada inversa de Fourrier g(x,y) = F<sup>-1</sup>{H(u,v)*T(u,v)} que representa a imagem filtrada, porém novamente em seu domínio espacial. 

<p align="center">
  <img width="836" height="143" src="https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transformada%20de%20Fourier%20e%20filtragem%20no%20dom%C3%ADnio%20da%20frequ%C3%AAncia/fourier_processamento_de_imagem.png?raw=true">
</p>

Abaixo segue a definição de uma função de utilização recorrente na filtragem no domínio da frequência. Esta função calcula a distância entre um ponto e a origem do espectro em que P = 2M e Q = 2N e MxN representa as dimensões da imagem de entrada.

<p align="center">
  <img width="452" height="60" src="https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transformada%20de%20Fourier%20e%20filtragem%20no%20dom%C3%ADnio%20da%20frequ%C3%AAncia/funcao_d.png?raw=true">
</p>

```python3
def calculaDistancia(p,centro):
    return pow(pow( p[0]-centro[0] , 2) + pow( p[1]-centro[1] , 2),1/2)
```

### **Filtro passa-altas Ideal**
Um filtro passa-altas tem como finalidade a remoção das baixas frequências e proporcionar um realce das mudanças abruptas de intensidade nos pixels da imagem. Os filtros passa-altas são comumente utilizados para detecção de bordas. A função de transferência do filtro é ilustrada abaixo.

<p align="center">
  <img width="999" height="310" src="https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transformada%20de%20Fourier%20e%20filtragem%20no%20dom%C3%ADnio%20da%20frequ%C3%AAncia/passa_altas_ft2.png?raw=true">
</p>

A equação que define o filtro no domínio em frequência é demonstrada abaixo.

<p align="center">
  <img width="538" height="118" src="https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transformada%20de%20Fourier%20e%20filtragem%20no%20dom%C3%ADnio%20da%20frequ%C3%AAncia/passa_altas_ideal.png?raw=true">
</p>

O exemplo abaixo ilustra uma função para obtenção de um filtro passa-altas ideal assim como sua aplicação na filtragem de uma imagem com o OpenCV no Python. 

```python3
def passaAltasIdeal(D0, img):
    filtro = np.ones(img[:2])
    linhas, colunas = img[:2]
    centro = (linhas/2, colunas/2)
    for x in range(linhas):
        for y in range(colunas):
            if calculaDistancia( (x,y), centro) < D0:
                filtro[x,y] = 0
    return filtro
```
<p align="center">
  <img width="999" height="619" src="https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transformada%20de%20Fourier%20e%20filtragem%20no%20dom%C3%ADnio%20da%20frequ%C3%AAncia/t_passa_altas_ideal.png">
</p>

### **Filtro passa-baixas Ideal**
Um filtro passa-baixas tem como finalidade a remoção de ruídos de alta frequência e assim como proporcionar um efeito de embaçamento na imagem. A função de transferência do filtro é ilustrada abaixo.

<p align="center">
  <img width="875" height="246"  src="https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transformada%20de%20Fourier%20e%20filtragem%20no%20dom%C3%ADnio%20da%20frequ%C3%AAncia/passa_baixas_ft2.png?raw=true">
</p>

A equação que define o filtro no domínio em frequência é demonstrada abaixo.

<p align="center">
  <img width="468" height="111" src="https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transformada%20de%20Fourier%20e%20filtragem%20no%20dom%C3%ADnio%20da%20frequ%C3%AAncia/passa_baixas_ideal.png?raw=true">
</p>


O exemplo abaixo ilustra uma função para obtenção de um filtro passa-baixas ideal assim como sua aplicação na filtragem de uma imagem com o OpenCV no Python. 

```python3
def passaBaixasIdeal(D0, img):
    filtro = np.zeros(img[:2])
    linhas, colunas = img[:2]
    centro = (linhas/2, colunas/2)
    for x in range(linhas):
        for y in range(colunas):
            if calculaDistancia( (x,y), centro) < D0:
                filtro[x,y] = 1
    return filtro
```

<p align="center">
  <img width="1001" height="615" src="https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transformada%20de%20Fourier%20e%20filtragem%20no%20dom%C3%ADnio%20da%20frequ%C3%AAncia/t_passa_baixas_ideal.png">
</p>


### **Filtro Butterworth**
Os filtros ideais possuem uma descontinuidade em sua função de transferência. Esta descontinuidade também é denominada de frequência de corte (fc) e representa uma separação nítida entre as frequências filtradas e não filtradas. Os filtros Butterworth, por outro lado, promovem uma suavização em torno da frequência de corte de tal forma que passa a existir uma faixa de transição entre as frequências filtradas e não filtradas. Esta transição diminui a contribuição das componentes de frequência de forma proporcional a sua proximidade em relação a frequência de corte. As funções de transferência dos filtros butterworth passa-altas e passa-baixas são ilustradas abaixo.

<p align="center">
  <img width="896" height="271"  src="https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transformada%20de%20Fourier%20e%20filtragem%20no%20dom%C3%ADnio%20da%20frequ%C3%AAncia/filtro_butterworth_ft2.png?raw=true">
</p>

<p align="center">
  <img width="1094" height="297"  src="https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transformada%20de%20Fourier%20e%20filtragem%20no%20dom%C3%ADnio%20da%20frequ%C3%AAncia/passa_baixa_butterworth_ft.png?raw=true">
</p>

Um fator n denominado de ordem do filtro determina o seu grau de suavização. A equação que define o filtro Butterworth passa-altas no domínio em frequência é demonstrada abaixo.

<p align="center">
  <img width="450" height="92" src="https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transformada%20de%20Fourier%20e%20filtragem%20no%20dom%C3%ADnio%20da%20frequ%C3%AAncia/passa_altas_butterworth.png?raw=true">
</p>


A equação que define o filtro Butterworth passa-baixas no domínio em frequência é demonstrada abaixo.

<p align="center">
  <img width="451" height="108" src="https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transformada%20de%20Fourier%20e%20filtragem%20no%20dom%C3%ADnio%20da%20frequ%C3%AAncia/passa_baixas_butterworth.png?raw=true">
</p>

O exemplo abaixo ilustra as funções para a obtenção dos filtros passa-altas e passa-baixas Butterworth assim como suas aplicações na filtragem de uma imagens com o OpenCV no Python. 

```python3
def passaAltasbutterworth(D0,img,n):
    filtro = np.zeros(img[:2])
    linhas, colunas = img[:2]
    centro = (linhas/2,colunas/2)
    for x in range(linhas):
        for y in range(colunas):
            filtro[x,y] = 1 - 1/(1+pow((calculaDistancia((x,y),centro)/D0),2*n))
    return filtro

def passaBaixasbutterworth(D0,img,n):
    filtro = np.zeros(img[:2])
    linhas, colunas = img[:2]
    centro = (linhas/2,colunas/2)
    for x in range(linhas):
        for y in range(colunas):
            filtro[x,y] = 1/(1+pow((calculaDistancia((x,y),centro)/D0),2*n))
    return filtro

```
<p align="center">
  <img width="1000" height="617" src="https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transformada%20de%20Fourier%20e%20filtragem%20no%20dom%C3%ADnio%20da%20frequ%C3%AAncia/t_passa_altas_butterworth.png">
</p>

<p align="center">
  <img width="1002" height="616" src="https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transformada%20de%20Fourier%20e%20filtragem%20no%20dom%C3%ADnio%20da%20frequ%C3%AAncia/t_passa_baixas_butterworth.png">
</p>


### **Filtro Gaussiano**
Os filtros gaussianos possibilitam uma suavização ainda mais severa em torno da frequência de corte, como consequência possibilitam a produção de imagens com um efeito de embaçamento mais severo. As funções de transferência dos filtros passa-altas e passa-baixas gaussianos são ilustradas abaixo.

<p align="center">
  <img width="794" height="236"  src="https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transformada%20de%20Fourier%20e%20filtragem%20no%20dom%C3%ADnio%20da%20frequ%C3%AAncia/passa_alta_gaussiano_ft.png?raw=true">
</p>

<p align="center">
  <img width="1106" height="283"  src="https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transformada%20de%20Fourier%20e%20filtragem%20no%20dom%C3%ADnio%20da%20frequ%C3%AAncia/passa_baixa_gaussiano_ft.png?raw=true">
</p>


 A equação que define o filtro passa-altas gaussiano no domínio em frequência é demonstrada abaixo.

<p align="center">
  <img width="379" height="57" 
src="https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transformada%20de%20Fourier%20e%20filtragem%20no%20dom%C3%ADnio%20da%20frequ%C3%AAncia/passa_altas_gaussiano.png?raw=true">
</p>

A equação que define o filtro passa-baixas gaussiano no domínio em frequência é demonstrada abaixo.

<p align="center">
  <img width="343" height="70"  src="https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transformada%20de%20Fourier%20e%20filtragem%20no%20dom%C3%ADnio%20da%20frequ%C3%AAncia/passa_baixas_gaussiano.png?raw=true">
</p>

O exemplo abaixo ilustra as funções para a obtenção dos filtros passa-baixas e passa-altas gaussianos assim como suas aplicações na filtragem de uma imagens com o OpenCV no Python.

```python3
def passaAltasGaussiano(D0,img):
    filtro = np.zeros(img[:2])
    linhas, colunas = img[:2]
    centro = (linhas/2,colunas/2)
    for x in range(linhas):
        for y in range(colunas):
            filtro[x,y] = 1 - math.exp(((-calculaDistancia((x,y),centro)**2)/(2*(D0**2))))
    return filtro

def passaBaixasGaussiano(D0,img):
    filtro = np.zeros(img[:2])
    linhas, colunas = img[:2]
    centro = (linhas/2,colunas/2)
    for x in range(linhas):
        for y in range(colunas):
            filtro[x,y] = math.exp(((-calculaDistancia((x,y),centro)**2)/(2*(D0**2))))
    return filtro

```
<p align="center">
  <img width="999" height="614" src="https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transformada%20de%20Fourier%20e%20filtragem%20no%20dom%C3%ADnio%20da%20frequ%C3%AAncia/t_passa_altas_gaussiano.png">
</p>

<p align="center">
  <img width="1002" height="617" src="https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transformada%20de%20Fourier%20e%20filtragem%20no%20dom%C3%ADnio%20da%20frequ%C3%AAncia/t_passa_baixas_gaussiano.png">
</p>

Por fim, segue abaixo todas as implementações realizadas:

```python3
import cv2
import numpy as np # inclusão do pacote que implementa a FFT
from matplotlib import pyplot as plt
import math

def calculaDistancia(p,centro):
    return pow(pow( p[0]-centro[0] , 2) + pow( p[1]-centro[1] , 2),1/2)

def passaAltasIdeal(D0, img):
    filtro = np.ones(img[:2])
    linhas, colunas = img[:2]
    centro = (linhas/2, colunas/2)
    for x in range(linhas):
        for y in range(colunas):
            if calculaDistancia( (x,y), centro) < D0:
                filtro[x,y] = 0
    return filtro

def passaAltasbutterworth(D0,img,n):
    filtro = np.zeros(img[:2])
    linhas, colunas = img[:2]
    centro = (linhas/2,colunas/2)
    for x in range(linhas):
        for y in range(colunas):
            filtro[x,y] = 1 - 1/(1+pow((calculaDistancia((x,y),centro)/D0),2*n))
    return filtro

def passaAltasGaussiano(D0,img):
    filtro = np.zeros(img[:2])
    linhas, colunas = img[:2]
    centro = (linhas/2,colunas/2)
    for x in range(linhas):
        for y in range(colunas):
            filtro[x,y] = 1 - math.exp(((-calculaDistancia((x,y),centro)**2)/(2*(D0**2))))
    return filtro

def passaBaixasIdeal(D0, img):
    filtro = np.zeros(img[:2])
    linhas, colunas = img[:2]
    centro = (linhas/2, colunas/2)
    for x in range(linhas):
        for y in range(colunas):
            if calculaDistancia( (x,y), centro) < D0:
                filtro[x,y] = 1
    return filtro

def passaBaixasbutterworth(D0,img,n):
    filtro = np.zeros(img[:2])
    linhas, colunas = img[:2]
    centro = (linhas/2,colunas/2)
    for x in range(linhas):
        for y in range(colunas):
            filtro[x,y] = 1/(1+pow((calculaDistancia((x,y),centro)/D0),2*n))
    return filtro

def passaBaixasGaussiano(D0,img):
    filtro = np.zeros(img[:2])
    linhas, colunas = img[:2]
    centro = (linhas/2,colunas/2)
    for x in range(linhas):
        for y in range(colunas):
            filtro[x,y] = math.exp(((-calculaDistancia((x,y),centro)**2)/(2*(D0**2))))
    return filtro

def aplicaFiltro(tipo, f_n):
    
    img = cv2.imread('fig_3.tif',0) 
    f = np.fft.fft2(img) # calcula a FFT
    fshift = np.fft.fftshift(f) # efetua um deslocamento para centralizar a imagem
    magnitude_spectrum = 20*np.log(np.abs(fshift)) # Obtém a magnitude do espectro -> amplitude para cada uma das frequência
    
    fig, axs = plt.subplots(len(f_n), 5)

    for line, f_n_i in enumerate(f_n):

        if tipo == 'pbi':
            fig.suptitle('Passa Baixas Ideal')
            filtro = passaBaixasIdeal(f_n_i[0], img.shape)
        if tipo == 'pbb':
            fig.suptitle('Passa Baixas Butterworth')
            filtro = passaBaixasbutterworth(f_n_i[0], img.shape, f_n_i[1])
        if tipo == 'pbg':
            fig.suptitle('Passa Baixas Gaussiano')
            filtro = passaBaixasGaussiano(f_n_i[0], img.shape)

        if tipo == 'pai':
            fig.suptitle('Passa Altas Ideal')
            filtro = passaAltasIdeal(f_n_i[0], img.shape)
        if tipo == 'pab':
            fig.suptitle('Passa Altas Butterworth')
            filtro = passaAltasbutterworth(f_n_i[0], img.shape, f_n_i[1])
        if tipo == 'pag':
            fig.suptitle('Passa Altas Gaussiano')
            filtro = passaAltasGaussiano(f_n_i[0], img.shape)

        f_filtrada = fshift * filtro
        magnitude_spectrum_filtered = 20*np.log(np.abs(f_filtrada)) # Obtém a magnitude do espectro filtrado

        f_ishift = np.fft.ifftshift(f_filtrada) # Cálcula FFT inversa
        img_back = np.fft.ifft2(f_ishift) # desfaz o deslocamento
        img_back = np.abs(img_back)

        axs[line, 0].imshow(img, cmap = 'gray')
        if (line == 0):
            axs[line, 0].set_title('F(x,y)')
        axs[line, 0].set_xticks([]),axs[line, 0].set_yticks([])

        axs[line, 1].imshow(magnitude_spectrum, cmap = 'gray')
        if (line == 0):
            axs[line, 1].set_title('T(u,v)')
        axs[line, 1].set_xticks([]), axs[line, 1].set_yticks([])
        
        axs[line, 2].imshow(filtro, cmap = 'gray')
        if (line == 0):
            axs[line, 2].set_title('H(u,v)')
        axs[line, 2].set_xticks([]),axs[line, 2].set_yticks([])
        if f_n_i[1] > 0:
            axs[line, 2].set_xlabel('fc:' + str(f_n_i[0]) + ' n:' + str(f_n_i[1]))
        else:
            axs[line, 2].set_xlabel('fc:' + str(f_n_i[0]))

        axs[line, 3].imshow(magnitude_spectrum_filtered, cmap = 'gray')
        if (line == 0):
            axs[line, 3].set_title('H(u,v)*T(u,v)')
        axs[line, 3].set_xticks([]),axs[line, 3].set_yticks([])

        axs[line, 4].imshow(img_back, cmap = 'gray')
        if (line == 0):
            axs[line, 4].set_title('G(x,y)')
        axs[line, 4].set_xticks([]),axs[line, 4].set_yticks([])

    plt.show()

# fc: frequencia de corte
# n: ordem do filtro -> suavização
# f_n = [[fc0,n0],[fc1,n1],[fc2,n2],[fc3,n3]]
 
# f_n = [[20,0],[40,0],[60,0]]
# aplicaFiltro('pbi',f_n)

# f_n = [[30,0],[50,0],[80,0]]
# aplicaFiltro('pai',f_n)

# f_n = [[90,30],[90,10],[90,3]]
# aplicaFiltro('pbb',f_n)

#f_n = [[90,30],[90,10],[90,3]]
#aplicaFiltro('pab',f_n)

# f_n = [[20,0],[40,0],[60,0]]
# aplicaFiltro('pbg',f_n)

f_n = [[30,0],[50,0],[80,0]]
aplicaFiltro('pag',f_n)

```
 

***
[Anterior](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Filtragem-espacial) | 
[Próxima](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Imagens-coloridas)