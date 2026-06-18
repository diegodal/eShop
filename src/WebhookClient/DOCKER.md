# WebhookClient — Docker Build & Run Instructions

## Overview

`WebhookClient` is a .NET 10 Blazor Server web application that acts as a webhook client,
receiving and displaying webhook notifications from the `Webhooks.API` service.
It uses OpenID Connect for authentication via `Identity.API`.

## Prerequisites

- Docker installed and running
- The build context must be the **root of the repository** (not the `src/WebhookClient/` subdirectory)

## Build

```bash
# From the root of the repository:
docker build -f src/WebhookClient/Dockerfile -t webhook-client .
```

> ⚠️ **Do NOT run** `cd src/WebhookClient && docker build .` — this will fail because the
> Dockerfile's `COPY` paths are relative to the repository root, not the Dockerfile's directory.

## Run

```bash
docker run -d \
  -p 8080:8080 \
  -e IdentityUrl=http://<identity-api-host>:<port> \
  -e CallBackUrl=http://<this-service-host>:8080 \
  --name webhook-client \
  webhook-client
```

## Required Environment Variables

| Variable | Description | Example |
|---|---|---|
| `IdentityUrl` | URL of the Identity API for OpenID Connect authentication | `http://identity-api:8080` |
| `CallBackUrl` | Public callback URL for this WebhookClient app (used for webhook registration) | `http://webhook-client:8080` |

## Optional Environment Variables

| Variable | Description | Default |
|---|---|---|
| `ASPNETCORE_ENVIRONMENT` | Runtime environment | `Production` |
| `SessionCookieLifetimeMinutes` | Session cookie lifetime in minutes | `60` |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | OpenTelemetry OTLP exporter endpoint | *(not set)* |

## External Dependencies

| Service | Purpose | Required |
|---|---|---|
| **Identity.API** | OpenID Connect authentication provider | ✅ Yes |
| **Webhooks.API** | Backend service for webhook management | ✅ Yes |

> ⚠️ The application will fail to start if `IdentityUrl` is not provided.

## Secret Handling

For production deployments, manage secrets using:
- **ECS**: [AWS Secrets Manager integration with ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html)
- **EKS**: [Secrets Manager or KMS encryption with EKS](https://docs.aws.amazon.com/eks/latest/userguide/security-k8s.html)

## Health Check

The application exposes a health endpoint at `http://localhost:8080/health` (via `MapDefaultEndpoints()`).

## Ports

| Port | Protocol | Description |
|---|---|---|
| `8080` | HTTP | Blazor Server web application |
