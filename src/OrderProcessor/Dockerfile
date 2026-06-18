# syntax=docker/dockerfile:1
# Stage 1: Build
FROM public.ecr.aws/amazonlinux/amazonlinux:2023 AS builder

RUN dnf update -y && \
    dnf install -y dotnet-sdk-10.0 && \
    dnf clean all

WORKDIR /build

# Copy solution and central package management files
COPY eShop.slnx ./
COPY Directory.Build.props ./
COPY Directory.Packages.props ./

# Copy shared/dependency project files for restore
COPY src/eShop.ServiceDefaults/eShop.ServiceDefaults.csproj src/eShop.ServiceDefaults/
COPY src/EventBus/EventBus.csproj src/EventBus/
COPY src/EventBusRabbitMQ/EventBusRabbitMQ.csproj src/EventBusRabbitMQ/
COPY src/OrderProcessor/OrderProcessor.csproj src/OrderProcessor/

# Restore dependencies
RUN dotnet restore src/OrderProcessor/OrderProcessor.csproj

# Copy all source files needed for the build
COPY src/eShop.ServiceDefaults/ src/eShop.ServiceDefaults/
COPY src/EventBus/ src/EventBus/
COPY src/EventBusRabbitMQ/ src/EventBusRabbitMQ/
COPY src/Shared/ src/Shared/
COPY src/OrderProcessor/ src/OrderProcessor/

# Build and publish
RUN dotnet publish src/OrderProcessor/OrderProcessor.csproj \
    -c Release \
    -o /app/publish \
    --no-restore

# Stage 2: Runtime
FROM public.ecr.aws/amazonlinux/amazonlinux:2023 AS runtime

RUN dnf update -y && \
    dnf install -y aspnetcore-runtime-10.0 shadow-utils && \
    dnf clean all

# Create non-root user
RUN groupadd -r appuser && useradd -r -g appuser appuser

WORKDIR /app

COPY --chown=appuser:appuser --from=builder /app/publish ./

USER appuser

EXPOSE 8080

ENTRYPOINT ["dotnet", "OrderProcessor.dll"]
