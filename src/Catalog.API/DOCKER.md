# Catalog.API — Docker Build & Run Instructions

## Overview

The Catalog.API is an ASP.NET Core (.NET 10) REST Web API that manages the eShop product catalog (items, brands, types). It requires a PostgreSQL database and a RabbitMQ event bus to operate.

## Prerequisites

- Docker installed and running
- Access to a PostgreSQL instance
- Access to a RabbitMQ broker

## Building the Image

> ⚠️ **Important:** The build context MUST be the **root of the repository**, NOT the `src/Catalog.API/` directory. All `COPY` paths in the Dockerfile are relative to the repository root.

```bash
# From the root of the repository:
docker build -f src/Catalog.API/Dockerfile -t catalog-api .
```

> ❌ **Do NOT run** `cd src/Catalog.API && docker build .` — this will fail because the Dockerfile's COPY paths are relative to the repository root, not the Dockerfile's directory.

## Running the Container

```bash
docker run -d \
  --name catalog-api \
  -p 8080:8080 \
  -e ConnectionStrings__CatalogDB="Host=<postgres-host>;Database=CatalogDB;Username=<user>;Password=<password>" \
  -e ConnectionStrings__EventBus="amqp://<user>:<password>@<rabbitmq-host>:5672" \
  catalog-api
```

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `ConnectionStrings__CatalogDB` | ✅ Yes | PostgreSQL connection string (Npgsql format). Key used by Aspire: `catalogdb` |
| `ConnectionStrings__EventBus` | ✅ Yes | RabbitMQ AMQP connection string |
| `EventBus__SubscriptionClientName` | No | RabbitMQ subscription client name (default: `Catalog`) |
| `CatalogOptions__UseCustomizationData` | No | Whether to use customization seed data (default: `false`) |
| `OllamaEnabled` | No | Enable Ollama AI embedding (default: not set) |
| `ASPNETCORE_ENVIRONMENT` | No | Runtime environment (`Development` / `Production`) |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | No | OpenTelemetry OTLP exporter endpoint |

## Secret Handling

For production deployments, use:
- **ECS**: [Secrets Manager integration for ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html)
- **EKS**: [Secrets Manager or KMS encryption for EKS](https://docs.aws.amazon.com/eks/latest/userguide/security-k8s.html)

## Exposed Ports

| Port | Protocol | Description |
|---|---|---|
| `8080` | HTTP | REST API (health check: `GET /health`) |

## Health Check

```bash
curl http://localhost:8080/health
```

## Notes

- The application runs EF Core migrations automatically on startup via `MigrateDbContextExtensions`.
- The container will fail to start if `ConnectionStrings__CatalogDB` is not set — this is expected behavior requiring a live PostgreSQL instance.
- Product images (`.webp` files) are bundled in the image under `/app/Pics/`.
