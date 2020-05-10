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

A leitura de uma sequência de frames através do OpenCV no Python pode ser realizada tanto através de um **arquivo de vídeo** (mp4, avi, etc) quanto de um **conjunto de imagens**. Assim como na captura, é o construtor utilizado para instanciar o objeto da classe VideoCapture que define a ação pretendida.

### Arquivo de vídeo

Nesta abordagem deve ser passado como parâmetro ao construtor da classe o endereço do arquivo de vídeo. O endereço pode ser tanto relativo (em relação ao diretório do script) quanto absoluto. No exemplo abaixo é utilizado o endereço relativo do arquivo de vídeo codificado no formato **mp4**.

```python
import cv2 
cap = cv2.VideoCapture("../Arquivos/captura_video_exemplo.mp4") # cap -> Objeto do tipo videoCapture | 
``` 
### Conjunto de Imagens

Nesta abordagem deve ser passado como parâmetro ao construtor da classe uma expressão regular que represente todo o conjunto de imagens. No exemplo abaixo pretende-se coletar um conjunto de frames que obedecem a seguinte de nomenclatura: frame_0.png, frame_1.png, ..., frame_10.png.

```python
cap = cv2.VideoCapture("../Arquivos/frames/frame_%01d.png")
``` 
Abaixo segue o diretório:

