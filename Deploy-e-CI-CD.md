#  Fluxo de Automação (CI/CD)

Esta página detalha o funcionamento da nossa pipeline de Integração e Entrega Contínua, responsável por garantir a qualidade, segurança e o deploy automático do ecossistema **SADT**.



####  Pipeline de CI/CD (GitHub Actions)

Para garantir a qualidade e a automação, utilizamos **[GitHub Actions](https://github.com/features/actions?locale=pt-BR)**.

1. **Continuous Integration (CI):**
* **Trigger:** Executado a cada `push` ou `pull request` na branch `main`.
* **Build:** O Runner do GitHub faz o build da aplicação (Maven para o backend, Vite para o frontend).
* **Check:** Validação de compilação e testes unitários.


2. **Continuous Deployment (CD):**
* **Webhooks:** Após o sucesso da integração, o GitHub dispara um **Webhook** para o Easypanel.
* **Auto-Redeploy:** O Easypanel puxa a versão mais recente do código, reconstrói o container e faz o *zero-downtime deploy*.

####  Estratégia de Deploy

O deploy do ecossistema SADT é baseado em **Conteinerização** e utiliza o **Easypanel** (PaaS) para orquestração dos serviços.

* **Ambiente de Produção:** Cada serviço possui seu próprio container Docker.
* **Orquestração:** Os containers são gerenciados via **[Easypanel](https://easypanel.io/)**, que automatiza o deploy e a renovação de certificados SSL (HTTPS).
* **Banco de Dados & Middleware:** PostgreSQL, Redis e RabbitMQ são instanciados como serviços gerenciados pela infraestrutura.



---

#### 🔗 Referências e Ferramentas

* **[Documentação do Docker](https://docs.docker.com/)**: Referência para a conteinerização dos serviços.
* **[Easypanel Docs](https://easypanel.io/docs)**: Guia de como os serviços são orquestrados e expostos via HTTPS.
* **[GitHub Actions Workflow Syntax](https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions)**: Referência para a construção da pipeline.


# Interface do EasyPanel
<img width="814" height="539" alt="easypanel" src="https://github.com/user-attachments/assets/e26c5888-a0af-4537-8e05-9eb1d1961d64" />

# Fluxo CI/CD

## Diagrama de Funcionamento

```mermaid
graph TD
    Start[Push ou PR] --> Build[Build e Testes]
    Build --> Java[Setup Java 21]
    Java --> Unit[Testes Unitarios]
    Unit --> Rep[Relatorios]
    Rep --> Choice{Eh Main?}
    
    Choice -- Nao --> EndPR[Fim do PR]
    Choice -- Sim --> Login[Login Docker]
    Login --> Scan[Trivy Scan]
    Scan --> Push[Docker Push]
    Push --> Web[Webhook Easypanel]
    Web --> Deploy[Producao OK]
