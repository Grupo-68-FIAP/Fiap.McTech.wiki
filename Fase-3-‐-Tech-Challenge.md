# Organização dos Repositórios
Nesta terceira fase o projeto desenvolvido até o momento foi organizado em novos repositórios, onde cada novo repositório se torna responsável por uma área de entrega (WebAPI, Infra, DB, Lambda Function). Segue abaixo a relação dos projetos:
1. [Lambda Function](https://github.com/Grupo-68-FIAP/Fiap.McTech.Lambda.Infra): Responsável por cadastrar os clientes assim que houver um registro no Cognito
2. [McTech - API](https://github.com/Grupo-68-FIAP/Fiap.McTech): Aplicação (backend) escrita em dotnet 6
3. [API Infra](https://github.com/Grupo-68-FIAP/Fiap.McTech.Api.Infra): Repositório para a infraestrutura como código da API para o projeto Fiap.McTech. Contempla também os serviços como API Gateway + Proxy e Cognito.
4. [DB Infra](https://github.com/Grupo-68-FIAP/Fiap.McTech.Db.Infra): Repositório para a infraestrutura como código da base de dados para o projeto Fiap.McTech

# Arquitetura
A arquitetura se encontra na AWS e contempla todos os entregáveis para a fase 03 do projeto. Todos os códigos do Terraform foram desenvolvidos utilizando a conta AWS Academy, cuja conta possuí certas limitações, como por exemplo: [Terraform/Modules](https://developer.hashicorp.com/terraform/language/modules).

![Arquitetura Fase 03](https://github.com/Grupo-68-FIAP/Fiap.McTech/blob/master/pos-fiap-fase03-arquitetura.jpg)

# Justificativa Banco de Dados

## Introdução
O McTech é um sistema de gerenciamento de pedidos para restaurantes, desenvolvido com o objetivo de simplificar e otimizar os processos internos relacionados aos pedidos. Para garantir que o sistema seja eficiente, escalável e capaz de lidar com o fluxo de informações dos restaurantes de diversos portes. Com isso, foi essencial a escolha de uma base de dados relacional robusta, além da modelagem adequada das entidades e relacionamentos necessários para garantir a integridade dos dados e o desempenho das operações. Nesta documentação, abordamos a estrutura do banco de dados, explicando as decisões tomadas durante o processo de modelagem, bem como a escolha do SQL Server como plataforma de banco de dados relacional.

## Escolha do Banco de Dados
O **Microsoft SQL Server** foi escolhido como a plataforma de banco de dados para o McTech por uma série de fatores que o tornam adequado ao cenário proposto:

* Integração nativa com .NET: O sistema McTech foi desenvolvido utilizando a plataforma .NET 6.0, que** oferece suporte nativo e altamente otimizado para o SQL Server**, garantindo que as operações de leitura e escrita no banco sejam realizadas de forma eficiente.

* Capacidade de Escalabilidade e Desempenho: O SQL Server é amplamente reconhecido por sua capacidade de lidar com grandes volumes de dados e operações concorrentes, o que é fundamental para sistemas de gerenciamento de pedidos que podem crescer com o tempo, conforme o restaurante expande suas operações ou abre novas filiais.

* Recursos de Segurança: O SQL Server oferece um conjunto robusto de ferramentas de segurança, incluindo criptografia em nível de banco e auditorias, o que é importante para proteger dados sensíveis dos clientes, como informações pessoais e detalhes de pedidos.

## Modelagem de Dados e Melhorias
Para modelar o banco de dados, utilizamos o conceito de entidades e relacionamentos. O objetivo foi criar uma estrutura que reflita corretamente as funcionalidades principais do sistema, como o gerenciamento de produtos, identificação de clientes e processamento de pedidos. Abaixo estão as principais entidades e suas relações:

1. **Products (Products)**: Representa os produtos oferecidos, com atributos como Name, Value, Description, Image, Category e timestamps (CreatedDate, UpdatedDate). A relação primária é com OrderItems e CartItems.
2. **Clients (Clients)**: Armazena informações dos clientes, como Name, Cpf, Email, com timestamps. Está relacionada diretamente com Orders, CartClients e Payments.
3. **Orders (Pedidos)**: Representa um pedido, com o total (TotalAmount) e seu status (Status). Está relacionado a OrderItems e com Clients, mas não obrigatoriamente.
4. **OrderItems (Itens do Pedido)**: Conecta um produto a um pedido, com atributos como ProductName, Price, Quantity.
5. **CartClients (Carrinho)**: Representa o carrinho de compras de um cliente antes de finalizar o pedido. O carrinho possui um valor total (allValue) e relaciona-se com os CartItems, Clients (mas não obrigatório) e Order, quando pago.
6. **CartItems (Itens do Carrinho)**: Relaciona produtos ao carrinho de clientes, com a quantidade e os timestamps de criação/atualização.
7. **Payments (Pagamentos)**: Relaciona um cliente e pedido ao pagamento, com informações como Method, Status, Notes, BillingName, BillingCnpj, entre outros.

![MER do Fiap McTech](https://github.com/Grupo-68-FIAP/Fiap.McTech/blob/feature/ajustes-fase3/mer-fiap-mctech.jpg)

## Justificativa da Escolha pela Arquitetura Relacional

Optar por um banco de dados relacional, como o SQL Server, é a escolha mais adequada para o sistema do Fiap McTech, considerando os requisitos de **integridade e consistência** das informações que o sistema deve garantir. Diferentemente de bases de dados NoSQL, que priorizam flexibilidade e escalabilidade horizontal, o sistema relacional oferece controle rigoroso sobre transações e a integridade referencial entre os dados.

Ademais, a escolha do SQL Server também foi motivada pelo suporte nativo a práticas de segurança, backups automáticos e facilidade de integração com ambientes .NET, o que simplifica o desenvolvimento, testes e manutenção do sistema como um todo.

## Conclusão

O desenvolvimento do sistema McTech exigiu uma modelagem cuidadosa do banco de dados, e a escolha do Microsoft SQL Server como solução de armazenamento se mostrou a melhor opção para garantir integridade, segurança e escalabilidade. A modelagem proposta respeita os princípios de design de banco de dados relacional, assegurando que o sistema possa crescer e lidar com o aumento de volume de dados sem perder desempenho ou qualidade nas operações de negócio.

# Vídeo da Arquitetura
Vídeo de apresentação da solução entregue na fase 03: https://www.youtube.com/watch?v=W7o6Jsb2EgE