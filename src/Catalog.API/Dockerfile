# syntax=docker/dockerfile:1

# Stage 1: Build
FROM public.ecr.aws/amazonlinux/amazonlinux:2023 AS builder

RUN dnf update -y && \
    dnf install -y dotnet-sdk-10.0 findutils tar gzip && \
    dnf clean all

WORKDIR /build

# Copy solution and central package management files
COPY global.json ./
COPY Directory.Build.props ./
COPY Directory.Packages.props ./
COPY eShop.slnx ./

# Copy shared/dependency project files for restore
COPY src/eShop.ServiceDefaults/eShop.ServiceDefaults.csproj src/eShop.ServiceDefaults/
COPY src/EventBus/EventBus.csproj src/EventBus/
COPY src/EventBusRabbitMQ/EventBusRabbitMQ.csproj src/EventBusRabbitMQ/
COPY src/IntegrationEventLogEF/IntegrationEventLogEF.csproj src/IntegrationEventLogEF/
COPY src/Catalog.API/Catalog.API.csproj src/Catalog.API/

# Restore dependencies
RUN dotnet restore src/Catalog.API/Catalog.API.csproj

# Copy all source needed for the build
COPY src/eShop.ServiceDefaults/ src/eShop.ServiceDefaults/
COPY src/EventBus/ src/EventBus/
COPY src/EventBusRabbitMQ/ src/EventBusRabbitMQ/
COPY src/IntegrationEventLogEF/ src/IntegrationEventLogEF/
COPY src/Shared/ src/Shared/
COPY src/Catalog.API/ src/Catalog.API/

# Publish
RUN dotnet publish src/Catalog.API/Catalog.API.csproj \
    -c Release \
    -o /app/publish \
    --no-restore

# Stage 2: Runtime
FROM public.ecr.aws/amazonlinux/amazonlinux:2023 AS runtime

RUN dnf update -y && \
    dnf install -y aspnetcore-runtime-10.0 findutils tar gzip shadow-utils && \
    dnf clean all

RUN groupadd -r appuser && useradd -r -g appuser appuser

WORKDIR /app

COPY --chown=appuser:appuser --from=builder /app/publish ./

USER appuser

EXPOSE 8080

ENTRYPOINT ["dotnet", "Catalog.API.dll"]
