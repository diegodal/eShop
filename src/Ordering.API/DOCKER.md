# Ordering.API — Docker Build & Run Instructions

## Overview
The Ordering API is a .NET 10 ASP.NET Core Web API that manages orders. It requires a PostgreSQL database and a RabbitMQ event bus to operate.

## Prerequisites
- Docker installed and running
- Access to a PostgreSQL instance
- Access to a RabbitMQ broker

## Build

> ⚠️ **Important:** The build context MUST be the **root of the repository**, not the `src/Ordering.API/` subdirectory. All `COPY` paths in the Dockerfile are relative to the repository root.

```bash
# From the root of the repository:
docker build -f src/Ordering.API/Dockerfile -t ordering-api .
```

> ❌ Running `cd src/Ordering.API && docker build .` will **fail** because the Dockerfile's COPY paths are relative to the repository root, not the Dockerfile's directory.

## Run

```bash
docker run -d \
  -p 8080:8080 \
  -e ConnectionStrings__OrderingDB="Host=<postgres-host>;Database=OrderingDB;Username=postgres;Password=<password>" \
  -e ConnectionStrings__EventBus="amqp://<rabbitmq-host>" \
  -e Identity__Url="http://<identity-api-host>" \
  --name ordering-api \
  ordering-api
```

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `ConnectionStrings__OrderingDB` | ✅ Yes | PostgreSQL connection string for the Ordering database |
| `ConnectionStrings__EventBus` | ✅ Yes | RabbitMQ AMQP connection string for the event bus |
| `Identity__Url` | ✅ Yes | URL of the Identity API for JWT authentication |
| `Identity__Audience` | No | JWT audience identifier (default: `orders`) |
| `ASPNETCORE_ENVIRONMENT` | No | Runtime environment (default: `Production`) |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | No | OpenTelemetry OTLP exporter endpoint |

## Ports

| Port | Protocol | Description |
|---|---|---|
| `8080` | HTTP | REST API for order management |

## Health Check

The service exposes a health endpoint at `GET /health` (HTTP 200 when healthy).

## Secret Handling

For production deployments, manage secrets using:
- **ECS**: [AWS Secrets Manager integration with ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html)
- **EKS**: [AWS Secrets Manager or KMS encryption with EKS](https://docs.aws.amazon.com/eks/latest/userguide/security-k8s.html)

Do **not** pass secrets as plain environment variables in production.
