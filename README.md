# PetCare Backend — Pipeline CI/CD (Azure DevOps)

> Repositório de referência para avaliação da esteira CI/CD do projeto **PetCare Backend**, desenvolvido com Java 21 + Spring Boot 4.0.3, integrado ao **Azure DevOps Pipelines** e publicado no **Azure App Service**.

---

## 📌 Visão Geral

| Item | Detalhe |
|---|---|
| **Aplicação** | API REST — Backend PetCare |
| **Linguagem** | Java 21 |
| **Framework** | Spring Boot 4.0.3 |
| **Banco de dados** | PostgreSQL 16 |
| **Mensageria** | RabbitMQ 3.13 (vhost: PetCareMQ) |
| **Segurança** | Spring Security + JWT |
| **Pipeline** | Azure DevOps Pipelines (YAML) |
| **Deploy** | Azure App Service (Linux, Java 21) |
| **Branch principal** | `main` |

---

## ⚙️ Pré-requisitos

- Java 21 (JDK)
- Docker e Docker Compose
- Maven (ou usar `./mvnw` incluído)
- Git

---

## 🚀 Execução Local

### 1. Clonar o repositório

```bash
git clone https://RM560512@dev.azure.com/RM560512/PetCare/_git/PetCare
cd PetCare
```

### 2. Configurar variáveis de ambiente

```bash
cp .env.example .env
```

Edite o `.env` com os valores:

```env
SPRING_PROFILES_ACTIVE=dev
DB_URL=jdbc:postgresql://localhost:5432/petcare
DB_USERNAME=petcare
DB_PASSWORD=petcare
DB_DRIVER_CLASS_NAME=org.postgresql.Driver
JWT_SECRET=troque-por-uma-chave-com-pelo-menos-32-caracteres
JWT_EXPIRATION_MINUTES=60
POSTGRES_DB=petcare
POSTGRES_USER=petcare
POSTGRES_PASSWORD=petcare
POSTGRES_PORT=5432
PGADMIN_DEFAULT_EMAIL=admin@petcare.com
PGADMIN_DEFAULT_PASSWORD=admin
PGADMIN_PORT=5050
RABBITMQ_HOST=localhost
```

### 3. Subir infraestrutura Docker

```bash
docker compose up -d postgres rabbitmq
docker compose ps
```

### 4. Executar a aplicação

```bash
./mvnw spring-boot:run
```

API disponível em: **http://localhost:8080**

---

## 🧪 Executar os Testes

```bash
./mvnw clean verify --no-transfer-progress -Dtest=!MyArchitectureTest -DfailIfNoTests=false
```

> Requer containers PostgreSQL + RabbitMQ rodando via Docker.
> Última execução na pipeline: **100% dos testes aprovados** em ~51s.

---

## 🔄 Pipeline CI/CD — Azure DevOps

**Pipeline:** `petcare-alekao.backend-petcare`
**Trigger:** branch `main` — qualquer push dispara automaticamente
**Agent:** `ubuntu-latest` (Microsoft-hosted)

### Steps executados

| # | Step | Tempo médio | Descrição |
|---|---|---|---|
| 1 | Checkout | ~2s | Clona o repositório na branch main |
| 2 | Instalar Java 21 | <1s | Configura JDK 21 no agente |
| 3 | Criar arquivo .env | <1s | Injeta variáveis de ambiente |
| 4 | Subir PostgreSQL e RabbitMQ | ~16s | Sobe containers Docker para testes |
| 5 | Aguardar PostgreSQL saudável | ~3s | Health check antes de prosseguir |
| 6 | Build e testes (Maven) | ~51s | `mvnw clean verify` — compila e testa |
| 7 | Publicar resultados dos testes | ~9s | Publica relatório JUnit no Azure Pipelines |
| 8 | Derrubar containers | ~1s | Remove containers Docker (always) |
| 9 | Gerar JAR | ~4s | `mvnw package -DskipTests` |
| 10 | Deploy Azure App Service | ~36s | Publica .jar via task AzureWebApp@1 |

**Duração total:** ~2min 37s

### Configuração do Deploy (CD)

```yaml
- task: AzureWebApp@1
  displayName: 'Deploy no Azure App Service'
  inputs:
    azureSubscription: 'azure-petcare-connection'
    appType: 'webAppLinux'
    appName: 'petcare-backend-rm560512'
    package: 'target/*.jar'
    runtimeStack: 'JAVA|21-java21'
```

---

## 🌐 Endpoints da API

**Produção:** `https://petcare-backend-rm560512.azurewebsites.net`
**Local:** `http://localhost:8080`

> Endpoints protegidos exigem header: `Authorization: Bearer <token>`

### Autenticação

| Método | Endpoint | Auth |
|---|---|---|
| POST | `/auth/login` | ❌ Público |

### Tutor

| Método | Endpoint | Auth |
|---|---|---|
| POST | `/tutor/create` | ❌ Público |
| GET | `/tutor/{id}` | ✅ Token |
| GET | `/tutor` | ✅ Token |
| PUT | `/tutor/{id}` | ✅ Token |
| DELETE | `/tutor/{id}` | ✅ Token |

### Pet

