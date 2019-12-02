
# Segmentação
Nesta seção será demostrado a técnica para a detecção de bordas de uma imagem utilizando os conceitos vistos em aulas.

## Detecção de Bordas
A detecção de bordas foi desenvolvida pelo professor John F. Canny da Universidade da Califórnia, ele foi pioneiro no desenvolvimento de um algoritmo capaz de detectar as bordas de qualquer imagem, o mesmo foi batizado como o "Algoritmo de Canny". Esta operação satisfaz três critérios básicos, sendo elas:

 - **Baixa taxa de erro:** Todas as bordas deverão ser encontradas e as bordas detectadas devem ser o mais próximo possível das bordas verdadeiras.
 - **Os pontos de borda devem estar bem localizados:** A distância entre um ponto marcado como uma borda pelo detector e o centro da borda verdadeira deve ser mínima.
 - **Resposta de um único ponto de borda:**  O detector deve retomar apenas um ponto para cada ponto de borda verdadeiro.
 
 Para corroborar a ideia apresentada, será demonstrado o algoritmo de Canny, juntamento com o resultado adquirido através da execução do mesmo.

    #Autor: Victor
    import cv2
    from matplotlib import pyplot as plt 
    img= cv2.imread('/home/victor/Documentos/standard_test_images/lena_gray_256.tif') 
    edges= cv2.Canny(img,100,200)
    plt.subplot(121),plt.imshow(img,cmap = 'gray')
    plt.title('Original Image'), plt.xticks([]),plt.yticks([])
    plt.subplot(122),plt.imshow(edges,cmap = 'gray')
    plt.title('Edge Image'), plt.xticks([]),plt.yticks([])
    plt.show()
Após a execução do algoritmo de Canny, iremos obter o contorno da imagem passada como parâmetro de entrada na função cv2.imread().


**COLOCAR O RESULTADO AQUI**