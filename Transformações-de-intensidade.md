# Transformações de intensidade

### Limiarização
`cv2.thresholding (x, 127, 255, estilos de limiar)`
#### Estilos de limiar
- cv2.thresh_binary
- cv2.thresh_binary_inv
- cv2.thresh_trunc
- cv2.thresh_tozero
- cv2.thresh_tozero_inv

### Transformação logarítmica
```
Id = cv2.normalize(imagem_1.astype('double'), None, 0.0, 1.0, cv2.NORM_MINMAX)
Output1 = 2*(cv2.log(1+Id))
```

### Transformação exponencial
```
Id = cv2.normalize(x.astype('double'), None, 0.0, 1.0, cv2.NORM_MINMAX)
Output1 = 4*(((1+0.4)*(cv2.exp(Id))) - 1)
```


