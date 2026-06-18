# Webhooks.API — Docker Build & Run Instructions

## Overview

The `Webhooks.API` service is a .NET 10 ASP.NET Core REST API that manages webhook subscriptions and sends notifications to registered endpoints. It depends on **PostgreSQL** for storage and **RabbitMQ** for event bus integration.

---

## Prerequisites

- Docker installed and running
- Access to a PostgreSQL instance
- Access to a RabbitMQ broker
- Access to the Identity API (for JWT validation)

---

## Building the Docker Image

> ⚠️ **Important:** The build context MUST be the **root of the repository** — NOT the `src/Webhooks.API/` subdirectory. All `COPY` paths in the Dockerfile are relative to the repository root.

```bash
# From the root of the repository:
docker build -f src/Webhooks.API/Dockerfile -t webhooks-api .
```

> ❌ **Do NOT run:**
> ```bash
> cd src/Webhooks.API && docker build .
> ```
> This will fail because the Dockerfile's `COPY` paths are relative to the repository root, not the Dockerfile's directory.

---

## Running the Docker Container

```bash
docker run -d \
  --name webhooks-api \
  -p 8080:8080 \
  -e ConnectionStrings__WebHooksDB="Host=<postgres-host>;Database=WebHooksDB;Username=<user>;Password=<password>" \
  -e ConnectionStrings__EventBus="amqp://<user>:<password>@<rabbitmq-host>:5672" \
  -e Identity__Url="http://<identity-api-host>:8080" \
  -e Identity__Audience="webhooks" \
  -e ASPNETCORE_ENVIRONMENT="Production" \
  webhooks-api
```

---

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `ConnectionStrings__WebHooksDB` | ✅ Yes | PostgreSQL connection string for the Webhooks database |
| `ConnectionStrings__EventBus` | ✅ Yes | RabbitMQ AMQP connection string for the event bus |
| `Identity__Url` | ✅ Yes | URL of the Identity API for JWT token validation |
| `Identity__Audience` | No | JWT audience identifier (defaults to `webhooks`) |
| `ASPNETCORE_ENVIRONMENT` | No | ASP.NET Core runtime environment (defaults to `Production`) |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | No | OpenTelemetry OTLP exporter endpoint |

---

## Secret Handling

For production deployments, avoid passing secrets as plain environment variables. Use:

- **ECS**: [AWS Secrets Manager integration with ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html)
- **EKS**: [AWS Secrets Manager with EKS](https://docs.aws.amazon.com/eks/latest/userguide/security-k8s.html) (via Secrets Manager or KMS encryption)

---

## Health Check

The service exposes a health endpoint at:

```
GET http://localhost:8080/health
```

---

## Exposed Ports

| Port | Protocol | Description |
|---|---|---|
| `8080` | HTTP | REST API and health check endpoint |

---

## External Dependencies

| Dependency | Purpose | Required |
|---|---|---|
| PostgreSQL | Webhook subscription storage | ✅ Yes |
| RabbitMQ | Event bus (order status change events) | ✅ Yes |
| Identity API | JWT token validation | ✅ Yes |
