Transformação Logaritma

```python3
import cv2
import numpy as np

imag_1 = cv2.imread('imag.png', 0)

imag_2 = np.uint8(np.log1p(imag_1))

thresh = 1
imag_3 = cv2.threshold(imag_2, thresh, 255, cv2.THRESH_BINARY)[1]
cv2.imshow('input image', imag_1)
cv2.imshow('log transform', imag_3)
cv2.waitKey(1000000)
cv2.destroyAllWindows()
```
![](https://user-images.githubusercontent.com/7799840/66882570-52d56280-efa1-11e9-827c-2be33819dd1c.png)