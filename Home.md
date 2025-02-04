A documentação a seguir foi criada por Marcelo Maurin Martins
Duvidas ou sugestões entre em contato: marcelomaurinmartins@gmail.com


E visa atender e documentar o projeto DOCTOR.

Por se tratar de um trabalho conclusão de curso de Sistemas Biomédicos - FATEC -RP, ainda esta em fase de construção.

Tendo previsão de entrega para 2025, podendo ainda sofrer modificação conforme seu desenvolvimento.


## Entenda o projeto
O doctor é um projeto conforme apresentado, como forma de conceito.
Ele é um equipamento modular, que prova que é possível construir equipamentos modulares, e através de técnicas de programação, permite agregar novas features, sem que haja necessidade de troca total do equipamento.


[![Explicação do projeto](https://img.youtube.com/vi/vHSf_7R83Xo/0.jpg)](https://www.youtube.com/watch?v=vHSf_7R83Xo)

## Divisão lógica dos módulos

O DOCTOR é um trabalho de conclusão do curso de Sistemas Biomédicos. Com o objetivo de validar o conceito de projeto modular de equipamento laboratorial.

Neste conceito, será possível criar módulos independentes, porem integráveis em uma arquitetura robusta e modular, permitindo aproveitar partes do equipamento, agregando novos recursos totalmente intercambiáveis.

## Características 
O Doctor possui 3 grandes etapas:
1) Hardware e Software de Alto Nível
2) Hardware de Transporte
3) Hardware Modular

### Hardware e Software de Alto Nível
Equivalente a um computador, este hardware é gerido por um sistema operacional Linux, em uma arquitetura ARM (RASPBERRY PI 4).
São recursos utilizados:
- Desenvolvimento Lazarus (Free Pascal) para IHM
- Programação APACHE/PHP/WORDPRES
- Banco de Dados MYSQL

São responsábilidades deste módulo:
- Orquestração e configuração da aplicação
- Gestão de Amostras
- Impressões de Etiquetas
- Gestão de Acesso

### Hardware de Transporte
O hardware de transporte, irá permitir pegar a amostra, e transporta-la, executando um script treinado, permitindo assim que um ou mais módulos sejam realizados para realização de um exame.

O módulo de transporte realiza de fato uma receita pré definida, ativando e configurando etapas do equipamento para conclusão e comunicação de diversos equipamentos existentes.
Permite uma complexa programação, associando a diversos hardwares distintos.

### Hardware Modular
É o hardware individual pela realização de apenas um exame ou teste. 
Cada módulo possui um micro controlador, e possui apenas 3 comandos com o mundo externo:
- [CALLMODULO=[NRO]](https://github.com/marcelomaurin/doctor/wiki/Documenta%C3%A7%C3%A3o-dos-Comandos-da-Console#callmodulonro)
- [WAITMODULO=[NRO]](https://github.com/marcelomaurin/doctor/wiki/Documenta%C3%A7%C3%A3o-dos-Comandos-da-Console#waitmodulonro)
- [RETMODULO=[NRO]](https://github.com/marcelomaurin/doctor/wiki/Documenta%C3%A7%C3%A3o-dos-Comandos-da-Console#retmodulonro)


## Conclusão
Através deste equipamento, é apresentado um conceito único, que permite um aproveitamento integrado, onde reduz o custo de aquisição de novos equipamentos, pois permite o aproveitamento de partes comuns. E agregando características a equipamentos já produzidos.
A validação deste conceito, permite o desenvolvimento de um novo tipo de conceito, onde é possível diversos fabricantes conversarem entre sí, desenvolvendo módulos. E aproveitando conceitos, sem a necessidade de construção integral de equipamentos.
Reduzindo drasticamente o custo, e aumentando a produtividade. Tornando a área da saúde mais sustentável e menos dispendiosa.




