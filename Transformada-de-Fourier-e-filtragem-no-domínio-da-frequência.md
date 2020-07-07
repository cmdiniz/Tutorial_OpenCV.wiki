Nessa seção você aprenderá como utilizar a Transformada de Fourier e a filtragem no domínio da frequência juntamente a biblioteca OpenCV.

## **Transformada de Fourier**
De acordo com a teoria de Fourier, qualquer função periódica f(x) pode ser expressa como a soma de funções senoidais de diferentes frequências com coeficientes adequados. A mesma ideia se aplica a funções bidimensionais f(u,v) as quais podem ser obtidas através da superposição ponderada de funções harmônicas 2D. 

Conforme já comentado, imagens são representadas em seu domínio espacial através de uma função bidimensional f(u,v) que expressa a intensidade da imagem no ponto (u,v). A transformada de Fourier de uma imagem por sua vez produz uma representação da taxa de variação na intensidade da imagem em ambas as direções u e v a qual também é denominada de espectro de frequência da imagem. 

O exemplo abaixo exemplifica a obtenção do espectro de frequência de uma imagem através do OpenCV no Python. 

```python3
import cv2
import numpy as np
from matplotlib import pyplot as plt

img = cv2.imread('fig_1.tif',0)
f = np.fft.fft2(img)
fshift = np.fft.fftshift(f)
magnitude_spectrum = 20*np.log(np.abs(fshift))

plt.subplot(121),plt.imshow(img, cmap = 'gray')
plt.title('Imagem de Entrada'), plt.xticks([]), plt.yticks([])
plt.subplot(122),plt.imshow(magnitude_spectrum, cmap = 'gray')
plt.title('Espectro de Frequência'), plt.xticks([]), plt.yticks([])
plt.show()
```

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transformada%20de%20Fourier%20e%20filtragem%20no%20dom%C3%ADnio%20da%20frequ%C3%AAncia/espectro_de_imagem.png)

Devido a listra vertical na origem (u = 0) do espectro é possível detectar uma predominância das baixas frequências na imagem de entrada, por outro lado a listra horizontal na origem (v = 0) possui uma amplitude menor e representa a existência de componentes em todas as frequências porém com intensidade reduzida. A existência de componentes em todas as frequências se dá em função da variação abrupta de intensidade na imagem que ocorre nas bordas dos quadrados, este efeito é semelhante ao ocorrido na transformada de Fourrier da função degrau unitário.    

## Filtragem no domínio da frequência
Para demonstrar um exemplo de filtragem no domínio da frequência, observaremos um exemplo em que é implementada um filtro de passa baixa ideal. Um filtro de passa baixa ideal tem como objetivo deixar passar as baixas frequências de um sinal, sendo que estas frequências estão dentro de um círculo com 30cm de diâmetro, e "corta fora" todas as frequências fora deste círculo. 

``` 
import cv2
import numpy as np
import matplotlib.pyplot as plt

RADIUS = 30

"""
Cria mascara de circuferencia com raio = 30
"""


def get_mask(img, fshift):
    rows, cols = img.shape
    crow, ccol = rows / 2, cols / 2

    n = len(fshift)
    y, x = np.ogrid[-crow:n - crow, -ccol:n - ccol]
    mask = x * x + y * y <= RADIUS * RADIUS
    return mask


def inverse_transform(masked_img):
    f_ishift = np.fft.ifftshift(masked_img)
    filtered_img = np.fft.ifft2(f_ishift)
    filtered_img = np.abs(filtered_img)
    return filtered_img


def show_results(filtered_img, magnitude_spectrum):
    plt.subplot(121), plt.imshow(filtered_img, cmap='gray')
    plt.title('Imagem de Entrada'), plt.xticks([]), plt.yticks([])
    plt.subplot(122), plt.imshow(magnitude_spectrum, cmap='gray')
    plt.title('Espectro de Magnitude'), plt.xticks([]), plt.yticks([])
    plt.show()


def start(filename):
    img = cv2.imread(filename, 0)

    # CONVERTE PARA DOMINIO DA FREQUENCIA
    f = np.fft.fft2(img)
    fshift = np.fft.fftshift(f)

    # PROCESSAMENTO NO DOMINIO DA FREQUENCIA
    mask = get_mask(img, fshift)
    masked_img = fshift * mask

    # RETORNA AO DOMINIO ESPACIAL
    filtered_img = inverse_transform(masked_img)
    magnitude_spectrum = 100 * np.log(1 + np.abs(masked_img))

    show_results(filtered_img, magnitude_spectrum)


filename = "/home/victor/Documentos/standard_test_images/lena_gray_256.tif"
start(filename)
``` 
A partir do código demonstrado, obtivemos a seguinte saída onde resultou-se na comparação da imagem de entrada com o espectro de magnitude da mesma. 

***INSERIR A IMAGEM RESULTANTE AQUI***

***
[Anterior](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Filtragem-espacial) | 
[Próxima](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Imagens-coloridas)