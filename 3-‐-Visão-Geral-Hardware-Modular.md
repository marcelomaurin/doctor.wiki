## Visão geral do hardware modular

O hardware modular permite a realização de exames específicos, utilizando amostras apresentadas a ele.
Ao hardware cabe ler a amostra disponibilizada, realizando o exame, e por fim apresentando o laudo final.

Detalhes da realização deste exame são escondidos dos demais módulos, cabendo a este apenas 3 atividades externas, controlaveis.

- Inicio da operação
Onde é informado ao módulo que o mesmo deve realizar o exame da amostra apresentada.

- Aguarda resultado 
Este é perguntado se o exame foi finalizado, tendo sempre um retorno booleano.

- Emite Laudo
Este deve informar o laudo do exame processado. Cabendo a gestão da amostra a outros módulos.

## Comandos de comunicacao
Responsável pela gestão dos Módulos

-- CALLMODULO
**Descrição: Chama execução do Modulo

-- WAITMODULO
**Descrição: Espera a execução do Módulo que será chamado

-- RETMODULO
**Descrição: Retorna o resultado do módulo processado



