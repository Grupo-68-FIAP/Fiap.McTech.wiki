# Usando a arquitetura de microsserviços

O projeto McTech foi projetado inicialmente como um monolito para centralizar todos os serviços relacionados. No entanto, para atender melhor aos requisitos de escalabilidade e independência de deploy, ele foi reestruturado em microsserviços. Essa divisão permite que domínios específicos, como pagamentos, pedidos e carrinho, sejam desenvolvidos, escalados e mantidos de forma independente. Cada microsserviço utiliza a tecnologia mais adequada às suas necessidades: dois deles continuam com SQL Server para persistência relacional, enquanto o serviço de carrinho usa Redis, otimizando operações frequentes e de curto prazo, como armazenamento e recuperação de itens. A transição para esta arquitetura traz benefícios como maior modularidade, flexibilidade tecnológica e uma experiência aprimorada para o usuário final.

## Respositórios dos microsserviços

* [Payments](https://github.com/Grupo-68-FIAP/Fiap.McTech.Payments)
* [Orders](https://github.com/Grupo-68-FIAP/Fiap.McTech.Orders)
* [Cart](https://github.com/Grupo-68-FIAP/Fiap.McTech.Cart)

![arquitetura-microsservicos-projeto-fiap-mctech](https://github.com/Grupo-68-FIAP/Fiap.McTech/blob/master/microsservicos.png)


