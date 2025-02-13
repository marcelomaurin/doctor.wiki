
## Módulo de Transporte - Documentação Atualizada

### Introdução

O módulo de transporte permite o controle automatizado de diversas funções por meio de comandos enviados via console. Estes comandos são projetados para operar de forma precisa, garantindo flexibilidade e automação em processos laboratoriais, industriais e outros ambientes que necessitem de tarefas repetitivas e controladas.

### Comandos do Sistema

Abaixo estão os comandos disponíveis no sistema, divididos por categorias. Esta lista inclui correções e melhorias com base na análise do código-fonte.

#### Comandos Básicos

1. **INICIO**
   - Reinicia o sistema, executando a função `Reset()` para restaurar todos os parâmetros e variáveis ao estado inicial.
   - **Exemplo:** `BEGIN`

2. **FIM**
   - Similar ao comando `BEGIN`, executa o comando `Reset()` e retorna todos os parâmetros ao estado inicial.
   - **Exemplo:** `END`

3. **RESET**
   - Restaura todas as variáveis do sistema para seus valores padrão.
   - **Exemplo:** `RESET`

4. **ESC**
   - Desativa o aviso sonoro (beep) ao definir a flag `flgBeep` como `false`.
   - **Exemplo:** `ESC`

5. **MAN**
   - Exibe um manual básico dos comandos disponíveis no sistema.
   - **Exemplo:** `MAN`

#### Comandos de Som

1. **BEEP**
   - Ativa um aviso sonoro (beep). Define a flag `flgBeep` como `true`.
   - **Exemplo:** `BEEP`

2. **SOUND**
   - Toca uma sequência de sons pelo speaker conectado.
   - **Exemplo:** `SOUND`

#### Comandos de Arquivo

1. **LSTDIR**
   - Lista todos os arquivos no cartão SD.
   - **Exemplo:** `LSTDIR`

2. **LOAD=[nome_do_arquivo]**
   - Carrega um arquivo do cartão SD para o sistema.
   - **Exemplo:** `LOAD=arquivo.txt`

3. **DELFILE=[nome_do_arquivo]**
   - Exclui um arquivo especificado do cartão SD.
   - **Exemplo:** `DELFILE=arquivo.txt`

4. **READ=[nome_do_arquivo]**
   - Lê e exibe o conteúdo de um arquivo do cartão SD.
   - **Exemplo:** `READ=arquivo.txt`

#### Comandos de Variáveis de Armazenamento

1. **DEFMOD=[modulo, valor]**
   - Define um valor para uma variável especificada no módulo.
   - **Exemplo:** `DEFMOD=1,5000`

2. **READMOD=[modulo]**
   - Lê o valor armazenado em uma variável de módulo.
   - **Exemplo:** `READMOD=1`

#### Comandos para Tela Nextion

1. **SHOW=[nome_da_pagina]**
   - Exibe uma página específica no display.
   - **Exemplo:** `SHOW=Menu`

2. **NTFLD:[campo]=[valor]**
   - Atualiza um campo de texto no display.
   - **Exemplo:** `NTFLD:temp=25.3`

3. **MENSAGEM=[mensagem]**
   - Exibe uma mensagem na página de mensagem do display.
   - **Exemplo:** `MENSAGEM=Sistema Iniciado`

4. **MSGSTOP=[mensagem]**
   - Exibe uma mensagem e aguarda a confirmação do usuário.
   - **Exemplo:** `MSGSTOP=Processo Finalizado`

#### Comandos de Operação

1. **MOPERACAO**
   - Ativa o modo de operação.
   - **Exemplo:** `MOPERACAO`

2. **MCONFIG**
   - Ativa o modo de configuração.
   - **Exemplo:** `MCONFIG`

#### Comandos de Controle de Relés

1. **RELE01=[ON|OFF]**
   - Liga ou desliga o relé 01.
   - **Exemplo:** `RELE01=ON`

2. **RELE02=[ON|OFF]**
   - Liga ou desliga o relé 02.
   - **Exemplo:** `RELE02=OFF`

#### Comandos de Controle de Servo Motores

1. **SERVOSEL=[ServoNro]**
   - Seleciona o servo para movimentação.
   - **Exemplo:** `SERVOSEL=1`

2. **SERVOMOV=[angulo]**
   - Movimenta o servo para o ângulo especificado.
   - **Exemplo:** `SERVOMOV=90`

3. **SAVESERVOSCRIPT=[arquivo]**
   - Salva um script de movimentação.
   - **Exemplo:** `SAVESERVOSCRIPT=movimento1.txt`

4. **RUNSERVOSCRIPT=[arquivo]**
   - Executa um script de movimentação.
   - **Exemplo:** `RUNSERVOSCRIPT=movimento1.txt`

#### Comandos de Controle da Esteira

1. **CALIBRACAO**
   - Calibra a esteira.
   - **Exemplo:** `CALIBRACAO`
2. **MOVEPASSO=[passos]**
   - Move a esteira para passos a partir do ponto zero.
   - **Exemplo:** `MOVEPASSO=100`
3. **MOVEDIR=[passos]**
   - Move a esteira para a direita.
   - **Exemplo:** `MOVEDIR=100`
4. **MOVEESQ=[passos]**
   - Move a esteira para a Esquerda.
   - **Exemplo:** `MOVEDIR=100`
5. **RETORNOCARRO**
   - Retorna o carro.
   - **Exemplo:** `RETORNOCARRO`
6. **POSFIMSERVA**
   - Move para o fim de curso da direita.
   - **Exemplo:** `POSFIMSERVA`

#### Comandos de Controle da Braco Robotico

1. **MOVESERVO**
   - Move o servo motor do braço.
   - **Exemplo:** `MOVESERVO=[nro],[angulo]`

#### Comandos de Impressão

1. **IMPTXT=[texto]**
   - Imprime um texto.
   - **Exemplo:** `IMPTXT=Teste`

2. **IMPBAR2=[texto]**
   - Imprime um código de barras.
   - **Exemplo:** `IMPBAR2=123456`

3. **IMPCUT**
   - Corta o papel.
   - **Exemplo:** `IMPCUT`

### Elaboração de Receitas

As receitas são sequências de comandos armazenadas em arquivos no cartão SD. Para criar uma receita:

1. Planeje as etapas e ações.
2. Use os comandos disponíveis para definir as operações.
3. Salve a sequência em um arquivo `.txt` no cartão SD.
4. Carregue e execute a receita com os comandos `LOAD` e `RUNSERVOSCRIPT`.

**Exemplo de Receita:**

Arquivo `receita1.txt`:
```
BEGIN
SHOW=Menu
RELE01=ON
SERVOSEL=2
SERVOMOV=45
IMPTXT=Iniciado
RELE01=OFF
END
```

Execute com:
```
LOAD=receita1.txt
RUNSERVOSCRIPT=receita1.txt
```

### Observações

1. Sempre valide a configuração dos dispositivos antes de executar comandos.
2. Teste as receitas em um ambiente controlado antes de implementar em produção.
3. Utilize os comandos de calibragem (`ESTCALIB`) para evitar falhas mecânicas.


