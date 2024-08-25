# Documentação das Funções do Programa

Este projeto inclui diversas funções que desempenham diferentes tarefas no sistema. Abaixo está a lista completa das funções, suas aplicações e como utilizá-las.

## Funções Gerais

### `void Start_Serial()`
- **Aplicação:** Inicializa a comunicação serial com o baud rate de 9600.
- **Sintaxe:** `Start_Serial();`

### `void Start_Nextion()`
- **Aplicação:** Inicializa o display Nextion, exibindo a tela inicial (splash) e configurando a versão do firmware.
- **Sintaxe:** `Start_Nextion();`

### `void WellComeConsole()`
- **Aplicação:** Exibe uma mensagem de boas-vindas no console, incluindo a versão do projeto e informações básicas.
- **Sintaxe:** `WellComeConsole();`

### `void Calibracao()`
- **Aplicação:** Realiza a calibração dos eixos, movendo o motor de passo até alcançar o fim de curso.
- **Sintaxe:** `Calibracao();`

### `void MovePasso01()`
- **Aplicação:** Função de movimentação do motor de passo (não implementada no código atual).
- **Sintaxe:** `MovePasso01();`

### `void Start_I2C()`
- **Aplicação:** Inicializa a comunicação I2C (comentada, sem implementação no código atual).
- **Sintaxe:** `Start_I2C();`

### `void Beep()`
- **Aplicação:** Emite um aviso sonoro através do speaker.
- **Sintaxe:** `Beep();`

### `void Chk_Beep()`
- **Aplicação:** Verifica se a flag `flgBeep` está ativa e, se estiver, emite o aviso sonoro.
- **Sintaxe:** `Chk_Beep();`

### `float Reset()`
- **Aplicação:** Restaura todas as variáveis e configurações para seus valores padrão e reposiciona os servos.
- **Sintaxe:** `Reset();`

### `void RetornaServos()`
- **Aplicação:** Move os servos de volta à posição inicial até que o fim de curso seja atingido.
- **Sintaxe:** `RetornaServos();`

### `void showPageId()`
- **Aplicação:** Captura e exibe o ID da página atualmente carregada no display Nextion.
- **Sintaxe:** `showPageId();`

## Funções de Controle de Motores e Relés

### `void MovePassoA_Dir(int passo)`
- **Aplicação:** Move o motor de passo A para a direita pelo número de passos especificado.
- **Sintaxe:** `MovePassoA_Dir(int passo);`

### `void MovePassoA_Esq(int passo)`
- **Aplicação:** Move o motor de passo A para a esquerda pelo número de passos especificado.
- **Sintaxe:** `MovePassoA_Esq(int passo);`

### `void Rele01(bool Value)`
- **Aplicação:** Liga ou desliga o relé 01.
- **Sintaxe:** `Rele01(bool Value);`
  - `Value` pode ser `true` para ligar ou `false` para desligar.

### `void Rele02(bool Value)`
- **Aplicação:** Liga ou desliga o relé 02.
- **Sintaxe:** `Rele02(bool Value);`
  - `Value` pode ser `true` para ligar ou `false` para desligar.

## Funções de Impressão

### `void ImprimeInvertido(char info[])`
- **Aplicação:** Imprime uma string no modo invertido na impressora térmica.
- **Sintaxe:** `ImprimeInvertido(char info[]);`

### `void ImprimeGrande(char info[])`
- **Aplicação:** Imprime uma string em tamanho grande na impressora térmica.
- **Sintaxe:** `ImprimeGrande(char info[]);`

### `void ImprimeMedio(char info[])`
- **Aplicação:** Imprime uma string em tamanho médio na impressora térmica.
- **Sintaxe:** `ImprimeMedio(char info[]);`

### `void ImprimePequeno(char info[])`
- **Aplicação:** Imprime uma string em tamanho pequeno na impressora térmica.
- **Sintaxe:** `ImprimePequeno(char info[]);`

### `void ImprimeBarra(char info[])`
- **Aplicação:** Imprime um código de barras na impressora térmica.
- **Sintaxe:** `ImprimeBarra(char info[]);`

### `void ImprimeAvanco()`
- **Aplicação:** Avança uma linha na impressora térmica.
- **Sintaxe:** `ImprimeAvanco();`

### `void ImprimeReset()`
- **Aplicação:** Reseta as configurações da impressora térmica para seus valores padrão.
- **Sintaxe:** `ImprimeReset();`

### `void ImprimeEtiqueta()`
- **Aplicação:** Imprime uma etiqueta usando as configurações armazenadas na estrutura `etiqueta`.
- **Sintaxe:** `ImprimeEtiqueta();`

### `void Report()`
- **Aplicação:** Gera e imprime um relatório básico com informações predefinidas.
- **Sintaxe:** `Report();`

## Funções de Leitura e Escrita

### `void LOAD(File root, char *sMSG1)`
- **Aplicação:** Carrega um arquivo do cartão SD e o processa.
- **Sintaxe:** `LOAD(File root, char *sMSG1);`
  - `root`: Diretório raiz do cartão SD.
  - `sMSG1`: Nome do arquivo a ser carregado.

### `void LOADLEARQUIVO(char *Arquivo)`
- **Aplicação:** Lê e exibe o conteúdo de um arquivo do cartão SD.
- **Sintaxe:** `LOADLEARQUIVO(char *Arquivo);`

### `void DeleteFile(File root, char *sMSG1)`
- **Aplicação:** Deleta um arquivo do cartão SD.
- **Sintaxe:** `DeleteFile(File root, char *sMSG1);`
  - `root`: Diretório raiz do cartão SD.
  - `sMSG1`: Nome do arquivo a ser deletado.

