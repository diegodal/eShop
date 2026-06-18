# Identity.API — Docker Build & Run Instructions

## Overview
Duende IdentityServer-based OAuth2/OpenID Connect identity provider for the eShop application.
Built on .NET 10 ASP.NET Core MVC with PostgreSQL backend.

## Prerequisites
- Docker installed and running
- Access to a PostgreSQL instance

## Build

> ⚠️ **IMPORTANT:** The build context MUST be the **root of the repository**, NOT the `src/Identity.API/` directory.
> Running `cd src/Identity.API && docker build .` will **fail** because the Dockerfile's COPY paths are relative to the repository root.

```bash
# From the root of the repository:
docker build -f src/Identity.API/Dockerfile -t identity-api .
```

## Run

```bash
docker run -d \
  -p 8080:8080 \
  -e ConnectionStrings__IdentityDB="Host=<db-host>;Database=IdentityDB;Username=<user>;Password=<password>" \
  -e WebAppClient="http://localhost:5100" \
  -e WebhooksWebClient="http://localhost:5114" \
  -e BasketApiClient="http://localhost:5103" \
  -e OrderingApiClient="http://localhost:5102" \
  -e WebhooksApiClient="http://localhost:5113" \
  --name identity-api \
  identity-api
```

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `ConnectionStrings__IdentityDB` | ✅ Yes | PostgreSQL connection string for the Identity database |
| `WebAppClient` | No | Public URL of the WebApp client (for OIDC redirect URIs) |
| `WebhooksWebClient` | No | Public URL of the Webhooks web client |
| `BasketApiClient` | No | Public URL of the Basket API (for Swagger OAuth redirect) |
| `OrderingApiClient` | No | Public URL of the Ordering API (for Swagger OAuth redirect) |
| `WebhooksApiClient` | No | Public URL of the Webhooks API (for Swagger OAuth redirect) |
| `MauiCallback` | No | MAUI app callback URI (default: `maui://authcallback`) |
| `ASPNETCORE_ENVIRONMENT` | No | Runtime environment (default: `Production`) |
| `ASPNETCORE_URLS` | No | URLs to listen on (default: `http://+:8080`) |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | No | OpenTelemetry OTLP exporter endpoint |

## Secret Handling
For production deployments, manage secrets using:
- **ECS**: [AWS Secrets Manager integration with ECS](https://docs.aws.amazon.com/AmazonECS/latest/developerguide/secrets-envvar-secrets-manager.html)
- **EKS**: [AWS Secrets Manager or KMS encryption with EKS](https://docs.aws.amazon.com/eks/latest/userguide/security-k8s.html)

## Notes
- The application automatically runs EF Core database migrations on startup.
- Port **8080** serves HTTP traffic (IdentityServer login UI + OIDC endpoints).
- The `tempkey.jwk` file is included for development signing. For production, configure proper key management.
- Duende IdentityServer requires a valid license for production use.
