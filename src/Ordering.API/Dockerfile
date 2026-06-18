# syntax=docker/dockerfile:1
# Stage 1: Build
FROM public.ecr.aws/amazonlinux/amazonlinux:2023 AS builder

RUN dnf update -y && \
    dnf install -y dotnet-sdk-10.0 findutils tar gzip && \
    dnf clean all

WORKDIR /build

# Copy solution and central package management files
COPY eShop.slnx ./
COPY Directory.Build.props ./
COPY Directory.Packages.props ./
COPY global.json ./
# Copy all project files needed for restore
COPY src/Ordering.API/Ordering.API.csproj src/Ordering.API/
COPY src/EventBusRabbitMQ/EventBusRabbitMQ.csproj src/EventBusRabbitMQ/
COPY src/IntegrationEventLogEF/IntegrationEventLogEF.csproj src/IntegrationEventLogEF/
COPY src/eShop.ServiceDefaults/eShop.ServiceDefaults.csproj src/eShop.ServiceDefaults/
COPY src/Ordering.Domain/Ordering.Domain.csproj src/Ordering.Domain/
COPY src/Ordering.Infrastructure/Ordering.Infrastructure.csproj src/Ordering.Infrastructure/
COPY src/EventBus/EventBus.csproj src/EventBus/

# Restore dependencies
RUN dotnet restore src/Ordering.API/Ordering.API.csproj

# Copy source code
COPY src/Ordering.API/ src/Ordering.API/
COPY src/EventBusRabbitMQ/ src/EventBusRabbitMQ/
COPY src/IntegrationEventLogEF/ src/IntegrationEventLogEF/
COPY src/eShop.ServiceDefaults/ src/eShop.ServiceDefaults/
COPY src/Ordering.Domain/ src/Ordering.Domain/
COPY src/Ordering.Infrastructure/ src/Ordering.Infrastructure/
COPY src/EventBus/ src/EventBus/
COPY src/Shared/ src/Shared/

# Publish
RUN dotnet publish src/Ordering.API/Ordering.API.csproj \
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

ENV ASPNETCORE_URLS=http://+:8080
ENV DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=false

ENTRYPOINT ["dotnet", "Ordering.API.dll"]
