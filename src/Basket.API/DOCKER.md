# Basket.API — Docker Instructions

## Overview

The Basket.API is a gRPC microservice that manages shopping cart data using Redis as a backing store and RabbitMQ for event-driven integration.

## Prerequisites

- Docker installed and running
- Access to a Redis instance
- Access to a RabbitMQ broker
- Access to the Identity API for JWT validation

## Build

> ⚠️ **Important:** The build context must be the **root of the repository**, NOT the `src/Basket.API/` directory. All `COPY` paths in the Dockerfile are relative to the repository root.

```bash
# From the root of the repository:
docker build -f src/Basket.API/Dockerfile -t basket-api .
```

> ❌ Running `cd src/Basket.API && docker build .` will **fail** because the Dockerfile's COPY paths are relative to the repository root, not the Dockerfile's directory.

## Run

```bash
docker run -d \
  -p 8080:8080 \
  -e ConnectionStrings__Redis=<redis-host>:6379 \
  -e ConnectionStrings__EventBus=amqp://<rabbitmq-host> \
  -e Identity__Url=http://<identity-api-host> \
  -e Identity__Audience=basket \
  -e ASPNETCORE_ENVIRONMENT=Production \
  --name basket-api \
  basket-api
```

## Environment Variables

| Variable | Required | Description | Example |
|---|---|---|---|
| `ConnectionStrings__Redis` | ✅ Yes | Redis connection string for basket storage | `redis-host:6379` |
| `ConnectionStrings__EventBus` | ✅ Yes | RabbitMQ AMQP connection string | `amqp://rabbitmq-host` |
| `Identity__Url` | ✅ Yes | URL of the Identity API for JWT token validation | `http://identity-api:5223` |
| `Identity__Audience` | No | JWT audience identifier | `basket` |
| `ASPNETCORE_ENVIRONMENT` | No | ASP.NET Core environment | `Production` |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | No | OpenTelemetry OTLP exporter endpoint | `http://otel-collector:4317` |

## Exposed Ports

| Port | Protocol | Description |
|---|---|---|
| `8080` | HTTP/gRPC (HTTP/2) | Main API port |

## Secret Management

For production deployments, avoid passing secrets as plain environment variables. Use:
- **ECS**: [AWS Secrets Manager integration for ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html)
- **EKS**: [AWS Secrets Manager or KMS encryption for EKS](https://docs.aws.amazon.com/eks/latest/userguide/security-k8s.html)

## External Dependencies

The service requires the following external services to be available at runtime:
- **Redis** — basket data storage (port 6379)
- **RabbitMQ** — event bus (port 5672)
- **Identity API** — JWT token validation

The application will start even if these services are unavailable, but will retry connections in the background.
