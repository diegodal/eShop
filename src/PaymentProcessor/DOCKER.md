# PaymentProcessor — Docker Build & Run Instructions

## Overview

`PaymentProcessor` is a .NET 10 ASP.NET Core background worker service that processes payment integration events from a RabbitMQ event bus. It subscribes to `OrderStatusChangedToStockConfirmedIntegrationEvent` and publishes payment result events back to the bus.

## Prerequisites

- Docker installed and running
- Access to the root of the extracted source archive (the directory containing `eShop.slnx`)

## Build

> ⚠️ **Important:** The Docker build context MUST be the **root of the source archive** (where `eShop.slnx` lives), NOT the `src/PaymentProcessor/` subdirectory. The Dockerfile's `COPY` instructions reference paths relative to the archive root.

```bash
# From the root of the extracted source archive (NOT from inside src/PaymentProcessor/):
docker build -f src/PaymentProcessor/Dockerfile -t payment-processor .
```

> ❌ **Do NOT run:**
> ```bash
> cd src/PaymentProcessor && docker build .
> ```
> This will fail because the Dockerfile's COPY paths are relative to the archive root, not the Dockerfile's directory.

## Run

```bash
docker run -d \
  --name payment-processor \
  -p 8080:8080 \
  -e ConnectionStrings__EventBus="amqp://user:password@rabbitmq-host:5672" \
  -e ASPNETCORE_ENVIRONMENT="Production" \
  payment-processor
```

## Environment Variables

| Variable | Required | Description | Example |
|---|---|---|---|
| `ConnectionStrings__EventBus` | ✅ Yes | RabbitMQ AMQP connection string | `amqp://user:pass@rabbitmq:5672` |
| `ASPNETCORE_ENVIRONMENT` | No | Runtime environment | `Production` |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | No | OpenTelemetry OTLP exporter endpoint | `http://otel-collector:4317` |

## External Dependencies

| Service | Purpose | Required |
|---|---|---|
| **RabbitMQ** | Event bus for payment integration events | ✅ Yes |

> ⚠️ The service will fail to process events without a reachable RabbitMQ broker. It will start but log connection errors until RabbitMQ becomes available.

## Health Check

The service exposes health endpoints via ASP.NET Core's `MapDefaultEndpoints()`:

- `GET /health` — overall health status
- `GET /alive` — liveness probe

## Ports

| Port | Protocol | Description |
|---|---|---|
| `8080` | HTTP | Health/diagnostics endpoint |

## Secret Handling

For production deployments, manage secrets using:
- **ECS**: [AWS Secrets Manager integration with ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html)
- **EKS**: [AWS Secrets Manager or KMS encryption with EKS](https://docs.aws.amazon.com/eks/latest/userguide/security-k8s.html)

Do **not** pass secrets as plain environment variables in production.
