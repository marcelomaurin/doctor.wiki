
# README: Módulo de Controle de PH - Projeto Doctor

## Visão Geral
Este módulo realiza a leitura de amostras químicas, como o pH, utilizando componentes modulares e comunicação serial. Ele é projetado para funcionar de forma integrada com outros módulos do sistema Doctor, permitindo uma operação precisa e flexível.

---

## Comandos Documentados

### **CALLMODULO**
- **Descrição:** Inicia o exame no módulo.
- **Exemplo:** `CALLMODULO`

### **WAITMODULO**
- **Descrição:** Verifica se o exame foi finalizado.
- **Exemplo:** `WAITMODULO`

### **RETMODULO**
- **Descrição:** Retorna o resultado do exame processado.
- **Exemplo:** `RETMODULO`

### **MOVERDIR**
- **Descrição:** Move o motor de passo para a direita.
- **Exemplo:** `MOVERDIR`

### **MOVERLONGDIR**
- **Descrição:** Move o motor de passo longamente para a direita.
- **Exemplo:** `MOVERLONGDIR`

### **MOVERESQ**
- **Descrição:** Move o motor de passo para a esquerda.
- **Exemplo:** `MOVERESQ`

### **MOVERLONGESQ**
- **Descrição:** Move o motor de passo longamente para a esquerda.
- **Exemplo:** `MOVERLONGESQ`

### **MOVERFIMCURSOESQ**
- **Descrição:** Move o motor até o sensor de fim de curso à esquerda.
- **Exemplo:** `MOVERFIMCURSOESQ`

### **RETCARRO**
- **Descrição:** Retorna o motor de passo à posição inicial.
- **Exemplo:** `RETCARRO`

### **LEITURA_PH**
- **Descrição:** Lê e retorna o valor atual de pH.
- **Exemplo:** `LEITURA_PH`

### **LEITURA_TEMP**
- **Descrição:** Lê e retorna a temperatura atual.
- **Exemplo:** `LEITURA_TEMP`

### **ATIVA_PH**
- **Descrição:** Ativa a leitura contínua do sensor de pH.
- **Exemplo:** `ATIVA_PH`

### **DESATIVA_PH**
- **Descrição:** Desativa a leitura contínua do sensor de pH.
- **Exemplo:** `DESATIVA_PH`

### **CALIBRAR**
- **Descrição:** Inicia a calibração geral do sistema.
- **Exemplo:** `CALIBRAR`

### **CALIBRARPH4**
- **Descrição:** Inicia a calibração do sensor de pH utilizando solução de referência pH 4.
- **Exemplo:** `CALIBRARPH4`

### **CALIBRARPH7**
- **Descrição:** Inicia a calibração do sensor de pH utilizando solução de referência pH 7.
- **Exemplo:** `CALIBRARPH7`

### **CALIBRARPH10**
- **Descrição:** Inicia a calibração do sensor de pH utilizando solução de referência pH 10.
- **Exemplo:** `CALIBRARPH10`

### **ENXAGUE**
- **Descrição:** Inicia o processo de enxágue do módulo.
- **Exemplo:** `ENXAGUE`

### **MAN**
- **Descrição:** Exibe a lista completa de comandos disponíveis no sistema.
- **Exemplo:** `MAN`

---

## Observações Técnicas

1. **Calibração Avançada:**
   - Os comandos de calibração (`CALIBRARPH4`, `CALIBRARPH7`, `CALIBRARPH10`) utilizam fórmulas para ajustar o coeficiente do sensor de pH. Esses ajustes podem variar conforme o hardware e devem ser documentados para cada módulo.

2. **Debounce no Fim de Curso:**
   - A lógica para o sensor de fim de curso inclui um tempo de debounce configurado para evitar leituras falsas. Este tempo pode ser ajustado na constante `TEMPO_DEBOUNCE`.

3. **Movimentação Longa:**
   - Os comandos `MOVERLONGDIR` e `MOVERLONGESQ` permitem movimentação contínua do motor de passo. Certifique-se de que o motor não exceda os limites físicos para evitar danos.

4. **Retorno do Carro:**
   - O comando `RETCARRO` depende do estado do sensor de fim de curso para interromper o movimento. Ajustes no `FIM_CURSO` podem ser necessários para adaptação ao hardware.

5. **Controle de Flag:**
   - O controle de flags como `flg_PH` e `flgCallModulo` assegura que os comandos sejam executados na ordem correta. Garantir que esses flags estejam sincronizados evita comportamentos inesperados.

6. **Buffer Serial:**
   - O buffer processa comandos recebidos via serial e garante que múltiplos comandos possam ser enviados em sequência. Isso é útil para automação.

---

## Exemplo de Receita de Operação

Aqui está um exemplo de como executar uma receita utilizando os comandos disponíveis:

### **Fluxo de Operação:**

1. Retornar o carro à posição inicial:
   ```plaintext
   RETCARRO
   ```

2. Iniciar o exame:
   ```plaintext
   CALLMODULO
   ```

3. Aguardar a conclusão do exame:
   ```plaintext
   WAITMODULO
   ```

4. Emitir o laudo:
   ```plaintext
   RETMODULO
   ```

5. Enxaguar o módulo após o exame:
   ```plaintext
   ENXAGUE
   ```

### **Nota:**
Certifique-se de calibrar o sensor de pH antes de iniciar o exame, utilizando os comandos de calibração apropriados (`CALIBRARPH4`, `CALIBRARPH7`, ou `CALIBRARPH10`).

---
