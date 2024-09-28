# Justificativa Banco de Dados

## Introdução
O McTech é um sistema de gerenciamento de pedidos para restaurantes, desenvolvido com o objetivo de simplificar e otimizar os processos internos relacionados aos pedidos. Para garantir que o sistema seja eficiente, escalável e capaz de lidar com o fluxo de informações dos restaurantes de diversos portes. Com isso, foi essencial a escolha de uma base de dados relacional robusta, além da modelagem adequada das entidades e relacionamentos necessários para garantir a integridade dos dados e o desempenho das operações. Nesta documentação, abordamos a estrutura do banco de dados, explicando as decisões tomadas durante o processo de modelagem, bem como a escolha do SQL Server como plataforma de banco de dados relacional.

## Escolha do Banco de Dados
O **Microsoft SQL Server** foi escolhido como a plataforma de banco de dados para o McTech por uma série de fatores que o tornam adequado ao cenário proposto:

* Integração nativa com .NET: O sistema McTech foi desenvolvido utilizando a plataforma .NET 6.0, que oferece suporte nativo e altamente otimizado para o SQL Server, garantindo que as operações de leitura e escrita no banco sejam realizadas de forma eficiente.

* Capacidade de Escalabilidade e Desempenho: O SQL Server é amplamente reconhecido por sua capacidade de lidar com grandes volumes de dados e operações concorrentes, o que é fundamental para sistemas de gerenciamento de pedidos que podem crescer com o tempo, conforme o restaurante expande suas operações ou abre novas filiais.

* Recursos de Segurança: O SQL Server oferece um conjunto robusto de ferramentas de segurança, incluindo criptografia em nível de banco e auditorias, o que é importante para proteger dados sensíveis dos clientes, como informações pessoais e detalhes de pedidos.

## Modelagem de Dados e Melhorias
Para modelar o banco de dados, utilizamos o conceito de entidades e relacionamentos. O objetivo foi criar uma estrutura que reflita corretamente as funcionalidades principais do sistema, como o gerenciamento de produtos, identificação de clientes e processamento de pedidos. Abaixo estão as principais entidades e suas relações:

![MER do Fiap McTech](https://github.com/Grupo-68-FIAP/Fiap.McTech/blob/feature/ajustes-fase3/mer-fiap-mctech.jpg)

- Entidade Client (Clientes):
Atributos: CPF, Nome, E-mail, Telefone.
Justificativa: A identificação do cliente via CPF é essencial para garantir a autenticidade e evitar duplicidade de registros. Além disso, informações como nome e e-mail são obrigatórias para a comunicação com o cliente.

Entidade Products (Produtos):
Atributos: ID do Produto (PK), Nome, Descrição, Preço, Categoria.
Justificativa: Cada produto no sistema deve ter um identificador único, além de informações essenciais para que seja corretamente exibido e filtrado pelos clientes. A categorização facilita a navegação pelos produtos.

- Entidade Order (Pedido):

Atributos: ID do Pedido (PK), Data, Status, Total.
Relacionamentos: Um pedido está associado a um cliente e a uma lista de produtos.
Justificativa: A tabela de pedidos é a chave do sistema, armazenando o histórico de transações e permitindo que os administradores rastreiem as operações de forma eficiente. O relacionamento com a tabela de produtos é necessário para identificar quais itens compõem cada pedido.

- Tabela de OrderItems (Produtos do Pedido):

Atributos: ID do Pedido, ID do Produto, Quantidade.
Justificativa: Esta tabela serve para modelar o relacionamento muitos para muitos entre pedidos e produtos, permitindo que um pedido contenha vários produtos, e que cada produto possa ser parte de diversos pedidos.


## Justificativa da Escolha pela Arquitetura Relacional

Optar por um banco de dados relacional, como o SQL Server, é a escolha mais adequada para o sistema do Fiap McTech, considerando os requisitos de integridade e consistência das informações que o sistema deve garantir. Diferentemente de bases de dados NoSQL, que priorizam flexibilidade e escalabilidade horizontal, o sistema relacional oferece controle rigoroso sobre transações e a integridade referencial entre os dados.

Ademais, a escolha do SQL Server também foi motivada pelo suporte nativo a práticas de segurança, backups automáticos e facilidade de integração com ambientes .NET, o que simplifica o desenvolvimento, testes e manutenção do sistema como um todo.

## Conclusão

O desenvolvimento do sistema McTech exigiu uma modelagem cuidadosa do banco de dados, e a escolha do Microsoft SQL Server como solução de armazenamento se mostrou a melhor opção para garantir integridade, segurança e escalabilidade. A modelagem proposta respeita os princípios de design de banco de dados relacional, assegurando que o sistema possa crescer e lidar com o aumento de volume de dados sem perder desempenho ou qualidade nas operações de negócio.