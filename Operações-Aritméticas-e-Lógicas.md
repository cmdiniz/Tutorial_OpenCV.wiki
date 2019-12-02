### Adição
`cv2.add(imagem_1, imagem_2)`

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Opera%C3%A7%C3%B5es%20aritm%C3%A9ticas%20e%20l%C3%B3gicas/add.gif)

### Subtração
`cv2.subtract(imagem_1, imagem_2)`

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Opera%C3%A7%C3%B5es%20aritm%C3%A9ticas%20e%20l%C3%B3gicas/subtract.gif)

### Multiplicação
`cv2.multiply(imagem_1, imagem_2)`

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Opera%C3%A7%C3%B5es%20aritm%C3%A9ticas%20e%20l%C3%B3gicas/multiply.gif)

### Divisão
`cv2.divide(imagem_1, imagem_2)`

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Opera%C3%A7%C3%B5es%20aritm%C3%A9ticas%20e%20l%C3%B3gicas/divide.gif)

### Adição ponderada

Esse método é formado da seguinte forma:

`dst = cv2.addWeighted(src1, alpha, src2, beta, gamma[, dst[, dtype]])`

Ele é calculado de acordo com os parâmetros.

`dst = src1 * alpha + src2 * beta + gamma`

**Paremêtros**

**src1** - _primeira matriz de entrada._

**alpha** - _peso dos primeiros elementos da matriz._

**src2** - _segunda matriz de entrada do mesmo tamanho e número de canal que src1._

**beta** - _peso dos segundos elementos da matriz._

**gama** - _escalar adicionado a cada soma._

**dtype** - _profundidade opcional da matriz de saída; quando as duas matrizes de entrada têm a mesma profundidade, o dtype pode ser definido como -1, o que será equivalente a src1.depth ()._

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Opera%C3%A7%C3%B5es%20aritm%C3%A9ticas%20e%20l%C3%B3gicas/add_weighted.gif)

### AND
`cv2.bitwise_and(imagem_1, imagem_2)`

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Opera%C3%A7%C3%B5es%20aritm%C3%A9ticas%20e%20l%C3%B3gicas/and.gif)

### OR (União)
`cv2.bitwise_or(imagem_1, imagem_2)`

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Opera%C3%A7%C3%B5es%20aritm%C3%A9ticas%20e%20l%C3%B3gicas/or.gif)

### XOR
`cv2.bitwise_xor(imagem_1, imagem_2)`

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Opera%C3%A7%C3%B5es%20aritm%C3%A9ticas%20e%20l%C3%B3gicas/xor.gif)

### NOT
`cv2.bitwise_not(imagem_1)`

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Opera%C3%A7%C3%B5es%20aritm%C3%A9ticas%20e%20l%C3%B3gicas/not.gif)

***
[Anterior](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Iniciando-no-OpenCV) | 
[Próxima](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Transforma%C3%A7%C3%B5es-de-intensidade)