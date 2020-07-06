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

#### 2. Algoritmo cv.INPAINT_NS ####