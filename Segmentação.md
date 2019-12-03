Nessa seção será demostrada a técnica para a detecção de bordas de uma imagem juntamente a biblioteca OpenCV.

## Detecção de Bordas

A detecção de bordas foi desenvolvida pelo professor John F. Canny da Universidade da Califórnia, e ele foi pioneiro no desenvolvimento do algoritmo capaz de detectar as bordas em uma imagem. O mesmo foi batizado como o "Algoritmo de Canny". Esta operação satisfaz três critérios básicos, sendo elas:

 - **Baixa taxa de erro:** Todas as bordas deverão ser encontradas e as bordas detectadas devem ser o mais próximo possível das bordas verdadeiras.
 - **Os pontos de borda devem estar bem localizados:** A distância entre um ponto marcado como uma borda pelo detector e o centro da borda verdadeira deve ser mínima.
 - **Resposta de um único ponto de borda:**  O detector deve retomar apenas um ponto para cada ponto de borda verdadeiro.
 
A detecção de bordas de uma imagem utilizando o OpenCV é feita da seguinte forma:

```python3
imagem_2 = cv2.Canny(imagem_1, 100, 200)
```

![](https://github.com/cmdiniz/Tutorial_OpenCV/blob/master/Segmenta%C3%A7%C3%A3o/canny.gif)

## Watershed



***
[Anterior](https://github.com/cmdiniz/Tutorial_OpenCV/wiki/Opera%C3%A7%C3%B5es-morfol%C3%B3gicas)