| Método | Endpoint | Auth |
|---|---|---|
| POST | `/pet/create` | ✅ Token |
| GET | `/pet/{id}` | ✅ Token |
| GET | `/pet` | ✅ Token |
| PUT | `/pet/{id}` | ✅ Token |
| DELETE | `/pet/{id}` | ✅ Token |

### Veterinário

| Método | Endpoint | Auth |
|---|---|---|
| POST | `/veterinarian/create` | ✅ Token |
| GET | `/veterinarian/{id}` | ✅ Token |
| GET | `/veterinarian` | ✅ Token |
| PUT | `/veterinarian/{id}` | ✅ Token |
| DELETE | `/veterinarian/{id}` | ✅ Token |

### Consulta

| Método | Endpoint | Auth |
|---|---|---|
| POST | `/consultation/create` | ✅ Token |
| GET | `/consultation/{id}` | ✅ Token |
| GET | `/consultation` | ✅ Token |
| PUT | `/consultation/{id}` | ✅ Token |
| DELETE | `/consultation/{id}` | ✅ Token |

### Alerta

| Método | Endpoint | Auth |
|---|---|---|
| POST | `/alert/create` | ✅ Token |
| GET | `/alert/{id}` | ✅ Token |

---

## 📋 Scripts JSON — CRUD Completo

### 1. Login (obter token JWT)

```http
POST /auth/login
Content-Type: application/json

{
  "email": "tutor@petcare.com",
  "password": "senha123"
}
```

### 2. Criar Tutor

```http
POST /tutor/create
Content-Type: application/json

{
  "name": "Alessandro da Silva Lira",
  "email": "tutor@petcare.com",
  "cpf": "12345678901",
  "phone": "11999990000",
  "password": "senha123"
}
```

### 3. Atualizar Tutor

```http
PUT /tutor/{id}
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "Alessandro Lira Atualizado",
  "email": "tutor.novo@petcare.com",
  "phone": "11988887777"
}
```

### 4. Criar Pet

```http
POST /pet/create
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "Thor",
  "especie": "Cachorro",
  "race": "Golden Retriever",
  "birthDate": "2021-03-15",
  "weight": 28.5,
  "sex": "MALE",
  "tutor": "<UUID_DO_TUTOR>"
}
```

### 5. Atualizar Pet

```http
PUT /pet/{id}
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "Thor Atualizado",
  "weight": 30.0,
  "race": "Golden Retriever"
}
```

### 6. Criar Veterinário

```http
POST /veterinarian/create
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "Dra. Maria Santos",
  "email": "maria.santos@vet.com",
  "crmv": "SP-12345",
  "phone": "11977776666",
  "password": "senha123"
}
```

### 7. Atualizar Veterinário

```http
PUT /veterinarian/{id}
Authorization: Bearer <token>
Content-Type: application/json

{
  "name": "Dra. Maria Santos Silva",
  "phone": "11966665555"
}
```

### 8. Criar Consulta

```http
POST /consultation/create
Authorization: Bearer <token>
Content-Type: application/json

{
  "petId": "<UUID_DO_PET>",
  "veterinarianId": "<UUID_DO_VETERINARIO>",
  "date": "2026-06-15T10:00:00",
  "reason": "Consulta de rotina e vacinação anual",
  "notes": "Pet em bom estado geral"
}
```

### 9. Atualizar Consulta

```http
PUT /consultation/{id}
Authorization: Bearer <token>
Content-Type: application/json

{
  "date": "2026-06-20T14:00:00",
  "reason": "Retorno pós-vacina",
  "notes": "Sem reações adversas observadas"
}
```

### 10. Criar Alerta

```http
POST /alert/create
Authorization: Bearer <token>
Content-Type: application/json

{
  "petId": "<UUID_DO_PET>",
  "type": "HEALTH",
  "message": "Pet apresentou febre — verificar consulta",
  "severity": "HIGH"
}
```

---

## ✅ Fluxo de Teste Recomendado (passo a passo)

1. **Criar Tutor** → `POST /tutor/create` → salvar o `id` retornado
2. **Login** → `POST /auth/login` → salvar o `token`
3. **Criar Pet** → `POST /pet/create` com `tutorId` + token → salvar `id` do pet
4. **Criar Veterinário** → `POST /veterinarian/create` + token → salvar `id`
5. **Criar Consulta** → `POST /consultation/create` com `petId` + `veterinarianId`
6. **Criar Alerta** → `POST /alert/create` com `petId`
7. **Testar GETs** → buscar cada recurso pelo `id`
8. **Testar PUTs** → atualizar dados de tutor, pet, veterinário e consulta
9. **Testar DELETEs** → remover consulta, pet, veterinário e tutor

---

## 🔗 Links

- **Azure DevOps (Pipeline):** https://dev.azure.com/RM560512/PetCare/_build
- **Azure App Service (Produção):** https://petcare-backend-rm560512.azurewebsites.net
- **RabbitMQ Management (local):** http://localhost:15672 — user: `admin` / senha: `admin`
- **pgAdmin (local):** http://localhost:5050

---

*Projeto — Alessandro da Silva Lira (RM560512) — FIAP 2026*
