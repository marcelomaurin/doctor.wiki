## Modulo de transporte
O módulo de transporte  permite o controle de diversas funções através de comandos enviados pela console. Abaixo está a lista completa de comandos disponíveis, suas descrições e exemplos de uso.

## Aplicação e Uso

A principal aplicação deste sistema é em ambientes onde a automação de tarefas repetitivas, precisas e controladas é necessária. Exemplos incluem laboratórios de pesquisa, sistemas de controle de qualidade, e automação industrial. A aplicação permite aos usuários:

1. **Controlar Precisamente Motores de Passo:**
   - O sistema permite a movimentação precisa de componentes através de motores de passo, essencial em processos que requerem posicionamento exato, como calibração de equipamentos ou manipulação de amostras.

2. **Gerenciar Dispositivos Externos como Relés:**
   - Relés podem ser usados para ligar e desligar equipamentos externos, como motores ou sistemas de iluminação, permitindo automação em processos industriais ou laboratoriais.

3. **Monitorar e Registrar Condições Ambientais:**
   - Sensores de temperatura e umidade (como o DHT22) fornecem dados ambientais em tempo real, que podem ser monitorados e usados para tomar decisões automatizadas ou manuais, como ajustar o ambiente de trabalho.

4. **Interagir com o Sistema via Display Nextion:**
   - O display Nextion oferece uma interface gráfica para o usuário, permitindo a visualização de dados e a interação com o sistema de forma intuitiva.

5. **Imprimir Relatórios e Etiquetas:**
   - A integração com uma impressora térmica facilita a impressão de etiquetas, códigos de barras, e relatórios, o que é útil em ambientes onde a rastreabilidade e documentação são essenciais.

6. **Armazenar Informações em Mídia de armazenamento e EEPRON
   - A integração permite Ler e gravar em diferentes tipos de mídias.

7. **Movimentar Esteira
   - Movimentação e Calibração da esteira.

8. **Movimentar Braço robótico (Servos motores)
   - Criar, Modificar e Rodar scripts de movimentação de servos motores.
   - Posicionar Servos individualmente.


## Facilidades Oferecidas

1. **Controle Centralizado via Console:**
   - A aplicação pode ser controlada inteiramente via comandos enviados por uma interface de console, permitindo que o usuário configure, opere e monitore o sistema sem necessidade de interfaces complexas.

2. **Configuração Flexível:**
   - O sistema permite a fácil configuração de dispositivos e operações, suportando scripts armazenados em um cartão SD, o que facilita a personalização e automatização de processos específicos.

3. **Monitoramento em Tempo Real:**
   - Com o uso de sensores e a capacidade de visualizar dados em tempo real, o sistema oferece monitoramento contínuo das condições e operações, aumentando a eficiência e a segurança do ambiente de trabalho.

4. **Automação Simples e Eficiente:**
   - Com funcionalidades como controle de relés, motores de passo e impressão automática, o sistema pode automatizar uma ampla gama de tarefas repetitivas, reduzindo o erro humano e melhorando a produtividade.

5. **Feedback Imediato e Audível:**
   - A inclusão de um speaker para emitir alertas sonoros oferece feedback instantâneo para o usuário, útil em ambientes onde o monitoramento visual contínuo não é prático.

## Relação de Hardwares para o módulo
- Arduino Mega
- Arduino Shield Mega
- Kit braço robótico MARK2
- Impressora Térmica OEM TTL
- Controlador de motor de passo
- Buzzer
- Tela Touch Screen Nextion 3.7 polegadas Serial
- 2 Fim de curso
- 4 micro servos motores
- Diversas peças para construção de CNC
- Fontes 12V e 5V
- Impressora 3D para impressão de peças plásticas em ABS e PLA



## Comandos Básicos

### BEGIN
- **Descrição:** Reinicia o sistema, executando a função `Reset()` para definir todos os parâmetros e variáveis ao estado inicial.
- **Exemplo:** `BEGIN`

### END
- **Descrição:** Executa o comando `Reset()`, retornando todos os parâmetros e variáveis ao estado inicial. Similar ao comando `BEGIN`.
- **Exemplo:** `END`

### RESET
- **Descrição:** Restaura as variáveis do sistema para seus valores padrão, como posições dos motores e variáveis de controle.
- **Exemplo:** `RESET`

### ESC
- **Descrição:** Desativa o aviso sonoro (beep) ao definir a flag `flgBeep` como `false`.
- **Exemplo:** `ESC`

### MAN
- **Descrição:** Exibe um manual básico dos comandos disponíveis no sistema.
- **Exemplo:** `MAN`

## Comandos de SOM
Gestão de Som do Buzzer

### BEEP
- **Descrição:** Ativa um aviso sonoro (beep). Define a flag `flgBeep` como `true`.
- **Exemplo:** `BEEP`

### SOUND
- **Descrição:** Toca uma sequência de sons (`a`, `b`, `c`) através do speaker conectado ao Arduino.
- **Exemplo:** `SOUND`