### `void Le_DHT22()`
- **Aplicação:** Lê os dados do sensor DHT22 e atualiza os campos de temperatura e umidade no display Nextion.
- **Sintaxe:** `Le_DHT22();`

### `void Le_FimCurso()`
- **Aplicação:** Verifica o estado dos sensores de fim de curso e atualiza as flags correspondentes.
- **Sintaxe:** `Le_FimCurso();`

### `void Le_Serial()`
- **Aplicação:** Lê dados da porta serial padrão.
- **Sintaxe:** `Le_Serial();`

### `void Le_Serial1()`
- **Aplicação:** Lê dados da porta serial 1 (geralmente utilizada para comunicação com o display Nextion).
- **Sintaxe:** `Le_Serial1();`

## Funções de Comunicação com o Display Nextion

### `void NextionShow(char* info1)`
- **Aplicação:** Exibe uma página específica no display Nextion.
- **Sintaxe:** `NextionShow(char* info1);`
  - `info1`: Nome da página a ser exibida.

### `void NextionFieldText(char *field,char *value)`
- **Aplicação:** Atualiza um campo de texto no display Nextion com o valor especificado.
- **Sintaxe:** `NextionFieldText(char *field, char *value);`
  - `field`: Nome do campo no display.
  - `value`: Valor a ser inserido no campo.

### `void NextionMensage(String info)`
- **Aplicação:** Exibe uma mensagem na página de mensagem do display Nextion.
- **Sintaxe:** `NextionMensage(String info);`
  - `info`: Mensagem a ser exibida.

### `void NextionMensageSTOP(String info)`
- **Aplicação:** Exibe uma mensagem na página de mensagem do display Nextion e aguarda a confirmação do usuário.
- **Sintaxe:** `NextionMensageSTOP(String info);`
  - `info`: Mensagem a ser exibida.

### `void NextionWAITESC()`
- **Aplicação:** Função de espera utilizada após exibir uma mensagem no display Nextion (comentada no código).
- **Sintaxe:** `NextionWAITESC();`

## Funções de Configuração e Operação

### `void FOPEImprime()`
- **Aplicação:** Imprime a interface do menu de configuração ou operação.
- **Sintaxe:** `FOPEImprime();`

### `void MCONFIG()`
- **Aplicação:** Inicia o modo de configuração, permitindo ajustes e calibrações no sistema.
- **Sintaxe:** `MCONFIG();`

### `void FOPEMDefault()`
- **Aplicação:** Define a flag `flgEscape` para 255, sinalizando que o menu de configuração deve ser encerrado.
- **Sintaxe:** `FOPEMDefault();`

### `void FOPEKeyCMD()`
- **Aplicação:** Processa os comandos recebidos no modo de configuração.
- **Sintaxe:** `FOPEKeyCMD();`

### `void FOPELeituras()`
- **Aplicação:** Executa as leituras necessárias no modo de configuração e verifica por comandos de configuração.
- **Sintaxe:** `FOPELeituras();`

### `void MOPERACAO()`
- **Aplicação:** Inicia o modo de operação, permitindo o controle operacional das funções do sistema.
- **Sintaxe:** `MOPERACAO();`

## Funções de Execução de Scripts

### `float Run(String Arquivo)`
- **Aplicação:** Executa um script armazenado em um arquivo no cartão SD.
- **Sintaxe:** `Run(String Arquivo);`
  - `Arquivo`: Nome do arquivo de script a ser executado.

### `void KeyCMD()`
- **Aplicação:** Processa os comandos recebidos pela console e executa as funções correspondentes.
- **Sintaxe:** `KeyCMD();`

### `void Analisa()`
- **Aplicação:** Analisa e processa os comandos recebidos pela console.
- **Sintaxe:** `Analisa();`

## Funções Auxiliares

### `void RetConsole()`
- **Aplicação:** Exibe o prompt de console padrão após cada comando.
- **Sintaxe:** `RetConsole();`

### `void Leituras()`
- **Aplicação:** Executa todas as leituras necessárias, incluindo serial, sensores, e fim de curso.
- **Sintaxe:** `Leituras();`

### `void MostraTemperatura()`
- **Aplicação:** Exibe a temperatura e a umidade lidas do sensor DHT22 no console.
- **Sintaxe:** `MostraTemperatura();`

### `void gravaDEFMOD(int modulo, long valor)`
- **Aplicação:** Grava a configuração de um módulo específico no cartão SD.
- **Sintaxe:** `gravaDEFMOD(int modulo, long valor);`
  - `modulo`: Número do módulo.
  - `valor`: Valor a ser gravado.

### `long int fLOCAL_DEFMOD(int modulo)`
- **Aplicação:** Carrega a configuração de um módulo específico do cartão SD.
- **Sintaxe:** `fLOCAL_DEFMOD(int modulo);`
  - `modulo`: Número do módulo.

### `void fDEFMOD(int modulo, char *MSG1)`
- **Aplicação:** Define a configuração para um módulo específico e a grava no cartão SD.
- **Sintaxe:** `fDEFMOD(int modulo, char *MSG1);`
  - `modulo`: Número do módulo.
  - `MSG1`: Nova configuração a ser aplicada.

---

Essa documentação detalha as funções do programa, sua aplicação e como utilizá-las. Ela serve como referência para entender melhor o funcionamento do sistema e como as diferentes partes do código interagem entre si.
