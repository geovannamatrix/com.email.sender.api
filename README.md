<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:5B0E91,50:B13FD8,100:FF5FA2&height=160&section=header&text=Email%20Sender%20API&fontSize=40&fontColor=ffffff&fontAlignY=38&desc=Envio%20de%20e-mails%20transacionais%20com%20Spring%20Boot&descSize=16&descAlignY=60" width="100%" alt="Email Sender API"/>

![Java](https://img.shields.io/badge/Java-17-8A2BE2?style=for-the-badge&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.2-B13FD8?style=for-the-badge&logo=springboot&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-multi--m%C3%B3dulo-FF5FA2?style=for-the-badge&logo=apachemaven&logoColor=white)
![Swagger](https://img.shields.io/badge/OpenAPI-Swagger-C2185B?style=for-the-badge&logo=swagger&logoColor=white)

</div>

API REST para **envio de e-mails transacionais em HTML** via SMTP. O primeiro caso de uso é o **e-mail de recuperação de senha**: a API recebe o destinatário, o assunto e um token, preenche um template HTML e envia a mensagem.

Ela foi criada para ser reaproveitada por outros sistemas. O [Empório Sabor Real](https://github.com/Projeto-Integrador-DRP14-PJI110/emporio.sabor.real.api), projeto integrador da Univesp, usa esta API (via OpenFeign) para enviar a senha temporária aos usuários.

---

## 📑 Sumário

- [Stack](#-stack)
- [Arquitetura](#-arquitetura)
- [Endpoint](#-endpoint)
- [Como executar](#-como-executar)
- [Configuração](#%EF%B8%8F-configura%C3%A7%C3%A3o)
- [Estrutura de pastas](#-estrutura-de-pastas)

---

## 🧰 Stack

| Item | Tecnologia |
|---|---|
| Linguagem | Java 17 |
| Framework | Spring Boot 3.2 (Web, Validation, Mail) |
| Envio de e-mail | Jakarta Mail · `JavaMailSender` · SMTP com STARTTLS |
| Mapeamento | MapStruct |
| Boilerplate | Lombok |
| Documentação | springdoc-openapi (Swagger UI) |
| Build | Maven multi-módulo |

---

## 🏛️ Arquitetura

O projeto é dividido em módulos Maven, separando regra de negócio, camada web e inicialização:

```mermaid
flowchart LR
    C([Cliente / outro sistema]) -->|POST /v1/recovery-mail| A[application<br/>controller · DTO · mapper]
    A --> D[domain<br/>serviços · template HTML]
    D -->|SMTP + STARTTLS| S[(Servidor de e-mail)]
    E[email-sender-api<br/>Application · Swagger · CORS] -.inicializa.-> A

    classDef roxo fill:#5B0E91,stroke:#B13FD8,color:#fff
    classDef rosa fill:#FF5FA2,stroke:#C2185B,color:#fff
    class A,D,E roxo
    class C,S rosa
```

| Módulo | Responsabilidade |
|---|---|
| `domain` | Serviços de envio (`MailService`, `RecoveryMailService`), propriedades de SMTP e o template `recovery-mail-template.html` |
| `application` | Controller REST, DTO de entrada e mapper MapStruct |
| `infrastructure` | Reservado para integrações externas |
| `email-sender-api` | Classe principal, configuração de CORS e do Swagger, arquivos `application*.yaml` |

---

## 🔌 Endpoint

Base: `http://localhost:8080/api`

### `POST /v1/recovery-mail`

Envia o e-mail de recuperação de senha. O `token` substitui o marcador `{{TOKEN_AQUI}}` do template, e o link de redefinição vem da propriedade `spring.mail.url.recovery`.

```json
{
  "email": "usuaria@exemplo.com",
  "subject": "Recuperação de senha",
  "token": "A1B2C3"
}
```

| Status | Significado |
|---|---|
| `200` | E-mail enviado |
| `400` | Dados inválidos |
| `500` | Falha ao enviar |

A documentação interativa fica em **`/api/swagger-ui/index.html`**.

---

## 🚀 Como executar

**Pré-requisitos:** Java 17 e Maven 3.9+ (ou a IDE de sua preferência).

```bash
# 1. Clone o repositório
git clone https://github.com/geovannamatrix/com.email.sender.api.git
cd com.email.sender.api

# 2. Defina as credenciais SMTP
export EMAIL_USERNAME="seu-email@gmail.com"
export EMAIL_PASSWORD="sua-senha-de-app"
export RECOVERY_URL="http://localhost:3000/redefinir-senha"

# 3. Compile e suba a aplicação
mvn clean install
mvn -pl email-sender-api spring-boot:run
```

> 💡 Com Gmail, use uma **senha de app** (Conta Google → Segurança → Senhas de app), nunca a senha principal da conta.

---

## ⚙️ Configuração

| Variável | Descrição | Padrão |
|---|---|---|
| `SERVER_PORT` | Porta HTTP | `8080` |
| `EMAIL_USERNAME` | Usuário SMTP (remetente) | — |
| `EMAIL_PASSWORD` | Senha do usuário SMTP | — |
| `RECOVERY_URL` | Link de redefinição de senha inserido no e-mail | URL local |

O servidor SMTP padrão é `smtp.gmail.com:587`, com autenticação e STARTTLS ativos. Para trocar, edite `spring.mail.*` em `email-sender-api/src/main/resources/application.yaml`.

---

## 📁 Estrutura de pastas

```text
com.email.sender.api/
├── application/        → controller, DTO e mapper
├── domain/             → serviços de e-mail e template HTML
├── infrastructure/     → integrações externas
├── email-sender-api/   → bootstrap, Swagger, CORS e application.yaml
└── pom.xml             → POM pai (Spring Boot 3.2 · Java 17)
```

---

<div align="center">

Feito com 💜 por [Geovanna Duarte](https://www.linkedin.com/in/geovannaduarte/)

</div>
