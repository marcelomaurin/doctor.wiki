
Este documento descreve os dispositivos controlados pelo programa, detalhando a função de cada dispositivo e os pinos de controle associados.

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