## Comandos de Arquivo
Armazena ou Le arquivos no SD

### LSTDIR
- **Descrição:** Lista todos os arquivos presentes no cartão SD.
- **Exemplo:** `LSTDIR`

### LOAD=[nome_do_arquivo]
- **Descrição:** Carrega um arquivo do cartão SD para o sistema. O nome do arquivo deve ser especificado após o sinal de igual.
- **Exemplo:** `LOAD=arquivo.txt`

### DELFILE=[nome_do_arquivo]
- **Descrição:** Deleta um arquivo especificado do cartão SD.
- **Exemplo:** `DELFILE=arquivo.txt`

### READ=[nome_do_arquivo]
- **Descrição:** Lê e exibe o conteúdo de um arquivo do cartão SD.
- **Exemplo:** `READ=arquivo.txt`

## Comandos de Variáveis de Armazenamento
Armazena ou Lê variáveis de memória

### DEFMOD=[modulo,nova_configuracao]

- **Descrição:** Define uma nova configuração para a variavel especificada.
- **Exemplo:** `DEFMOD=1,5000` (Define a posição do `LOCAL_DEFMOD1` para 5000).

### READMOD=[modulo,nova_configuracao]
- **Descrição:** Lê valor gravado na variável especifica
- **Exemplo:** `DEFMOD=1`

## Comandos de Tela Nextion
Controla funcionalidades associadas ao nextion.

### SHOW=[nome_da_pagina]
Mostra determinada página pelo nome
- **Descrição:** Exibe uma página específica no display Nextion.
- **Exemplo:** `SHOW=Menu`

### NTFLD:[campo]=[valor]
- **Descrição:** Atualiza um campo de texto no display Nextion com o valor especificado.
- **Exemplo:** `NTFLD:temp=25.3`

### MENSAGEM=[mensagem]
- **Descrição:** Exibe uma mensagem na página de mensagem do display Nextion.
- **Exemplo:** `MENSAGEM=Sistema Iniciado`

### MSGSTOP=[mensagem]
- **Descrição:** Exibe uma mensagem na página de mensagem do display Nextion e aguarda a confirmação do usuário.
- **Exemplo:** `MSGSTOP=Processo Finalizado`

## Comandos de Operação

### MOPERACAO
- **Descrição:** Inicia o modo de operação, permitindo o controle operacional das funções do sistema.
- **Exemplo:** `MOPERACAO`

### MCONFIG
- **Descrição:** Inicia o modo de configuração do sistema, permitindo ajustes e calibrações.
- **Exemplo:** `MCONFIG`

## Comandos para Controle dos Relés

### RELE01=[ON|OFF]
- **Descrição:** Liga ou desliga o relé 01.
- **Exemplo:** `RELE01=ON`

### RELE02=[ON|OFF]
- **Descrição:** Liga ou desliga o relé 02.
- **Exemplo:** `RELE02=OFF`

## Comandos de Movimentação de Servos do Braço Robótico
Comandos associados a movimentação do braço robótico.

### SERVOSEL=[ServoNro]
- **Descrição: Seleciona o Eixo para movimentação
- **Exemplo:** ServoNro - Numero da seleção do servo
- 1 Rotação
- 2 Servo A
- 3 Servo B
- 4 Garra

### SERVOMOV=[Movimento]
- **Descrição: Movimento - Angulo de ataque do servo (0 - 180)

### SAVESERVOSCRIPT=[FILENAME]
- **Descrição: Salva o script do Servo Motor

### RUNSERVOSCRIPT=[FILENAME]
- **Descrição: Executa o script do Servo Motor

## Comando de Controle dos Modulos
Responsável pela gestão dos Módulos

### CALLMODULO=[NRO]
- **Descrição: Chama execução do Modulo
- NRO - Numero do Módulo que será chamado (1-N)

### WAITMODULO=[NRO]
- **Descrição: Espera a execução do Módulo que será chamado
- NRO - Numero do Módulo que será chamado (1-N)

### RETMODULO=[NRO]
- **Descrição: Retorna o resultado do módulo processado
- NRO - Numero do Módulo que será chamado (1-N)

## Comando de Controle de Esteira
Responsável pela movimentação e calibração da esteira.

### ESTCALIB
- **Descrição: Realiza a Calibração da Esteira, posicionando o ponto 0 e Fim de curso.

### ESTMOVDIR=[NROPASSOS]
- **Descrição: Realiza o avanço da esteira [NROPASSOS] 

### ESTMOVESQ=[NROPASSOS]
- **Descrição: Realiza o retorno da esteira [NROPASSOS]

### ESTGRAVAMOD=[MODULO]
- **Descrição: Grava a posição do modulo. 
- ** [MODULO] - Posição 1 ate N.

### ESTMOVINICIO
- **Descrição: Posiciona no Inicio da Esteira.

### ESTMOVFIM
- **Descrição: Posiciona no Final da Esteira

