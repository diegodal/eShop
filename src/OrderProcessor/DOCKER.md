# OrderProcessor — Docker Build & Run Instructions

## Overview

`OrderProcessor` is a .NET 10 background worker service that processes orders from the event bus and updates order status via PostgreSQL.

## Prerequisites

- Docker installed and running
- Access to a PostgreSQL instance (OrderingDB)
- Access to a RabbitMQ broker

## Build

> ⚠️ **The build context MUST be the root of the repository, NOT the `src/OrderProcessor/` directory.**
> Running `cd src/OrderProcessor && docker build .` will fail because the Dockerfile's COPY paths are relative to the repository root.

```bash
# From the root of the repository:
docker build -f src/OrderProcessor/Dockerfile -t order-processor .
```

## Run

```bash
docker run -d \
  -e ConnectionStrings__orderingdb="Host=<postgres-host>;Database=OrderingDB;Username=<user>;Password=<password>" \
  -e ConnectionStrings__EventBus="amqp://<user>:<password>@<rabbitmq-host>" \
  -p 8080:8080 \
  --name order-processor \
  order-processor
```

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `ConnectionStrings__orderingdb` | ✅ Yes | PostgreSQL connection string for the OrderingDB database |
| `ConnectionStrings__EventBus` | ✅ Yes | RabbitMQ AMQP connection string for the event bus |
| `DOTNET_ENVIRONMENT` | No | Runtime environment (`Development`/`Production`). Defaults to `Production`. |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | No | OpenTelemetry OTLP exporter endpoint for distributed tracing |

## Secret Handling

For production deployments, use:
- **ECS**: [Secrets Manager integration](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html)
- **EKS**: [Secrets Manager or KMS encryption](https://docs.aws.amazon.com/eks/latest/userguide/security-k8s.html)

## Health Check

The service exposes a health endpoint at `http://localhost:8080/health` via `MapDefaultEndpoints()`.

## External Dependencies

- **PostgreSQL** — required for order status persistence (`ConnectionStrings__orderingdb`)
- **RabbitMQ** — required for event bus integration (`ConnectionStrings__EventBus`)

The service will fail to start if PostgreSQL is not reachable. RabbitMQ connection failures are retried automatically.
