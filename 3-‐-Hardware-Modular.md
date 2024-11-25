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

## Vídeo
`<iframe width="478" height="849" src="https://www.youtube.com/embed/j2v38-neGK8" title="Movimentação de módulo arduíno Projeto doctor." frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share" referrerpolicy="strict-origin-when-cross-origin" allowfullscreen></iframe>`

## Quais módulos são permitidos? 
Não há restrição sobre o tipo de exame, que seja possível de ser realizado.

## Módulo de PH

### Lista de componentes 
Para a construção do módulo de PH são utilizadas:
- Arduino NANO
- Shield Nano
- Módulo de PH para arduino.
- Módulo de controle de motor de passo
- Motor de passo NEMA 17
- 1 x FIM de Curso
- Peças para construção de CNC
- Peças impressas em impressora 3D (ABS/PLA)
Como o sistema é flexível, em teoria qualquer tipo de exame poderia ser incluído.

## Comandos de comunicação
Responsável pela gestão dos Módulos

- CALLMODULO
**Descrição: Chama execução do Modulo

- WAITMODULO
**Descrição: Espera a execução do Módulo que será chamado

- RETMODULO
**Descrição: Retorna o resultado do módulo processado

## Operações externas
Detalhes de calibração do módulo, bem como parametrização devem ser feitos externamente a comunicação basica.
Para tanto é permitido que cada módulo possua uma conexão independente com o HMI. Permitindo que este seja carregado uma aplicação especifica para sua configuração e calibração.


## Comunicação Entre Transporte e Módulo
A comunicação se dá através de serial, onde o módulo de transporte é mestre.
O módulo de transporte envia o comando ao módulo e aguarda sua conclusão.