###ESTMOVMOD=[MODULO]
- **Descrição: Posiciona na Posição gravada da Esteira.

## Comandos de Controle de Impressão
Responsável pela impressão da Etiqueta.

### IMPTXT=[TEXTO]
- **Descrição: Imprime um texto

### IMPBAR2=[TEXTO]
- **Descrição: Imprime um código de barras

### IMPCUT
- **Descrição: Corte de papel (quando disponível)


---

Esses comandos permitem o controle completo do sistema por meio da console, facilitando a interação e o gerenciamento das operações disponíveis.



# PINOUT do Equipamento

## 1. Motor de Passo

### Descrição
O motor de passo é utilizado para movimentação precisa, geralmente em sistemas que requerem controle de posição, como calibração de equipamentos ou movimentação de componentes mecânicos.

### Pinagem
- **IN1_01:** Pino 34 - Controle da fase 1 do motor.
- **IN2_01:** Pino 35 - Controle da fase 2 do motor.
- **IN3_01:** Pino 36 - Controle da fase 3 do motor.
- **IN4_01:** Pino 37 - Controle da fase 4 do motor.

---

## 2. Relés

### Descrição
Relés são utilizados para controlar dispositivos externos, como motores, lâmpadas, ou outros equipamentos eletrônicos, permitindo ligar ou desligar esses dispositivos.

### Pinagem
- **pinRELE01:** Pino 32 - Controle do relé 01.
- **pinRELE02:** Pino 33 - Controle do relé 02.

---

## 3. Sensor DHT22

### Descrição
O sensor DHT22 é utilizado para medir a temperatura e a umidade do ambiente. Essas informações são essenciais para sistemas que precisam monitorar e reagir às condições ambientais.

### Pinagem
- **DHT22Pin:** Pino A9 (Analógico) - Entrada de dados do sensor DHT22.

---

## 4. Display Nextion

### Descrição
O display Nextion é uma interface gráfica utilizada para exibir informações e interagir com o usuário. Ele permite a atualização de textos, exibição de mensagens e troca de telas através de comandos serial.

### Pinagem
- **Serial1 (RX/TX):** Comunicação serial com o display Nextion.
  - **RX:** Conectado ao pino TX do Arduino.
  - **TX:** Conectado ao pino RX do Arduino.

---

## 5. Impressora Térmica Adafruit

### Descrição
A impressora térmica é utilizada para imprimir etiquetas, códigos de barras, e relatórios. O controle do texto, formato e tamanho das impressões é realizado via comunicação serial.

### Pinagem
- **Serial3 (RX/TX):** Comunicação serial com a impressora térmica Adafruit.
  - **RX:** Conectado ao pino TX do Arduino.
  - **TX:** Conectado ao pino RX do Arduino.

---

## 6. Speaker

### Descrição
O speaker é utilizado para emitir sons de alerta ou confirmações de operação, proporcionando feedback audível para o usuário.

### Pinagem
- **speakerPin:** Pino 13 - Controle do speaker para emissão de sons.

---

## 7. Sensores de Fim de Curso

### Descrição
Sensores de fim de curso são utilizados para detectar quando uma parte móvel do sistema (como um motor) atinge o final de seu percurso permitido. Isso é crucial para evitar danos mecânicos ao equipamento.

### Pinagem
- **pinFIMA1:** Pino 26 - Sensor de fim de curso para o eixo A, posição 1.
- **pinFIMA2:** Pino 27 - Sensor de fim de curso para o eixo A, posição 2.
- **pinFIMB1:** Pino 28 - Sensor de fim de curso para o eixo B, posição 1.
- **pinFIMB2:** Pino 29 - Sensor de fim de curso para o eixo B, posição 2.
- **pinFIMC1:** Pino 30 - Sensor de fim de curso para o eixo C, posição 1.
- **pinFIMC2:** Pino 31 - Sensor de fim de curso para o eixo C, posição 2.

---

## 8. Cartão SD

### Descrição
O módulo de cartão SD é utilizado para armazenar e ler arquivos de configuração, scripts e outros dados. Ele é essencial para a execução de programas e armazenamento de informações persistentes.

### Pinagem
- **pinSD:** Pino 53 - Interface com o módulo de cartão SD.

---

Essa documentação fornece uma visão detalhada dos dispositivos controlados pelo programa, incluindo suas funções e a pinagem correspondente. Use esta referência para configurar corretamente os dispositivos em seu projeto.


## Comunicação
O módulo de transporte é o segundo módulo na cadeia de comunicação
1) Etapa de comunicação HMI <-> Transporte - Neste o transporte é escravo do HMI.
2) Etapa de comunicação Transporte <-> Módulos - Neste o Módulo é escravo do transporte. Inicialmente  foi planejado ser realizado por I2C, porem após testes ficou estabelecido que a comunicação se dará através de serial. Onde cada módulo possuirá uma comunicação direta com o outro módulo.

