Esta seção descreve como o sistema sai do código e chega ao ambiente de produção.

#### 🏗️ Estratégia de Deploy

O deploy do ecossistema SADT é baseado em **Conteinerização** e utiliza o **Easypanel** (PaaS) para orquestração dos serviços.

* **Ambiente de Produção:** Cada serviço possui seu próprio container Docker.
* **Orquestração:** Os containers são gerenciados via Easypanel, que automatiza o deploy e a renovação de certificados SSL (HTTPS).
* **Banco de Dados & Middleware:** PostgreSQL, Redis e RabbitMQ são instanciados como serviços gerenciados pela infraestrutura.

#### 🔄 Pipeline de CI/CD (GitHub Actions)

Para garantir a qualidade e a automação, utilizamos **GitHub Actions**. O fluxo consiste em:

1. **Continuous Integration (CI):**
* **Trigger:** Executado a cada `push` ou `pull request` na branch `main`.
* **Build:** O Runner do GitHub faz o build da aplicação (Maven para o backend, Vite para o frontend).
* **Check:** Validação de compilação e testes unitários.


2. **Continuous Deployment (CD):**
* **Webhooks:** Após o sucesso da integração, o GitHub dispara um **Webhook** para o Easypanel.
* **Auto-Redeploy:** O Easypanel puxa a versão mais recente do código (ou imagem Docker), reconstrói o container e faz o *zero-downtime deploy*.
