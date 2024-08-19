# Índice da Wiki - PetFlowCloud

Bem-vindo à Wiki do PetFlowCloud! Use os links abaixo para navegar pelas seções principais da documentação.

## **1. Introdução**
- [Home](https://github.com/my-final-project/backend/wiki) - Visão geral do projeto, objetivos e informações básicas.

## **2. Documentações**
- [API REST com JWT - Exemplo de Uso com Postman](https://github.com/my-final-project/backend/wiki/REST-API-with-JWT-%E2%80%90-Usage-Example-with-Postman)

## **3. Arquitetura e Implementação de Funcionalidades**
- [Arquitetura e Implementação de Funcionalidades](https://github.com/my-final-project/backend/wiki/Feature-Architecture-and-Implementation) - Detalhes sobre a arquitetura do sistema e a implementação das funcionalidades.

### **3.1. Microsserviços**
- SchedulingService - Gerenciamento de agendamentos de serviços e consultas veterinárias.
- ProductService - Gerenciamento de produtos, incluindo cadastro, inventário, compras e vendas.
- UserService - CRUD de usuários, gerenciamento de perfis e funções.
- PetService - Gerenciamento das informações dos animais de estimação.
- AuthService - Autenticação e autorização, incluindo a geração e validação de tokens JWT.
- NotificationService - Gerenciamento de notificações como e-mails e confirmações de agendamentos.
- BillingService - Gerenciamento de pagamentos e faturas, especialmente para produtos.
- ReportService - Geração de relatórios sobre atividades do petshop.

### **3.2. Ferramentas do Azure**
- Ferramentas do Azure para Microsserviços - Ferramentas do Azure para orquestrar e conectar microsserviços.
- Ferramentas do Azure para Frontend-Backend - Ferramentas do Azure para gerenciar a comunicação entre frontend e backend.

### **3.3. Configuração e Deploy**
- Deploy em AKS - Configuração de pipelines de CI/CD e deployment em Azure Kubernetes Service.
- Configuração de Mensageria - Integração com Azure Service Bus e Event Grid.
- Segurança e Autenticação - Implementação de segurança e autenticação usando JWT e Azure Key Vault.
- Conexão Frontend-Backend - Configuração de Azure API Management e Azure Front Door.
