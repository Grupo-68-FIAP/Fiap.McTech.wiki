O projeto FIAP McTech visa desenvolver uma aplicação escalável e de fácil manutenção que facilite a gestão de pedidos e autoatendimento em restaurantes. A arquitetura limpa é uma abordagem aplicada neste projeto útil para organizar e estruturar o código de forma que ele seja escalável, flexível e fácil de manter. A seguir, detalhamos a estrutura do projeto, as camadas envolvidas, alguns entedimentos sobre o uso do .

## Arquitetura

### Requisitos do Negócio
O sistema deve:

* Gerenciar clientes, produtos, pedidos e pagamentos de forma eficiente.
* Ser flexível e escalável para suportar futuras expansões.
* Integrar-se com serviços externos, como o Mercado Pago, para processar pagamentos.
* Manter um código fácil de manter e evoluir, seguindo os princípios da arquitetura limpa.

### Requisitos de Infraestrutura

Para a infraestrutura, optamos por utilizar o Minikube para simular um ambiente Kubernetes localmente. A escolha de Minikube facilita o desenvolvimento e testes locais antes de migrar para um ambiente de produção em nuvens como AKS, EKS ou GKE.

### Camadas do Projeto
O projeto FIAP McTech é dividido em várias camadas, cada uma com uma responsabilidade específica. Essa divisão clara facilita a manutenção e evolução do sistema, além de permitir que diferentes partes do código sejam desenvolvidas e testadas de forma independente. Essas camadas são:

- **Domínio:** Núcleo do projeto com lógica de negócio, incluindo entidades, enums, exceções, interfaces e objetos de valor.
- **Aplicação:** Intermediário entre o domínio e camadas superiores, com controladores e casos de uso.
- **API:** Interface de comunicação com o exterior, gerenciando requisições e módulos de comunicação.
- **Infraestrutura:** Interações com recursos externos, especialmente bancos de dados, incluindo repositórios e contextos de banco de dados.
- **Serviço:** Integrações com serviços externos, como Mercado Pago e gerenciamento de regras.
- **Injeção de Dependência e Registro:** Configuração e registro de dependências e serviços para injeção onde necessário.
- **Testes unitários**: Os testes unitários rigorosos cobrem todas as camadas, garantindo a integridade e confiabilidade do sistema. Exemplos de testes incluem a validação da geração de códigos QR e a verificação das regras de negócio implementadas.

![Arquitetura do Projeto Fiap McTech](https://github.com/user-attachments/assets/a9d9e5e4-46c9-4c6f-9a58-c8dd113d4382)

## Configuração do Projeto em Kubernetes

Como descrito na seção de infraestrutura, optamos por utilizar o Minikube para criar um ambiente Kubernetes local. Para esta configuração, o projeto inclui uma pasta "kubernetes" com arquivos YAML para implantar a aplicação (kubernetes/mctech-api.yml) e o banco de dados (kubernetes/mctech-db.yml).

### Configuração do Banco de Dados

Define volumes persistentes, armazena credenciais criptografadas em `Secrets`, gerencia variáveis com `ConfigMaps`, e utiliza `DeploymentConfig` para criar `pods` com alta disponibilidade e limites de memória e CPU.

### Configuração da API

Usa `Secrets` e `ConfigMaps` para variáveis, puxa a imagem da aplicação do GitHub, define portas de acesso, utiliza probes de Liveness e Readiness, otimiza desempenho com limites de memória e CPU, distribui requisições com Service NodePort, e escala os Pods com HPA conforme a demanda.

## Collection de APIs

A collection completa do Postman está acessível em: [INSERIR O LINK DEPOIS DO MERGE DA DEVELOP].

## Videos sobre a fase 2

[Link dos vídeos sobre a fase 2 do tech challenge](https://www.youtube.com/watch?v=Y3O0PjzQTws&list=PLxK5b_MI0urCaL3w4myZvm3zLuud1efS0&index=1)

## Guia de Execução do Projeto

1. Clone o repositório do projeto. 
2. Inicie o Minikube com o comando `minikube start`. Nesta etapa, lembre-se de ter o Docker Desktop instalado e fazer a instalação do minikube também.
3. Verifique se o pod está disponível com `kubectl get pods`
4. Acesse a pasta kubernetes e execute os arquivos de configuração do banco de dados e da API com os comandos, respectivamente: `kubectl apply -f .\mctech-db.yml` e `kubectl apply -f .\mctech-api.yml`. Aguarde e verifique se os pods estão disponíveis com o comando anterior
5. Agora disponibilizaremos o serviço da aplicação com o comando: `minikube service mctechapi-svc`. A saída do console apresentará um link para acesso à API, na qual os endpoints poderão ser testados e a sua documentação verificada. O link será algo parecido com: `http://127.0.0.1:60399`. Alterar a porta para aquela gerada pelo minikube e adicionar `/swagger` ao fim do endereço. No browser, portanto, deve ficar algo assim: `http://127.0.0.1:60399/swagger`