Nessa seção abordaremos os principais métodos para **captura**, **leitura** e **escrita** de sequências de frames através da biblioteca OpenCV no Python.

Ressaltasse que para todos os métodos utilizados neste documento é necessário previamente que se instancie um objeto da classe **VideoCapture**. O método construtor utilizado para instanciar este objeto é o que irá definir qual das ações (captura,leitura,escrita) se pretende executar.

## Captura

Para realizar a captura de uma sequência de frames através da biblioteca OpenCV no Python primeiramente é necessário definir qual é a câmera que será utilizada para a coleta dos frames. Esta câmera pode estar **localmente conectada** (webcam, câmera Raspberry Pi) ou **remotamente conectada** através de uma conexão IP (câmera de segurança).

### Câmera Local

Nesta abordagem é necessário passar como parâmetro ao construtor da classe o **index que representa a câmera**. A primeira câmera é representada pelo index 0, a segunda pelo index 1 e assim por diante. Uma alternativa é passar como parâmetro o index -1 indicando a seleção da câmera padrão, definida pelo sistema operacional.

```python
import cv2 
cap = cv2.VideoCapture(0) # cap -> Objeto do tipo videoCapture | Selecionada a 1º câmera
``` 
### Câmera Remota

Nesta abordagem é necessário passar como parâmetro o endereço da câmera que se pretende acessar, cujo formato é detalhado abaixo:

`protocolo://usuario:senha@endereco_ip:porta/canal`
 
Os protocolos mais utilizados por câmeras IP para streaming de vídeo são o HTTP e o RSTP. Os campos de usuário e senha servem para autenticação e não são obrigatórios. O campo canal, representa os parâmetros de configuração (resolução, formato do frame) que devem ser passados para a câmera, tais parâmetros variam de câmera para câmera e também não são obrigatórios.

```python
import cv2
cap = cv2.VideoCapture('rtsp://admin:admin@192.168.0.8:554/11') # Endereço da câmera remota
``` 
### Captura do frame
Após a criação do objeto **cap**, de tipo videoCapture, é possível realizar a captura dos frames através do método **read()**. Este método retorna, além do frame capturado, um flag indicando se a captura foi efetuada com sucesso.

```python
ret, frame = cap.read() # obtem frame e flag
if (ret): 
    print('Frame capturado com sucesso.')
else:
    print('Erro ao capturar o frame.')
``` 

### Exemplo

O script abaixo representa um exemplo mínimo para a captura de sequências contínuas de frames com o OpenCV no Python. Neste, cada um dos frames coletados é convertido no padrão escala de cinza e posteriormente pode ser visualizado.

```python
import cv2 # importa OpenCV

cap = cv2.VideoCapture(-1) # cria objeto da classe VideoCapture

while(True): # laço infinito 

    ret, frame = cap.read() # captura o frame
        
    if (ret): 
        print('Frame capturado com sucesso.')
        gray = cv2.cvtColor(frame, cv2.COLOR_BGR2GRAY) # converte o frame para a escala de cinza
        cv2.imshow('captura_video_exemplo',gray) # mostra o frame

    else:
        print('Erro ao capturar o frame.')
        break

    if cv2.waitKey(1) & 0xFF == ord('q'): # aguarda a tecla 'q' 
        break

    
cap.release() # libera a câmera
cv2.destroyAllWindows() # fecha todas as janelas
``` 

Abaixo pode ser verificado o resultado do script:

![capture_video_exemplo](https://github.com/CleberPeter/Tutorial_OpenCV/blob/cleber_branch/Captura_leitura_escrita_de_sequencias_de_frames/Arquivos/captura_video_exemplo.gif?raw=true)

Um exemplo com mais recursos pode ser encontrado em: [capture_video_exemplo_completo](https://github.com/CleberPeter/Tutorial_OpenCV/blob/cleber_branch/Captura_leitura_escrita_de_sequencias_de_frames/Captura/captura_video_exemplo.py). Neste, os frames capturados são salvos com um período de amostragem definido pelo usuário. Também é facultado ao usuário definir o diretório em que estes frames serão salvos.

## Leitura



## Outras funções

Nessa seção serão detalhados outros métodos pertinentes do objeto videoCapture. 

### Release

Após a conclusão do processo de manipulação da câmera é SEMPRE necessário executar o método **release()**. Este método tem a finalidade de avisar ao sistema operacional que a câmera está liberada para que outro processo possa utilizá-la.

```python
cap.release()
``` 