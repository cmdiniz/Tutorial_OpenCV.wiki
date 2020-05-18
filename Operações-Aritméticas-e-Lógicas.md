Nessa seção você verá como fazer operações aritméticas e lógicas utilizando a biblioteca OpenCV, fazendo uso de funções como adição, subtração, multiplicação, divisão e operações lógicas.

# Operações Aritméticas

A partir daqui, espera-se que você tenha armazenado os dados das suas imagens em variáveis, conforme explicado no tópico anterior.

Vamos relembrar:
```python3
imagem1 = cv2.imread ('outono.png')
cv2.imshow('Imagem Outono', imagem1)
cv2.waitKey(0)
cv2.destroyAllWindows()
```
![Imagem Outono](https://raw.githubusercontent.com/cmdiniz/Tutorial_OpenCV/f81dc5cd9e4c48c29a3b21b7783c8cfca29f6e20/outono.png)

Após, repetir a mesma linguagem de programação para a imagem 2. Procure colocar nomes nas imagens de fácil escrita e sem acentos gráficos.
```python3
imagem2 = cv2.imread ('rosto.png')
cv2.imshow('Imagem Rosto', imagem2)
cv2.waitKey(0)
cv2.destroyAllWindows()
```

### Adição
A adição entre duas imagens utilizando o OpenCV é feita da seguinte forma:

`cv2.add(imagem_1, imagem_2)`

Foi utilizado o código abaixo. Lembre que as imagens devem possuir mesma configuração e tamanho.
```python3
imagem1_add_imagem1 = cv2.add (imagem1, imagem1)
cv2.imwrite('imagem1_add_imagem1.png', imagem1_add_imagem1)
cv2.imshow('imagem1 adiciona imagem1', imagem1_add_imagem1)
cv2.waitKey(0)
```
![Imagem Outono](https://raw.githubusercontent.com/cmdiniz/Tutorial_OpenCV/f81dc5cd9e4c48c29a3b21b7783c8cfca29f6e20/imagem1_add_imagem1.png)

No exemplo acima foi adicionada a mesma imagem e é possivel, facilmente, identificar mudanças na imagem original.

Logo abaixo temos uma animação que demonstra a soma de imagens diferentes.
![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Opera%C3%A7%C3%B5es%20aritm%C3%A9ticas%20e%20l%C3%B3gicas/add.gif)

### Mistura de Imagens
Também é adição de imagens, mas pesos diferentes são dados às imagens para dar uma sensação de mistura ou transparência. O código é demonstrado a seguir.
```python3
dst = cv2.addWeighted (imagem1,0.7, imagem1,0.3,0)
cv2.imshow ( 'dst' , dst)
cv2.waitKey (0)
cv2.destroyAllWindows ()
```
Percebe-se que são dados pesos diferentes para cada imagem, no caso 0.7 e 0.3, respectivamente.

### Subtração
A subtração entre duas imagens utilizando o OpenCV é feita da seguinte forma:

`cv2.subtract(imagem_1, imagem_2)`

Foi utilizado o código abaixo. Lembre que as imagens devem possuir mesma configuração e tamanho.
```python3
imagem1_sub_imagem1 = cv2.subtract (imagem1, imagem1)
cv2.imwrite('imagem1_sub_imagem1.png', imagem1_sub_imagem1)
cv2.imshow('imagem1 subtrai imagem1', imagem1_sub_imagem1)
cv2.waitKey(0)
cv2.destroyAllWindows()
```
Ao realizarmos a subtração de uma imagem igual a outra, como no código acima, o resultado será de uma imagem de fundo preto.

Logo abaixo temos uma animação que demonstra a subtração de imagens diferentes.
![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Opera%C3%A7%C3%B5es%20aritm%C3%A9ticas%20e%20l%C3%B3gicas/subtract.gif)

### Multiplicação
A multiplicação entre duas imagens utilizando o OpenCV é feita da seguinte forma:

`cv2.multiply(imagem_1, imagem_2)`

Foi utilizado o código abaixo. Lembre que as imagens devem possuir mesma configuração e tamanho.
```python3
imagem1_mult_imagem1 = cv2.multiply (imagem1, imagem1)
cv2.imwrite('imagem1_mult_imagem1.png', imagem1_mult_imagem1)
cv2.imshow('imagem1 multiplica imagem1', imagem1_mult_imagem1)
cv2.waitKey(0)
cv2.destroyAllWindows()
```
Ao realizarmos a multiplicação de uma imagem igual a outra, como no código acima, o resultado será de uma imagem de fundo branco.

Logo abaixo temos uma animação que demonstra a multiplicação de imagens diferentes.
![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Opera%C3%A7%C3%B5es%20aritm%C3%A9ticas%20e%20l%C3%B3gicas/multiply.gif)

### Divisão
A divisão entre duas imagens utilizando o OpenCV é feita da seguinte forma:

`cv2.divide(imagem_1, imagem_2)`

Foi utilizado o código abaixo. Lembre que as imagens devem possuir mesma configuração e tamanho.
```python3
imagem1_divis_imagem1 = cv2.divide (imagem1, imagem1)
cv2.imwrite('imagem1_divide_imagem1.png', imagem1_divis_imagem1)
cv2.imshow('imagem1 divide imagem1', imagem1_divis_imagem1)
cv2.waitKey(0)
cv2.destroyAllWindows()
```
Ao realizarmos a divisão de uma imagem por outra igual, como no código acima, o resultado será de uma imagem de fundo preto.

Logo abaixo temos uma animação que demonstra a divisão de imagens diferentes.
![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Opera%C3%A7%C3%B5es%20aritm%C3%A9ticas%20e%20l%C3%B3gicas/divide.gif)

### Adição ponderada
A adição ponderada utilizando o OpenCV é feita da seguinte forma:

`dst = cv2.addWeighted(src1, alpha, src2, beta, gamma[, dst[, dtype]])`

Nela, é possível definir alguns parâmetros:

`dst = src1 * alpha + src2 * beta + gamma`

Como mostra o código acima, os parâmetros são, respectivamente:

* **src1** - _primeira matriz de entrada._

* **alpha** - _peso dos primeiros elementos da matriz._

* **src2** - _segunda matriz de entrada do mesmo tamanho e número de canal que src1._

* **beta** - _peso dos segundos elementos da matriz._

* **gama** - _escalar adicionado a cada soma._

* **dtype** - _profundidade opcional da matriz de saída; quando as duas matrizes de entrada têm a mesma profundidade, o dtype pode ser definido como -1, o que será equivalente a src1.depth ()._

Para demonstrar seu uso foi utilizado o código abaixo:
```python3
imagem1_addWeighted_imagem1 = cv2.addWeighted (imagem1, 0.2, imagem1, 0.4, 128)
cv2.imwrite('imagem1_addWeighted_imagem1.png', imagem1_addWeighted_imagem1)
cv2.imshow('imagem1 addWeighted imagem1', imagem1_addWeighted_imagem1)
cv2.waitKey(0)
cv2.destroyAllWindows()
```
A seguir temos uma animação que demonstra a adição ponderada de imagens diferentes.
![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Opera%C3%A7%C3%B5es%20aritm%C3%A9ticas%20e%20l%C3%B3gicas/add_weighted.gif)

# Operações Lógicas

As operações lógicas funcionam de forma semelhante as portas lógicas estudadas no decorrer do curso. Isso inclui as operações AND, OR, NOT e XOR.

### AND
A função AND utilizando o OpenCV é feita da seguinte forma:

`cv2.bitwise_and(imagem_1, imagem_2)`

Para demonstrar seu uso foi utilizado o código abaixo:
```python3
imagem1_and_imagem1 = cv2.bitwise_and (imagem1, imagem1)
cv2.imwrite('imagem1_and_imagem1.png', imagem1_and_imagem1)
cv2.imshow('imagem1 and imagem1', imagem1_and_imagem1)
cv2.waitKey(0)
cv2.destroyAllWindows()
```
A seguir temos uma animação que demonstra a operação lógica AND de imagens diferentes.
![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Opera%C3%A7%C3%B5es%20aritm%C3%A9ticas%20e%20l%C3%B3gicas/and.gif)

### OR (União)
A função OR utilizando o OpenCV é feita da seguinte forma:

`cv2.bitwise_or(imagem_1, imagem_2)`

Para demonstrar seu uso foi utilizado o código abaixo:
```python3
imagem1_or_imagem1 = cv2.bitwise_or (imagem1, imagem1)
cv2.imwrite('imagem1_or_imagem1.png', imagem1_or_imagem1)
cv2.imshow('imagem1 or imagem1', imagem1_or_imagem1)
cv2.waitKey(0)
cv2.destroyAllWindows()
```
A seguir temos uma animação que demonstra a operação lógica OR de imagens diferentes.
![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Opera%C3%A7%C3%B5es%20aritm%C3%A9ticas%20e%20l%C3%B3gicas/or.gif)

### XOR
A função XOR utilizando o OpenCV é feita da seguinte forma:

`cv2.bitwise_xor(imagem_1, imagem_2)`

Para demonstrar seu uso foi utilizado o código abaixo:
```python3
imagem1_xor_imagem1 = cv2.bitwise_xor (imagem1, imagem1)
cv2.imwrite('imagem1_xor_imagem1.png', imagem1_xor_imagem1)
cv2.imshow('imagem1 xor imagem1', imagem1_xor_imagem1)
cv2.waitKey(0)
cv2.destroyAllWindows()
```
A seguir temos uma animação que demonstra a operação lógica XOR de imagens diferentes.
![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Opera%C3%A7%C3%B5es%20aritm%C3%A9ticas%20e%20l%C3%B3gicas/xor.gif)

### NOT
A função NOT utilizando o OpenCV é feita da seguinte forma:

`cv2.bitwise_not(imagem_1)`

Para demonstrar seu uso foi utilizado o código abaixo:
```python3
imagem1_not_imagem1 = cv2.bitwise_not (imagem1, imagem1)
cv2.imwrite('imagem1_not_imagem1.png', imagem1_not_imagem1)
cv2.imshow('imagem1 not imagem1', imagem1_not_imagem1)
cv2.waitKey(0)
cv2.destroyAllWindows()
```
A seguir temos uma animação que demonstra a operação lógica NOT de uma mesma imagem.
![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Opera%C3%A7%C3%B5es%20aritm%C3%A9ticas%20e%20l%C3%B3gicas/not.gif)

***
[Anterior](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Iniciando-no-OpenCV) | 
[Próxima](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Transforma%C3%A7%C3%B5es-de-intensidade)