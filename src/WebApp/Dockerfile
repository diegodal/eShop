# syntax=docker/dockerfile:1
# Stage 1: Build
FROM public.ecr.aws/amazonlinux/amazonlinux:2023 AS builder

# Install .NET 10 SDK and build tools
RUN dnf update -y && \
    dnf install -y dotnet-sdk-10.0 findutils tar gzip && \
    dnf clean all

WORKDIR /build

# Copy solution and central package management files
COPY eShop.slnx ./
COPY Directory.Build.props ./
COPY Directory.Packages.props ./
COPY global.json ./

# Copy shared/common projects
COPY src/eShop.ServiceDefaults/ src/eShop.ServiceDefaults/
COPY src/EventBus/ src/EventBus/
COPY src/EventBusRabbitMQ/ src/EventBusRabbitMQ/
COPY src/Shared/ src/Shared/

# Copy WebAppComponents (shared Blazor components)
COPY src/WebAppComponents/ src/WebAppComponents/

# Copy Basket.API proto (referenced by WebApp for gRPC client generation)
COPY src/Basket.API/Proto/ src/Basket.API/Proto/

# Copy WebApp project
COPY src/WebApp/ src/WebApp/

# Restore dependencies
RUN dotnet restore src/WebApp/WebApp.csproj

# Publish
RUN dotnet publish src/WebApp/WebApp.csproj \
    -c Release \
    --no-restore \
    -o /app/publish

# Stage 2: Runtime
FROM public.ecr.aws/amazonlinux/amazonlinux:2023 AS runtime

# Install ASP.NET Core 10 runtime and dependencies
RUN dnf update -y && \
    dnf install -y aspnetcore-runtime-10.0 findutils shadow-utils && \
    dnf clean all

# Create non-root user
RUN groupadd -r appuser && useradd -r -g appuser appuser

WORKDIR /app

# Copy published output
COPY --chown=appuser:appuser --from=builder /app/publish ./

USER appuser

EXPOSE 8080

ENV ASPNETCORE_URLS=http://+:8080
ENV ASPNETCORE_ENVIRONMENT=Production
ENV DOTNET_SYSTEM_GLOBALIZATION_INVARIANT=false

ENTRYPOINT ["dotnet", "WebApp.dll"]
