# OrderProcessor — Docker Build & Run Instructions

## Overview

`OrderProcessor` is a .NET 10.0 background Worker Service that periodically checks PostgreSQL for orders past their grace period and publishes `GracePeriodConfirmedIntegrationEvent` messages to RabbitMQ.

## Prerequisites

- Docker installed and running
- Access to a PostgreSQL instance (ordering database)
- Access to a RabbitMQ instance (event bus)

---

## Building the Docker Image

> ⚠️ **Important:** The build context MUST be the **root of the repository** — NOT the `src/OrderProcessor/` directory. All `COPY` paths in the Dockerfile are relative to the repository root.

```bash
# From the root of the repository:
docker build -f src/OrderProcessor/Dockerfile -t order-processor .
```

> ❌ **Do NOT run:**
> ```bash
> cd src/OrderProcessor && docker build .
> ```
> This will fail because the Dockerfile's `COPY` instructions reference paths relative to the repository root (e.g., `Directory.Build.props`, `src/EventBus/`, `src/eShop.ServiceDefaults/`), which are not available from inside `src/OrderProcessor/`.

---

## Running the Docker Container

The application requires the following environment variables at runtime:

### Required Environment Variables

| Variable | Description | Example |
|---|---|---|
| `ConnectionStrings__orderingdb` | PostgreSQL connection string for the ordering database | `Host=db;Database=OrderingDB;Username=postgres;Password=secret` |
| `ConnectionStrings__eventbus` | RabbitMQ AMQP connection string | `amqp://user:password@rabbitmq:5672` |

### Optional Environment Variables

| Variable | Description | Default |
|---|---|---|
| `EventBus__SubscriptionClientName` | RabbitMQ queue name for this service | `OrderProcessor` |
| `BackgroundTaskOptions__GracePeriodTime` | Grace period in minutes before an order is confirmed | `1` |
| `BackgroundTaskOptions__CheckUpdateTime` | Interval in seconds between grace period checks | `30` |
| `DOTNET_ENVIRONMENT` | Runtime environment name | `Production` |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | OpenTelemetry OTLP exporter endpoint | _(not set)_ |

### Example Run Command

```bash
docker run --rm \
  -e ConnectionStrings__orderingdb="Host=localhost;Port=5432;Database=OrderingDB;Username=postgres;Password=yourpassword" \
  -e ConnectionStrings__eventbus="amqp://guest:guest@localhost:5672" \
  -e BackgroundTaskOptions__GracePeriodTime=1 \
  -e BackgroundTaskOptions__CheckUpdateTime=30 \
  order-processor
```

### Example with Docker Compose

```yaml
services:
  order-processor:
    image: order-processor
    environment:
      - ConnectionStrings__orderingdb=Host=postgres;Port=5432;Database=OrderingDB;Username=postgres;Password=yourpassword
      - ConnectionStrings__eventbus=amqp://guest:guest@rabbitmq:5672
      - BackgroundTaskOptions__GracePeriodTime=1
      - BackgroundTaskOptions__CheckUpdateTime=30
    depends_on:
      - postgres
      - rabbitmq
```

---

## Health Check Endpoints

Health endpoints are only available when `DOTNET_ENVIRONMENT=Development`:

| Endpoint | Description |
|---|---|
| `GET /health` | All health checks (readiness) |
| `GET /alive` | Liveness check only |

In production, health probing is handled by ECS task definition health checks or Kubernetes liveness/readiness probes.

---

## Secret Management

> ⚠️ **Do not hardcode credentials in environment variables for production deployments.**

Use AWS Secrets Manager to manage sensitive values:
- **ECS:** [Inject secrets via ECS task definitions](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html)
- **EKS:** [Use Secrets Manager or KMS encryption](https://docs.aws.amazon.com/eks/latest/userguide/security-k8s.html)

Sensitive variables to manage via Secrets Manager:
- `ConnectionStrings__orderingdb` (contains database password)
- `ConnectionStrings__eventbus` (contains RabbitMQ credentials)
