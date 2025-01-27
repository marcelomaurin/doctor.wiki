
# **Módulo de Transporte**

O módulo de transporte permite o controle de diversas funções através de comandos enviados pela console. Abaixo está a lista completa de comandos disponíveis, suas descrições e exemplos de uso.

---

## **Aplicação e Uso**

A principal aplicação deste sistema é em ambientes onde a automação de tarefas repetitivas, precisas e controladas é necessária. Exemplos incluem laboratórios de pesquisa, sistemas de controle de qualidade e automação industrial. 

### **Funcionalidades Principais**
1. **Controle Preciso de Motores de Passo:**
   - Permite movimentação precisa de componentes, essencial em processos que requerem posicionamento exato, como calibração ou manipulação de amostras.

2. **Gerenciamento de Dispositivos Externos:**
   - Relés controlam dispositivos como motores e sistemas de iluminação.

3. **Monitoramento Ambiental:**
   - Sensores DHT22 fornecem dados de temperatura e umidade em tempo real.

4. **Interface Gráfica via Display Nextion:**
   - Oferece uma experiência intuitiva ao usuário, permitindo visualização e interação com o sistema.

5. **Impressão de Etiquetas e Relatórios:**
   - Integração com impressora térmica para impressão de etiquetas, códigos de barras e relatórios.

6. **Armazenamento e Leitura de Dados:**
   - Suporte a cartões SD para armazenamento e recuperação de informações.

7. **Movimentação de Esteira:**
   - Controle e calibração da esteira para tarefas automatizadas.

8. **Controle de Braço Robótico:**
   - Scripts para movimentação e posicionamento de servos motores.

---

## **Facilidades Oferecidas**

1. **Controle Centralizado via Console:**
   - Operações totalmente configuráveis por comandos.

2. **Configuração Flexível:**
   - Scripts personalizáveis e suporte a configuração em tempo real.

3. **Monitoramento em Tempo Real:**
   - Informações ambientais e operacionais atualizadas constantemente.

4. **Automação Eficiente:**
   - Controle de relés, motores de passo e outros dispositivos.

5. **Feedback Audível:**
   - Alertas sonoros imediatos para facilitar a interação.

---

## **Lista de Comandos**

### **Comandos Básicos**
- **BEGIN:** Reinicia o sistema e redefine parâmetros.
  - Exemplo: `BEGIN`
- **END:** Similar ao `BEGIN`, reinicia variáveis e parâmetros.
  - Exemplo: `END`
- **RESET:** Restaura variáveis para valores padrão.
  - Exemplo: `RESET`
- **MAN:** Exibe um manual básico dos comandos disponíveis.
  - Exemplo: `MAN`

### **Comandos de Som**
- **BEEP:** Ativa aviso sonoro.
  - Exemplo: `BEEP`
- **SOUND:** Reproduz uma sequência sonora.
  - Exemplo: `SOUND`

### **Comandos de Arquivo**
- **LSTDIR:** Lista arquivos no cartão SD.
  - Exemplo: `LSTDIR`
- **LOAD=[nome_do_arquivo]:** Carrega arquivo do SD.
  - Exemplo: `LOAD=arquivo.txt`
- **DELFILE=[nome_do_arquivo]:** Deleta arquivo especificado.
  - Exemplo: `DELFILE=arquivo.txt`
- **READ=[nome_do_arquivo]:** Lê conteúdo de arquivo.
  - Exemplo: `READ=arquivo.txt`

### **Comandos de Tela Nextion**
- **SHOW=[nome_da_pagina]:** Mostra página específica.
  - Exemplo: `SHOW=Menu`
- **NTFLD:[campo]=[valor]:** Atualiza campo no display.
  - Exemplo: `NTFLD:temp=25.3`
- **MENSAGEM=[mensagem]:** Exibe mensagem no display.
  - Exemplo: `MENSAGEM=Sistema Iniciado`

### **Comandos de Operação**
- **MOPERACAO:** Inicia modo operacional.
  - Exemplo: `MOPERACAO`
- **MCONFIG:** Inicia modo de configuração.
  - Exemplo: `MCONFIG`

### **Comandos de Controle de Relés**
- **RELE01=[ON|OFF]:** Liga/desliga relé 01.
  - Exemplo: `RELE01=ON`
- **RELE02=[ON|OFF]:** Liga/desliga relé 02.
  - Exemplo: `RELE02=OFF`

### **Comandos de Braço Robótico**
- **SERVOSEL=[ServoNro]:** Seleciona servo para movimentação.
  - Exemplo: `SERVOSEL=1`
- **SERVOMOV=[Movimento]:** Move servo ao ângulo especificado.
  - Exemplo: `SERVOMOV=90`
- **SAVESERVOSCRIPT=[FILENAME]:** Salva script de servo.
  - Exemplo: `SAVESERVOSCRIPT=script1`
- **RUNSERVOSCRIPT=[FILENAME]:** Executa script de servo.
  - Exemplo: `RUNSERVOSCRIPT=script1`

### **Comandos de Controle da Esteira**
- **ESTCALIB:** Calibra esteira.
  - Exemplo: `ESTCALIB`
- **ESTMOVDIR=[NROPASSOS]:** Move esteira para frente.
  - Exemplo: `ESTMOVDIR=100`
- **ESTMOVESQ=[NROPASSOS]:** Move esteira para trás.
  - Exemplo: `ESTMOVESQ=50`

### **Comandos de Impressão**
- **IMPTXT=[TEXTO]:** Imprime texto.
  - Exemplo: `IMPTXT=Teste`
- **IMPBAR2=[TEXTO]:** Imprime código de barras.
  - Exemplo: `IMPBAR2=123456`

---

## **Relação de Hardwares**
1. **Arduino Mega**
2. **Kit braço robótico MARK2**
3. **Impressora Térmica OEM TTL**
4. **Display Nextion 3.7"**
5. **Controlador de motor de passo**
6. **Sensores DHT22**
7. **Fontes de alimentação 12V e 5V**
8. **Impressora 3D (ABS/PLA)**

---

## **Pinagem do Equipamento**

### **Motor de Passo**
- IN1_01: Pino 34
- IN2_01: Pino 35
- IN3_01: Pino 36
- IN4_01: Pino 37

### **Relés**
- pinRELE01: Pino 32
- pinRELE02: Pino 33

### **Sensor DHT22**
- DHT22Pin: Pino A9

### **Display Nextion**
- Serial1 (RX/TX)

### **Impressora Térmica**
- Serial3 (RX/TX)

### **Speaker**
- speakerPin: Pino 13

---

