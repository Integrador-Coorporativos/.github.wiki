```markdown
# 🛠️ Configuração de Ambiente e Execução

Este guia fornece as instruções necessárias para configurar e executar os serviços do ecossistema **SADT**.

---

## 🏗️ 1. Academic Service (Backend Core)

### Instalação
1. **Clone o repositório:**
   ```bash
   git clone [https://github.com/Integrador-Coorporativos/academic_service.git](https://github.com/Integrador-Coorporativos/academic_service.git)
   cd academic_service

```

2. **Configure o `.env`:**
Crie o arquivo baseado no exemplo abaixo:
```bash
cp .env-example .env

```


**Exemplo de Configuração (`.env`):**
```env
# SPRING JDBC
SPRING_DATASOURCE_URL=jdbc:postgresql://<HOST_DO_BANCO>:<PORTA>/academic_db_data?sslmode=disable
SPRING_DATASOURCE_USERNAME=<USUARIO_DO_BANCO>
SPRING_DATASOURCE_PASSWORD=<SENHA_DO_BANCO>

# KEYCLOAK
KEYCLOAK_CLIENT_SECRET=<CLIENT_SECRET_AQUI>
KEYCLOAK_SERVER_URL=https://<URL_DO_KEYCLOAK>
KEYCLOAK_REALM=ifrn
KEYCLOAK_CLIENT_ID=academic-service-backend

# KEYCLOAK ADMIN
KEYCLOAK_INTERNAL_URL=https://<URL_DO_KEYCLOAK>
KEYCLOAK_ADMIN_REALM=master
KEYCLOAK_ADMIN_CLIENT_ID=admin-cli
KEYCLOAK_ADMIN_USER=<USUARIO_ADMIN>
KEYCLOAK_ADMIN_PASSWORD=<SENHA_ADMIN>

# MINIO
MINIO_SERVER_URL=https://<URL_DO_MINIO>
MINIO_ROOT_USER=<USER_MINIO>
MINIO_ROOT_PASSWORD=<PASSWORD_MINIO>
BUCKET_FILES_NAME=files
BUCKET_IMAGES_NAME=images

# RABBITMQ
RABBITMQ_HOST=<HOST_RABBITMQ>
RABBITMQ_PORT=5672
RABBITMQ_USERNAME=<USER_RABBITMQ>
RABBITMQ_PASSWORD=<PASS_RABBITMQ>

# REDIS
REDIS_HOST=<HOST_REDIS>
REDIS_PORT=6379
REDIS_PASSWORD=<SENHA_REDIS>
REDIS_USER=default

SPRING_SERVER_URL=localhost
SPRING_EXTERNAL_PORT=8085
SPRING_FRONTEND_URL=http://localhost:5173

```

---

### 💻 2. Frontend

A interface é uma aplicação SPA desenvolvida com **React + Vite**.

#### Pré-requisitos

* **Node.js** (Versão 18 ou superior)
* **npm** ou **yarn**

#### Instalação e Execução

1. **Clone o repositório:**
```bash
git clone https://github.com/Integrador-Coorporativos/frontend_sadt.git
cd frontend_sadt

```


2. **Instale as dependências:**
```bash
npm install

```


3. **Configure as Variáveis de Ambiente:**
Crie um arquivo `.env` na raiz do projeto (use o `.env-example` como base):
```bash
cp .env-example .env

```


**Configurações necessárias:**
```env
VITE_API_BASE_URL=https://<URL_DA_SUA_API>
VITE_KEYCLOAK_BASE_URL=https://<URL_DO_KEYCLOAK>
VITE_KEYCLOAK_REALM=ifrn
VITE_KEYCLOAK_CLIENT_ID=class-service
VITE_MINIO_BASE_URL=https://<URL_DO_MINIO>
VITE_MINIO_BUCKET_IMAGES=images

```


4. **Inicie o servidor de desenvolvimento:**
```bash
npm run dev

```


O sistema estará disponível em: [http://localhost:5173]

#### Build para Produção

Para gerar os arquivos estáticos otimizados para deploy:

```bash
npm run build

```

Os arquivos serão gerados na pasta `/dist`.

---

### 💡 Dica de Integração

Para que o Frontend funcione corretamente com o Keycloak e o Backend, certifique-se de que:

* As **Web Origins** e **Valid Redirect URIs** no painel do Keycloak permitam o domínio `http://localhost:5173`.
* O Backend esteja rodando e com o **CORS** habilitado para a URL do Frontend.
