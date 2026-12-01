# order-platform

[![auth-service CI](https://github.com/rodvpx/order-platform/actions/workflows/auth-service-ci.yml/badge.svg)](https://github.com/rodvpx/order-platform/actions/workflows/auth-service-ci.yml)
[![product-service CI](https://github.com/rodvpx/order-platform/actions/workflows/product-service-ci.yml/badge.svg)](https://github.com/rodvpx/order-platform/actions/workflows/product-service-ci.yml)

Sistema de pedidos construído como microsserviços em **Java 21**. Projeto de portfólio para estudar e demonstrar integração entre serviços: REST, gRPC, mensageria e autenticação com JWT.

## Arquitetura

```mermaid
flowchart LR
    C[Cliente] --> G[api-gateway<br/>valida JWT]
    G --> A[auth-service]
    G --> O[order-service]
    O -- gRPC --> P[product-service]
    O -- REST --> V[ViaCEP]
    O -- PedidoCriado --> Q[(RabbitMQ)]
    Q --> N[notification-service]
    N --> M[(MongoDB)]
```

- **REST:** borda do sistema e API externa
- **gRPC:** comunicação interna síncrona (estoque)
- **RabbitMQ:** fluxo assíncrono (evento `PedidoCriado`)
- Cada serviço tem o seu próprio banco (database per service)

## Serviços

| Serviço | Stack | Porta | Status |
|---|---|---|---|
| auth-service | Spring Boot, PostgreSQL, JWT | 8080 | Concluído (v1) |
| product-service | Spring Boot, PostgreSQL, gRPC | 8081 | Em andamento |
| order-service | Spring Boot, PostgreSQL, RabbitMQ | — | Planejado |
| notification-service | Quarkus, MongoDB, RabbitMQ | — | Planejado |
| api-gateway | Spring Cloud Gateway | — | Planejado |

## Tecnologias

Java 21, Spring Boot, Quarkus, Spring Data JPA, Flyway, gRPC, RabbitMQ, PostgreSQL, MongoDB, JWT, Docker, Docker Compose, JUnit 5, Mockito, Testcontainers, GitHub Actions.

## Estrutura do repositório

```
order-platform/
├── .github/workflows/    # CI dos serviços
├── auth-service/
├── product-service/
├── .env.example
├── docker-compose.yml    # auth-service + product-service + bancos
└── README.md
```

Os demais serviços serão adicionados conforme o roadmap.

## Como rodar

Pré-requisitos: Docker com Docker Compose. O Compose da raiz sobe os dois serviços e os bancos. Ele **não ocupa a porta 5432**, então o container de PostgreSQL usado no desenvolvimento local do product-service continua funcionando normalmente.

```bash
cp .env.example .env
# edite .env e troque senhas e segredos
docker compose up --build
```

| Recurso | URL |
| --- | --- |
| auth-service | `http://localhost:8080` |
| Swagger do auth | `http://localhost:8080/swagger-ui.html` |
| product-service | `http://localhost:8081` |
| Swagger do product | `http://localhost:8081/swagger-ui.html` |
| PostgreSQL do auth | `localhost:5433` |
| PostgreSQL do product | `localhost:5434` |

As portas do host podem ser alteradas no `.env` (`AUTH_PORT`, `PRODUCT_PORT`, `AUTH_DB_PORT`, `PRODUCT_DB_PORT`). Para subir apenas um serviço:

```bash
docker compose up --build product-service
```

Para subir apenas os bancos:

```bash
docker compose up -d postgres-auth postgres-product
```

Durante o desenvolvimento local do product-service, o fluxo continua sendo rodar a aplicação na IDE com o seu container de PostgreSQL na `5432` e o `product-service/.env` próprio do serviço. O Compose da raiz usa uma rede interna e um banco separado na `5434`.

Para encerrar:

```bash
docker compose down
```

Use `docker compose down -v` para remover também os volumes dos bancos.

## Convenções

Todos os serviços seguem o mesmo padrão: arquitetura em camadas, DTOs como records, erros em ProblemDetail (RFC 7807), Flyway, testes com Testcontainers e Conventional Commits.

## Roadmap

- [x] auth-service
- [ ] product-service
- [ ] order-service
- [ ] notification-service
- [ ] api-gateway
- [x] Docker Compose único e CI por serviço
- [ ] Kubernetes (nível básico) e OAuth2

## Autor

Feito por [rodvpx](https://github.com/rodvpx).
