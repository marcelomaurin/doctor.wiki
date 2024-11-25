## O que é Hardware e Software de Alto Nível
A melhor definição é um PC (Personal Computer) atrelado aos módulos micro processados.

Nele é possível desenvolver, e customizar programas, pois o mesmo é desenvolvido em LINUX.

E permite o desenvolvimento de aplicações especificas para este fim.

## Qual a configuração deste Hardware?
Utilizamos um RASPBERRY PI com 4 Gb de RAM e SD de 32Gb para armazenamento da aplicação.

## Quais linguagens são utilizadas
Utilizamos diversas linguagens para atender a necessidade de HMI. 

Demos preferencia para PHP/Free Pascal (LAZARUS) e Python.

## Quais funcionalidades são controladas 
O HMI permite as integrações entre o operador e o hardware de baixo nível.
Entre elas:
- Controle de acesso
- Cadastros de amostras
- Configurações
- Comunicação com Hardware

## Relação de Hardwares
- RASPBERRY PI 4 4Gb de RAM
- Tela Touch Screen VGA/USB
- RFID USB
- Impressora Térmica 52Colunas padrão USB/Serial compatível com ESCPOS
- Leitor de Código de Barras USB
- SD 32Gb para armazenamento
- USB Sound Card 
- Microfone de captura 

## Relação software para desenvolvimento
- LAZARUS (FREE PASCAL)
- PYTHON
- APACHE/PHP
- MYSQL
- PHPMYADMIN
- WORDPRES

## Relação de software desenvolvidos.
 - Script Python para captura de voz para texto
 - Script Python para analise de textos de voz para interpretação de comandos.
 - Aplicação HMI para controle de operações e controle de acesso.
 - Scripts BATCH para integração e Start da aplicação.

### Apresentação do Reconhecimento de voz
[![Reconheciemento de Voz](https://img.youtube.com/vi/L8vDIF4LsEg/0.jpg)](https://www.youtube.com/watch?v=L8vDIF4LsEg)


## Comunicação
A comunicação entre o HMI e os módulos e o transporte é feito através de USB.

## Objetivos da comunicação
### HMI e Transporte
A comunicação entre o HMI e o Transporte é para realização das operações e gestão de comandos.

### HMI e Módulos
A comunicação entre o HMI e os demais módulos é por USB Serial, porem é destinado apenas a funções de carga de firmware e debug. Pois todas as comunicações são feitas diretamente pelo transporte para os módulos.



