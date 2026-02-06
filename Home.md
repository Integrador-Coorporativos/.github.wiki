# 📚 SADT Wiki

Bem-vindo à documentação oficial do **Sistema de Apoio ao Desempenho e Turmas (SADT)**. 
Aqui você encontrará todos os detalhes sobre a construção, funcionamento e monitoramento do nosso ecossistema.

---

## 🧭 Índice de Navegação

### 🏁 Início
* [Visão Geral](https://github.com/Integrador-Coorporativos/.github/wiki/Vis%C3%A3o-Geral) - Motivações, escopo e autores.
* [Histórias de Usuário](https://github.com/Integrador-Coorporativos/.github/wiki/Hist%C3%B3rias-de-Usu%C3%A1rio) - Requisitos sob a ótica do usuário.
* [Caso de Uso](https://github.com/Integrador-Coorporativos/.github/wiki/Caso-de-Uso) - Fluxos principais do sistema.

### 🏗️ Arquitetura e Engenharia
* [Arquitetura](https://github.com/Integrador-Coorporativos/.github/wiki/Arquitetura) - Desenho da solução e tecnologias.
* [Endpoints](https://github.com/Integrador-Coorporativos/.github/wiki/Endpoints) - Mapa da API e documentação OpenAPI.
* [Configuração de Ambiente](https://github.com/Integrador-Coorporativos/.github/wiki/Configura%C3%A7%C3%A3o-de-Ambiente) - Guia para rodar o projeto localmente.

### 🚀 DevOps e Operação
* [Deploy e CI CD](https://github.com/Integrador-Coorporativos/.github/wiki/Deploy-e-CI-CD) - Pipeline de automação e deploy no Easypanel.
* [Auditoria, Logging e Backup](https://github.com/Integrador-Coorporativos/.github/wiki/Auditoria,-Logging-e-Backup) - Rastreabilidade e segurança dos dados.
* [Observabilidade e Monitoramento](https://github.com/Integrador-Coorporativos/.github/wiki/Observabilidade-e-Monitoramento) - Painéis Grafana, Prometheus e Faro.

---
> **Dica:** Se estiver acessando pela primeira vez, comece pela página de [[Visão Geral]].

## 🛠️ Stack Tecnológica

O projeto foi construído utilizando tecnologias modernas para garantir escalabilidade e segurança:

* **Frontend:** React, Vite, Tailwind CSS.
* **Backend:** Java 21, Spring Boot 3, Hibernate Envers (Auditoria).
* **Segurança:** Keycloak (SSO/IAM).
* **Mensageria:** RabbitMQ.
* **Banco de Dados:** PostgreSQL, Redis (Cache).
* **Infraestrutura:** Docker, Easypanel, MinIO (Object Storage).
* **Observabilidade:** Prometheus, Grafana, Grafana Faro (RUM).
* **Qualidade e Testes:** * **Backend:** JUnit 5, Mockito.
    * **Integração:** Testcontainers (para subir instâncias reais de Postgres/RabbitMQ nos testes).
    * **Relatórios:** Jacoco (Cobertura de código).