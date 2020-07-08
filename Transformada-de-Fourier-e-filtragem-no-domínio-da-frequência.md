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
magnitude_spectrum = 20*np.log(np.abs(fshift)) # Obtém a magnitude do espectro -> amplitude para cada uma das frequência

plt.subplot(121),plt.imshow(img, cmap = 'gray')
plt.title('Imagem de Entrada'), plt.xticks([]), plt.yticks([])
plt.subplot(122),plt.imshow(magnitude_spectrum, cmap = 'gray')
plt.title('Espectro de Frequência'), plt.xticks([]), plt.yticks([])
plt.show()
```

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transformada%20de%20Fourier%20e%20filtragem%20no%20dom%C3%ADnio%20da%20frequ%C3%AAncia/espectro_de_imagem.png)

Devido a listra vertical na origem (u = 0) do espectro é possível detectar uma predominância das baixas frequências na imagem de entrada, por outro lado a listra horizontal na origem (v = 0) possui uma amplitude menor e representa a existência de componentes em todas as frequências porém com intensidade reduzida. A existência de componentes em todas as frequências se dá em função da variação abrupta de intensidade na imagem que ocorre nas bordas dos quadrados, este efeito é semelhante ao ocorrido na transformada de Fourrier da função degrau.    

## Filtragem no domínio da frequência
A maior contribuição da transformada de Fourier para o processamento de imagens se dá na facilidade de criação de filtros no domínio da frequência. Devido a característica bidimensional do espectro da imagem os filtros no domínio da frequência são representados através de circunferências centradas na origem do espectro. 

A elaboração de um filtro se dá primeiramente pela obtenção do espectro da imagem T(u,v) = F{f(x,y)}, posteriormente através da análise do espectro é possível verificar quais são as frequências dominantes na imagem, assim como um eventual ruído que precisa ser removido. Após a determinação do filtro H(u,v) o mesmo é multiplicado no domínio da frequência pelo espectro da imagem H(u,v)*T(u,v), por fim é calculada a transformada inversa de Fourrier g(x,y) = F<sup>-1</sup>{H(u,v)*T(u,v)} que representa a imagem filtrada, porém novamente em seu domínio espacial. 

### Filtro passa-altas
Um filtro passa-altas tem como finalidade a remoção das baixas frequências, a consequência da aplicação de um filtro passa-altas é o realce das mudanças abruptas de intensidade nos pixels da imagem. Os filtros passa-altas são comumente utilizados também como detectores de borda.

O exemplo abaixo exemplifica a obtenção do espectro de frequência de uma imagem através do OpenCV no Python. 

```python3
import cv2
import numpy as np # inclusão do pacote que implementa a FFT
from matplotlib import pyplot as plt

img = cv2.imread('fig_2.tif',0) 
f = np.fft.fft2(img) # calcula a FFT
fshift = np.fft.fftshift(f) # efetua um deslocamento para centralizar a imagem
magnitude_spectrum = 20*np.log(np.abs(fshift)) # Obtém a magnitude do espectro -> amplitude para cada uma das frequência

rows, cols = img.shape
crow,ccol = rows/2 , cols/2 # obtém o tamanho da imagem

radius = 100 # determina raio do filtro

# APlica o filtro passa altas
for x in range(-radius,radius):
    for y in range(-radius,radius):
        if (pow(x,2)+pow(y,2) < pow(radius,2)):
            fshift[int(x+crow), int(y+ccol)] = 0

magnitude_spectrum_filtered = 20*np.log(np.abs(fshift)) # Obtém a magnitude do espectro filtrado

f_ishift = np.fft.ifftshift(fshift) # Cálcula FFT inversa
img_back = np.fft.ifft2(f_ishift) # desfaz o deslocamento
img_back = np.abs(img_back)

plt.subplot(141),plt.imshow(img, cmap = 'gray')
plt.title('F(x,y)'), plt.xticks([]), plt.yticks([])

plt.subplot(142),plt.imshow(magnitude_spectrum, cmap = 'gray')
plt.title('T(u,v)'), plt.xticks([]), plt.yticks([])

plt.subplot(143),plt.imshow(magnitude_spectrum_filtered, cmap = 'gray')
plt.title('H(u,v)*T(u,v)'), plt.xticks([]), plt.yticks([])

plt.subplot(144),plt.imshow(img_back, cmap = 'gray')
plt.title('G(x,y)'), plt.xticks([]), plt.yticks([])

plt.show()
```

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transformada%20de%20Fourier%20e%20filtragem%20no%20dom%C3%ADnio%20da%20frequ%C3%AAncia/passa_altas.png)


***
[Anterior](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Filtragem-espacial) | 
[Próxima](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Imagens-coloridas)