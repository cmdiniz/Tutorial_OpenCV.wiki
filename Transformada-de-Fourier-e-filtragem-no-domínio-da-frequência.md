Nessa seção você aprenderá como utilizar a Transformada de Fourier e a filtragem no domínio da frequência juntamente a biblioteca OpenCV.

## **Transformada de Fourier**
De acordo com a teoria de Fourier, as imagens podem ser expressadas como uma soma de uma série de senoides. No caso das imagens, são variações senoidais na relação de brilho na imagem. Para isto demonstraremos a seguir um exemplo extremamente didático da aplicação da transformada de Fourier em uma imagem. Onde a aplicação da transformada de Fourier, resulta em um espectro da imagem de entrada.  

```python3
dft = cv2.dft(np.float32(imagem_1), flags=cv2.DFT_COMPLEX_OUTPUT)
dft_shift = np.fft.fftshift(dft)

imagem_2 = 20 * np.log(cv2.magnitude(dft_shift[:, :, 0], dft_shift[:, :, 1]))
```

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Transformada%20de%20Fourier%20e%20filtragem%20no%20dom%C3%ADnio%20da%20frequ%C3%AAncia/fourier.gif)

## Filtragem no domínio da frequência
Para demonstrar um exemplo de filtragem no domínio da frequência, observaremos um exemplo em que é implementada um filtro de passa baixa ideal. Um filtro de passa baixa ideal tem como objetivo deixar passar as baixas frequências de um sinal, sendo que estas frequências estão dentro de um círculo com 30cm de diâmetro, e "corta fora" todas as frequências fora deste círculo. 

***
[Anterior](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Filtragem-espacial) | 
[Próxima](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Imagens-coloridas)