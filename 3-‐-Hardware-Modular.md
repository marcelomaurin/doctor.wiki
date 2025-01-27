# Documentação do Módulo de PH do Projeto Doctor

## Visão Geral

O hardware modular permite a realização de exames específicos utilizando amostras apresentadas a ele. O módulo é responsável por:
- Ler a amostra disponibilizada;
- Realizar o exame;
- Apresentar o laudo final.

As operações externas se limitam às seguintes atividades:
1. **Início da Operação:** Informar ao módulo que ele deve realizar o exame da amostra apresentada.
2. **Aguardar Resultado:** Verificar se o exame foi finalizado (retorno booleano).
3. **Emitir Laudo:** Retornar o laudo do exame processado.

### Comunicação Entre Transporte e Módulo
A comunicação entre o módulo de transporte e o módulo de PH ocorre via serial, onde o módulo de transporte atua como mestre. Este envia comandos ao módulo e aguarda a conclusão para tomar ações subsequentes.

---

## Componentes do Módulo de PH

### Lista de Componentes
- **Arduino Nano**
- **Shield Nano**
- **Módulo de PH**
- **Módulo de Controle de Motor de Passo**
- **Motor de Passo NEMA 17**
- **Fim de Curso (1 unidade)**
- **Peças para Construção de CNC**
- **Peças Impressas em Impressora 3D (ABS/PLA)**

O sistema é flexível, permitindo a inclusão de outros exames que possam ser realizados em hardware similar.

---

## Comandos Disponíveis
Abaixo estão listados os comandos implementados no módulo de PH, juntamente com suas descrições e exemplos de uso.

### Comandos Básicos

#### CALLMODULO
- **Descrição:** Inicia a execução do módulo.
- **Exemplo:** `CALLMODULO`

#### WAITMODULO
- **Descrição:** Verifica se o exame foi finalizado.
- **Retorno:** `ATIVO` ou `INATIVO`.
- **Exemplo:** `WAITMODULO`

#### RETMODULO
- **Descrição:** Retorna o laudo do exame processado.
- **Exemplo:** `RETMODULO`

---

## Comandos de Movimentação

### MOVERDIR
- **Descrição:** Move o motor para a direita.
- **Exemplo:** `MOVERDIR`

### MOVERLONGDIR
- **Descrição:** Move o motor longamente para a direita.
- **Exemplo:** `MOVERLONGDIR`

### MOVERESQ
- **Descrição:** Move o motor para a esquerda.
- **Exemplo:** `MOVERESQ`

### MOVERLONGESQ
- **Descrição:** Move o motor longamente para a esquerda.
- **Exemplo:** `MOVERLONGESQ`

### MOVERFIMCURSOESQ
- **Descrição:** Move o motor até o fim de curso à esquerda.
- **Exemplo:** `MOVERFIMCURSOESQ`

### RETCARRO
- **Descrição:** Retorna o carro ao ponto inicial.
- **Exemplo:** `RETCARRO`

---

## Comandos de Leitura

### LEITURA_PH
- **Descrição:** Exibe o valor de pH atual.
- **Exemplo:** `LEITURA_PH`

### LEITURA_TEMP
- **Descrição:** Exibe a temperatura atual.
- **Exemplo:** `LEITURA_TEMP`

### ATIVA_PH
- **Descrição:** Ativa a leitura contínua de pH.
- **Exemplo:** `ATIVA_PH`

### DESATIVA_PH
- **Descrição:** Desativa a leitura contínua de pH.
- **Exemplo:** `DESATIVA_PH`

---

## Comandos de Calibração

### CALIBRAR
- **Descrição:** Inicia a calibração geral do sistema.
- **Exemplo:** `CALIBRAR`

### CALIBRARPH4
- **Descrição:** Inicia a calibração com solução de pH 4.
- **Exemplo:** `CALIBRARPH4`

### CALIBRARPH7
- **Descrição:** Inicia a calibração com solução de pH 7.
- **Exemplo:** `CALIBRARPH7`

### CALIBRARPH10
- **Descrição:** Inicia a calibração com solução de pH 10.
- **Exemplo:** `CALIBRARPH10`

---

## Comandos de Processo

### ENXAGUE
- **Descrição:** Inicia o processo de enxágue do sistema.
- **Exemplo:** `ENXAGUE`

---

## Observações
1. **Criação de Receitas:**
   - Combine comandos sequencialmente para criar processos específicos.
   - Exemplo de receita básica para análise:
     ```
     CALLMODULO
     WAITMODULO
     RETMODULO
     ```

2. **Movimentação Segura:** Sempre verifique o estado do fim de curso antes de movimentar o motor para evitar danos ao sistema.

3. **Calibração:** Realize a calibração regularmente para garantir a precisão das leituras de pH e temperatura.

---

## Operações Externas

### Configuração e Parametrização
Cada módulo pode ser configurado e calibrado individualmente através de sua conexão independente com o HMI. Isso permite o carregamento de uma aplicação específica para ajustes detalhados.

---

## Recursos Adicionais
- [Vídeo demonstrativo: Movimentação de módulo Arduino Projeto Doctor](https://www.youtube.com/watch?v=j2v38-neGK8)