# Docker Build & Run — WebApp

## Overview

`WebApp` is the main eShop storefront — a .NET 10 Blazor Server web application.
It communicates with `Catalog.API`, `Basket.API`, `Ordering.API`, `Identity.API`, and `Webhooks.API`.

## Prerequisites

- Docker installed and running
- All dependent services running and accessible:
  - **Identity.API** (required — OpenID Connect authentication)
  - **Catalog.API** (required — product catalog)
  - **Basket.API** (required — shopping basket via gRPC)
  - **Ordering.API** (required — order management)
  - **RabbitMQ** (required — order status event bus)

## Build

> ⚠️ **IMPORTANT:** The build context MUST be the **root of the extracted source archive**, NOT the `src/WebApp/` subdirectory.
> Running `cd src/WebApp && docker build .` will **fail** because the Dockerfile's `COPY` paths are relative to the repository root.

```bash
# From the root of the repository:
docker build -f src/WebApp/Dockerfile -t webapp .
```

## Run

```bash
docker run -d \
  -p 8080:8080 \
  -e IdentityUrl=http://<identity-api-host>:8080 \
  -e CallBackUrl=http://<webapp-host>:8080 \
  -e ConnectionStrings__EventBus=amqp://<rabbitmq-host>:5672 \
  --name webapp \
  webapp
```

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `IdentityUrl` | ✅ Yes | Internal URL of the Identity API (used by the server for token validation) |
| `CallBackUrl` | ✅ Yes | External (browser-accessible) URL of this WebApp (used for OIDC redirect) |
| `ConnectionStrings__EventBus` | ✅ Yes | RabbitMQ AMQP connection string (e.g. `amqp://user:pass@host:5672`) |
| `ASPNETCORE_ENVIRONMENT` | No | Runtime environment (`Production` by default) |
| `SessionCookieLifetimeMinutes` | No | Session cookie lifetime in minutes (default: `60`) |
| `OllamaEnabled` | No | Set to `true` to enable Ollama AI chatbot integration |
| `ConnectionStrings__chatModel` | No | Azure OpenAI connection string for AI chatbot |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | No | OpenTelemetry OTLP exporter endpoint |

## Ports

| Port | Protocol | Description |
|---|---|---|
| `8080` | HTTP | Blazor Server web application |

## Health Check

The application exposes a health endpoint at `http://localhost:8080/health` (via `MapDefaultEndpoints()`).

## Secret Handling

For production deployments, manage secrets using:
- **ECS:** [AWS Secrets Manager integration with ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html)
- **EKS:** [Secrets Manager or KMS encryption with EKS](https://docs.aws.amazon.com/eks/latest/userguide/security-k8s.html)

Do **not** pass secrets as plain environment variables in production.

## Notes

- The `IdentityUrl` must be reachable from the **server side** (container-to-container). Use the internal service name/IP.
- The `CallBackUrl` must be reachable from the **browser** (client side). Use the external hostname/IP.
- The OpenID Connect client ID is `webapp` with client secret `secret` — configure this in Identity.API's client configuration.
