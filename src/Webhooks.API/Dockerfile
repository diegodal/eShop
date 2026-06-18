# syntax=docker/dockerfile:1
# ============================================================
# Stage 1: Build
# ============================================================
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

# Copy shared/common projects
COPY src/eShop.ServiceDefaults/ src/eShop.ServiceDefaults/
COPY src/EventBus/ src/EventBus/
COPY src/EventBusRabbitMQ/ src/EventBusRabbitMQ/
COPY src/IntegrationEventLogEF/ src/IntegrationEventLogEF/
COPY src/Shared/ src/Shared/

# Copy Webhooks.API project
COPY src/Webhooks.API/ src/Webhooks.API/

# Configure NuGet to use nuget.org
RUN mkdir -p /root/.nuget/NuGet && \
    echo '<?xml version="1.0" encoding="utf-8"?>' > /root/.nuget/NuGet/NuGet.Config && \
    echo '<configuration>' >> /root/.nuget/NuGet/NuGet.Config && \
    echo '  <packageSources>' >> /root/.nuget/NuGet/NuGet.Config && \
    echo '    <clear />' >> /root/.nuget/NuGet/NuGet.Config && \
    echo '    <add key="nuget.org" value="https://api.nuget.org/v3/index.json" />' >> /root/.nuget/NuGet/NuGet.Config && \
    echo '  </packageSources>' >> /root/.nuget/NuGet/NuGet.Config && \
    echo '</configuration>' >> /root/.nuget/NuGet/NuGet.Config

# Restore and publish
RUN dotnet publish src/Webhooks.API/Webhooks.API.csproj \
    -c Release \
    -o /app/publish \
    --no-self-contained

# ============================================================
# Stage 2: Runtime
# ============================================================
FROM public.ecr.aws/amazonlinux/amazonlinux:2023 AS runtime

RUN dnf update -y && \
    dnf install -y aspnetcore-runtime-10.0 findutils shadow-utils && \
    dnf clean all

# Create non-root user
RUN groupadd -r appuser && useradd -r -g appuser appuser

WORKDIR /app

COPY --chown=appuser:appuser --from=builder /app/publish ./

USER appuser

EXPOSE 8080

ENV ASPNETCORE_URLS=http://+:8080
ENV DOTNET_RUNNING_IN_CONTAINER=true

ENTRYPOINT ["dotnet", "Webhooks.API.dll"]
