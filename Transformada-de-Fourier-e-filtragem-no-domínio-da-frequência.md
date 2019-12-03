Nessa seção você aprenderá como utilizar a Transformada de Fourier e a filtragem no domínio da frequência juntamente a biblioteca OpenCV.

## **Transformada de Fourier**

```python3
dft = cv2.dft(np.float32(imagem_1), flags=cv2.DFT_COMPLEX_OUTPUT)
dft_shift = np.fft.fftshift(dft)

imagem_2 = 20 * np.log(cv2.magnitude(dft_shift[:, :, 0], dft_shift[:, :, 1]))
```

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transformada%20de%20Fourier%20e%20filtragem%20no%20dom%C3%ADnio%20da%20frequ%C3%AAncia/fourier.gif)

## Filtragem no domínio da frequência
Completar

***
[Anterior](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Filtragem-espacial) | 
[Próxima](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Imagens-coloridas)