![diretorio_exemplo](https://github.com/CleberPeter/Tutorial_OpenCV/blob/cleber_branch/Captura_leitura_escrita_de_sequencias_de_frames/Arquivos/exemplo_diretorio.png?raw=true)

### Reprodução

Para que o vídeo seja visualizado corretamente é necessário que se calcule um período de amostragem para a coleta dos frames, que é realizada através do método read(). Este período depende da quantidade de frames por segundo **(fps)** com a qual o vídeo foi codificado e também do tempo total do vídeo. 

Uma escolha inadequada do período impacta em uma reprodução ou muito rápida(período inferior ao adequado) ou muito lenta do vídeo(período superior ao adequado). Em algumas situações um período superior ao adequado é utilizado, nestes casos obtemos o efeito de visualização em **câmera lenta**.

### Exemplo

No exemplo abaixo são coletadas diversas informações sobre o vídeo e a partir destas é calculado o período de amostragem. Para garantir uma periodicidade constante na captura dos frames é utilizado um delay na execução do script, através da função **waitKey**. Também é adicionado a cada frame o seu número e a quantidade de frames por segundo do vídeo.

```python
import cv2 # importa OpenCV
import time # importa a classe tempo

### inicializacoes ###
contadorFrames = 0 # inicializa o contador de frames
fonte = cv2.FONT_HERSHEY_SIMPLEX # configura a fonte do texto
escalaDaFonte = 0.8 # configura o tamanho da fonte do texto
cor = (0, 0, 255) # cor no formato BGR
espessuraTexto = 1 # configura a espessurada da fonte do texto
######################

cap = cv2.VideoCapture("../Arquivos/captura_video_exemplo.mp4") # cria objeto da classe VideoCapture | seleciona endereço do vídeo

largura = int(cap.get(cv2.CAP_PROP_FRAME_WIDTH))  # extrai a largura dos frames vídeo
altura = int(cap.get(cv2.CAP_PROP_FRAME_HEIGHT)) # extrai a altura dos frames vídeo
framesPorSegundo = cap.get(cv2.CAP_PROP_FPS) # extrai a quantidade de frames que deve ser visualizada em 1s
quantidadeFrames = int(cap.get(cv2.CAP_PROP_FRAME_COUNT)) # extrai a quantidade de frames do vídeo
tempoVideo = quantidadeFrames/framesPorSegundo # calcula o tempo do vídeo
tempoEntreFramesMs = int(1000*tempoVideo/quantidadeFrames) # calcula o período de visualização em milisegundos dos frames 

tempoInicial = time.time() # salva relógio inicial

while((time.time()-tempoInicial) < tempoVideo): # tempo do vídeo atingido?

    ret, frame = cap.read() # captura o frame
        
    if (ret): 
        # print('Frame capturado com sucesso.')
        
        org = (int(largura*0.7), int(altura*0.2)) # atribui a posição do texto
        texto = 'frame: ' + str(contadorFrames) # atribui o texto com o número do frame
        image = cv2.putText(frame, texto, org, fonte, escalaDaFonte, cor, espessuraTexto, cv2.LINE_AA) # escreve o texto

        org = (int(largura*0.7), int(altura*0.2)+30) # atribui a posição do texto
        texto = 'fps: ' + str(framesPorSegundo) # atribui o texto com a quantidade de frames por segundo
        image = cv2.putText(frame, texto, org, fonte, escalaDaFonte, cor, espessuraTexto, cv2.LINE_AA) 

        cv2.imshow('leitura_video_exemplo',image) # mostra o frame

        contadorFrames+=1 # incrementa o contador de frames

    else:
        print('Erro ao capturar o frame.')
        break

    if cv2.waitKey(tempoEntreFramesMs) & 0xFF == ord('q'): # aguarda a tecla 'q' 
        break

cap.release() # libera a câmera
cv2.destroyAllWindows() # fecha todas as janelas
``` 
Abaixo é possível verificar o resultado do script:

![Resultado_leitura_imagem_exemplo](https://github.com/CleberPeter/Tutorial_OpenCV/blob/cleber_branch/Captura_leitura_escrita_de_sequencias_de_frames/Arquivos/leitura_video_exemplo.gif?raw=true)

## Escrita

Nesta seção abordaremos como criar um arquivo de vídeo através da biblioteca OpenCV no Python. Primeiramente é necessário que se crie um objeto da classe **VideoWriter**. O construtor dessa classe exige que seja fornecido:

* Nome do arquivo;
* Codificação que será utilizada para o vídeo;
* Quantidade de frames por segundo (fps);
* Resolução dos frames (largura x altura);

```python
out = cv2.VideoWriter('nome_arquivo.formato', codec_fourcc, fps, (largura,altura))
``` 

A especificação da codificação utilizada deve ser efetuada através do código **FourCC**, um código padrão de 4 bytes que indica a codificação do vídeo. A lista de todos as codificações suportados por este padrão pode ser obtida em [FourCC_Codecs](http://www.fourcc.org/codecs.php). No exemplo abaixo é utilizada a codificação XVID, com 20 fps e resolução de 640x480 no formato avi.

```python
out = cv2.VideoWriter('output.avi', cv2.VideoWriter_fourcc(*'XVID'), 20.0, (640,480))
``` 

### Exemplo
No exemplo abaixo é produzido um vídeo com 10 frames por segundo a partir de um conjunto de imagens amostradas a 2 frames por segundo, como resultado obtemos um vídeo "acelerado", afinal o tempo total do vídeo é diminuído 5x.

```python
import cv2 # importa OpenCV
import time # importa a classe tempo

### inicializacoes ###
contadorFrames = 0 # inicializa o contador de frames
framesPorSegundo = 10 # atribui a quantidade de frames que deve ser visualizada em 1s

fonte = cv2.FONT_HERSHEY_SIMPLEX # configura a fonte do texto
escalaDaFonte = 0.8 # configura o tamanho da fonte do texto
cor = (255, 0, 0) # cor no formato BGR
espessuraTexto = 1 # configura a espessurada da fonte do texto
######################

cap = cv2.VideoCapture("../Arquivos/frames/frame_%01d.png") # cria objeto da classe VideoCapture | seleciona endereço do conjunto de imagens

largura = int(cap.get(cv2.CAP_PROP_FRAME_WIDTH))  # extrai a largura dos frames 
altura = int(cap.get(cv2.CAP_PROP_FRAME_HEIGHT)) # extrai a altura dos frames 

fourcc = cv2.VideoWriter_fourcc(*'XVID') # atribiu código fourcc do codec de vídeo
out = cv2.VideoWriter('../Arquivos/escrita_video_exemplo.avi',fourcc, framesPorSegundo, (largura,altura)) # cria objeto da classe VideoWriter

tempoInicial = time.time() # atribui momento inicial

while(True): # laço infinito

    ret, frame = cap.read() # captura o frame
        
    if (ret): 
        # print('Frame capturado com sucesso.')
        
        org = (int(largura*0.7), int(altura*0.2)) # atribui a posição do texto
        texto = 'frame: ' + str(contadorFrames) # atribui o texto com o número do frame
        image = cv2.putText(frame, texto, org, fonte, escalaDaFonte, cor, espessuraTexto, cv2.LINE_AA) # escreve o texto

        org = (int(largura*0.7), int(altura*0.2)+30) # atribui a posição do texto
        texto = 'tempo: ' + str(round(time.time()-tempoInicial,2)) + 's' # atribui o texto com a quantidade de frames por segundo
        image = cv2.putText(frame, texto, org, fonte, escalaDaFonte, cor, espessuraTexto, cv2.LINE_AA) 
        
        out.write(image) # escreve frame no vídeo

        cv2.imshow('escrita_video_exemplo',image) # mostra o frame

        contadorFrames+=1 # incrementa o contador de frames

    else:
        print('Erro ao capturar o frame.')
        break

    if cv2.waitKey(100) & 0xFF == ord('q'): # aguarda a tecla 'q' 
        break

cap.release() # libera a câmera
out.release() # libera o arquivo de vídeo
cv2.destroyAllWindows() # fecha todas as janelas
``` 
Abaixo pode ser verificado o resultado do script:

![Exemplo de escrita de vídeo](https://github.com/CleberPeter/Tutorial_OpenCV/blob/cleber_branch/Captura_leitura_escrita_de_sequencias_de_frames/Arquivos/escrita_video_exemplo.gif?raw=true)

## Outras funções

Nessa seção serão detalhados outros métodos pertinentes da classe **videoCapture**. 

### Release

Após a conclusão do processo de manipulação da câmera é SEMPRE necessário executar o método **release()**. Este método tem a finalidade de avisar ao sistema operacional que a câmera está liberada para que outro processo possa utilizá-la.

A execução do **release()** também é necessária para a classe **VideoWriter**, neste caso indica ao sistema operacional que o arquivo de vídeo foi escrito e está disponível para execução.

```python
cap.release()
``` 

### Get e Set

Os métodos Get e Set da classe **videoCapture** permitem extrair e atribuir características aos vídeos. Para indicar qual parâmetro será manipulado é necessário que se indique o index do parâmetro. Estes indexes são definidos através de uma extensa lista de macros, disponível em: [Lista de Macros Vídeo - OpenCV](https://docs.opencv.org/3.4/d4/d15/group__videoio__flags__base.html#gaeb8dd9c89c10a5c63c139bf7c4f5704d)

Dentre as macros existentes as de uso mais recorrente são:
* cv2.CAP_PROP_FRAME_WIDTH - largura em pixels do frame
* cv2.CAP_PROP_FRAME_HEIGHT - altura em pixels do frame
* cv2.CAP_PROP_FPS - quantidade de frames por segundo do vídeo
* cv2.CAP_PROP_FRAME_COUNT - quantidade de frames do vídeo

O exemplo abaixo efetua a obtenção da largura em pixels do frame:

```python
largura = int(cap.get(cv2.CAP_PROP_FRAME_WIDTH))  # extrai a largura dos frames vídeo
``` 
