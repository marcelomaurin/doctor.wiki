

Este projeto permite o controle de diversas funções através de comandos enviados pela console. Abaixo está a lista completa de comandos disponíveis, suas descrições e exemplos de uso.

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

### BEEP
- **Descrição:** Ativa um aviso sonoro (beep). Define a flag `flgBeep` como `true`.
- **Exemplo:** `BEEP`

### SOUND
- **Descrição:** Toca uma sequência de sons (`a`, `b`, `c`) através do speaker conectado ao Arduino.
- **Exemplo:** `SOUND`

### ESC
- **Descrição:** Desativa o aviso sonoro (beep) ao definir a flag `flgBeep` como `false`.
- **Exemplo:** `ESC`

### LSTDIR
- **Descrição:** Lista todos os arquivos presentes no cartão SD.
- **Exemplo:** `LSTDIR`

### MAN
- **Descrição:** Exibe um manual básico dos comandos disponíveis no sistema.
- **Exemplo:** `MAN`

### REPORT
- **Descrição:** Gera e imprime um relatório básico usando a função `Report()`.
- **Exemplo:** `REPORT`

## Comandos de Arquivo
Armazena ou Le arquivos no SD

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
Armazena ou Lê variaveis de memória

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

###IMPTXT=[TEXTO]
- **Descrição: Imprime um texto

###IMPBAR2=[TEXTO]
- **Descrição: Imprime um código de barras

###IMPCUT
- **Descrição: Corte de papel (quando disponível)


---

Esses comandos permitem o controle completo do sistema por meio da console, facilitando a interação e o gerenciamento das operações disponíveis.
